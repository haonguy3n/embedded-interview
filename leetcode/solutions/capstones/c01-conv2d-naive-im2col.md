# Capstone 1: Conv2D (NCHW fp32) - naive vs im2col + GEMM

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md)

## Task
Implement a 2D convolution on fp32 tensors in NCHW layout. Start with a 3x3 kernel, stride 1, then generalize to
arbitrary kernel size, stride and zero padding. Write (1) the straightforward direct version, (2) an im2col + GEMM
version, and prove they agree. Be ready to discuss memory, loop order, layout (NHWC) and faster algorithms.

## Clarifying questions to ask first
- Layout: NCHW input and KCRS weights? Batch size (usually N = 1 on the edge)?
- Padding semantics: symmetric zero padding ("same"/"valid")? Dilation or groups/depthwise needed?
- Is a bias fused in? Fused activation (ReLU) expected?
- Can I allocate, or does the caller own a scratch arena? What is the RAM budget for the im2col buffer?
- Accuracy contract vs a reference: bit-exact or tolerance? (Reordered fp sums are never bit-exact.)
- Target: MCU (no SIMD, tiny SRAM), Cortex-A with NEON, or an NPU (then we are writing the reference path)?

## Constraints / assumptions
- `OH = (H + 2*pad_h - R) / stride_h + 1`, same for `OW`. Out-of-range taps read zero.
- Output `[N][K][OH][OW]`; weights `[K][C][R][S]` so that a weight row is already the GEMM A-matrix row.
- No allocation inside the kernel: the caller passes `scratch` of `im2col_floats(p)` floats.
- Tolerance: `1e-5 * C*R*S` absolute, since the two versions sum in different orders.

## Approach
1. **Naive (direct)**: 7 loops `n, k, oh, ow, c, r, s`; one accumulator per output pixel; bounds check replaces
   padding. Minimal memory, but the inner loops walk the input with stride `W` across `r` and short runs of `S`,
   and the weight access jumps around - poor vectorization, heavy address arithmetic.
2. **im2col**: unroll every receptive field into a column of a matrix `col[C*R*S][OH*OW]`. Then the convolution
   is exactly `out[K][OH*OW] = W[K][C*R*S] x col[C*R*S][OH*OW]`: one dense GEMM.
   - Row `(c,r,s)` of `col` is the input channel `c` shifted by `(r,s)` - so rows are built with nearly
     contiguous copies.
   - **Tradeoff: memory for sequential access.** We duplicate each input pixel up to `R*S` times (9x for 3x3,
     stride 1) so the hot loop becomes a GEMM with unit-stride, perfectly regular access that the compiler (or a
     tuned BLAS / CMSIS-NN / XNNPACK micro-kernel) can vectorize and block for cache.
3. **GEMM loop order i-k-j**: hoist `A[i][k]` into a register; the innermost loop does `C[i][j] += a * B[k][j]`
   over contiguous rows of `B` and `C` -> unit stride, no reduction dependency across iterations, auto-vectorizes.
   The naive i-j-k order reads `B` by column (stride `N`) and serializes on one accumulator.
4. **Fast path**: a 1x1 conv with stride 1 and no padding needs no im2col - the NCHW image already is
   `col[C][H*W]`. Pointwise convs are most of the FLOPs in MobileNet-style nets, so this matters.

**im2col buffer size** (per image): `C * R * S * OH * OW` elements. Example: C=16, 28x28, 3x3 same ->
16*9*784 = 112,896 floats = 441 KiB fp32 (110 KiB int8). That alone busts a 256 KiB MCU SRAM - which is why
MCU kernels do **partial im2col** (a few output rows or columns at a time) or skip it entirely.

## Code
```cpp
// conv2d.cpp - NCHW fp32 Conv2D: naive direct loops vs im2col + GEMM.
// g++ -std=c++20 -Wall -Wextra -O2 conv2d.cpp && ./a.out
#include <cassert>
#include <cmath>
#include <cstddef>
#include <cstdio>
#include <random>
#include <vector>

struct ConvParams {
    int N, C, H, W;        // input  [N][C][H][W]
    int K, R, S;           // weights [K][C][R][S], K = output channels
    int stride_h, stride_w;
    int pad_h, pad_w;      // symmetric zero padding
    int outH() const { return (H + 2 * pad_h - R) / stride_h + 1; }
    int outW() const { return (W + 2 * pad_w - S) / stride_w + 1; }
};

// ---------------------------------------------------------------------------
// 1) Naive direct convolution: 7 nested loops (n, k, oh, ow, c, r, s).
//    Output [N][K][OH][OW]. bias may be nullptr.
// ---------------------------------------------------------------------------
void conv2d_naive(const ConvParams& p, const float* in, const float* wt,
                  const float* bias, float* out) {
    const int OH = p.outH(), OW = p.outW();
    for (int n = 0; n < p.N; ++n)
        for (int k = 0; k < p.K; ++k)
            for (int oh = 0; oh < OH; ++oh)
                for (int ow = 0; ow < OW; ++ow) {
                    float acc = bias ? bias[k] : 0.0f;
                    for (int c = 0; c < p.C; ++c)
                        for (int r = 0; r < p.R; ++r) {
                            const int ih = oh * p.stride_h - p.pad_h + r;
                            if (ih < 0 || ih >= p.H) continue;  // zero pad
                            for (int s = 0; s < p.S; ++s) {
                                const int iw = ow * p.stride_w - p.pad_w + s;
                                if (iw < 0 || iw >= p.W) continue;
                                acc += in[((n * p.C + c) * p.H + ih) * p.W + iw] *
                                       wt[((k * p.C + c) * p.R + r) * p.S + s];
                            }
                        }
                    out[((n * p.K + k) * OH + oh) * OW + ow] = acc;
                }
}

// ---------------------------------------------------------------------------
// 2) im2col for ONE image: col is [C*R*S][OH*OW] (row-major).
//    Row index  = (c, r, s) flattened  -> matches weight layout [K][C*R*S].
//    Col index  = (oh, ow) flattened   -> matches output layout [K][OH*OW].
//    Buffer size = C*R*S*OH*OW floats. Padding becomes explicit zeros.
// ---------------------------------------------------------------------------
void im2col(const ConvParams& p, const float* img /*[C][H][W]*/, float* col) {
    const int OH = p.outH(), OW = p.outW();
    for (int c = 0; c < p.C; ++c)
        for (int r = 0; r < p.R; ++r)
            for (int s = 0; s < p.S; ++s) {
                float* dst = col + ((c * p.R + r) * p.S + s) * (OH * OW);
                for (int oh = 0; oh < OH; ++oh) {
                    const int ih = oh * p.stride_h - p.pad_h + r;
                    for (int ow = 0; ow < OW; ++ow) {
                        const int iw = ow * p.stride_w - p.pad_w + s;
                        const bool inside = ih >= 0 && ih < p.H && iw >= 0 && iw < p.W;
                        dst[oh * OW + ow] = inside ? img[(c * p.H + ih) * p.W + iw] : 0.0f;
                    }
                }
            }
}

// C[M][N] = A[M][Kd] * B[Kd][N] (+ bias per row). Loop order i-k-j:
// innermost j walks B and C rows contiguously -> unit stride, auto-vectorizes.
void gemm_bias(int M, int N, int Kd, const float* A, const float* B,
               const float* bias, float* C) {
    for (int i = 0; i < M; ++i) {
        float* crow = C + static_cast<std::size_t>(i) * N;
        const float b = bias ? bias[i] : 0.0f;
        for (int j = 0; j < N; ++j) crow[j] = b;
        for (int kk = 0; kk < Kd; ++kk) {
            const float a = A[static_cast<std::size_t>(i) * Kd + kk];  // hoisted scalar
            const float* brow = B + static_cast<std::size_t>(kk) * N;
            for (int j = 0; j < N; ++j) crow[j] += a * brow[j];
        }
    }
}

std::size_t im2col_floats(const ConvParams& p) {
    return static_cast<std::size_t>(p.C) * p.R * p.S * p.outH() * p.outW();
}

// Caller provides scratch of im2col_floats(p) floats (no allocation inside).
void conv2d_im2col(const ConvParams& p, const float* in, const float* wt,
                   const float* bias, float* out, float* scratch) {
    const int OH = p.outH(), OW = p.outW();
    const int Kd = p.C * p.R * p.S;
    // 1x1 / stride 1 / no pad: the input already IS the col matrix -> skip copy.
    const bool pointwise = p.R == 1 && p.S == 1 && p.stride_h == 1 &&
                           p.stride_w == 1 && p.pad_h == 0 && p.pad_w == 0;
    for (int n = 0; n < p.N; ++n) {
        const float* img = in + static_cast<std::size_t>(n) * p.C * p.H * p.W;
        const float* col = img;
        if (!pointwise) { im2col(p, img, scratch); col = scratch; }
        gemm_bias(p.K, OH * OW, Kd, wt, col, bias,
                  out + static_cast<std::size_t>(n) * p.K * OH * OW);
    }
}

// ---------------------------------------------------------------------------
// Tests
// ---------------------------------------------------------------------------
static float max_abs_diff(const std::vector<float>& a, const std::vector<float>& b) {
    assert(a.size() == b.size());
    float m = 0.0f;
    for (std::size_t i = 0; i < a.size(); ++i) m = std::fmax(m, std::fabs(a[i] - b[i]));
    return m;
}

static void check_case(const ConvParams& p, unsigned seed) {
    std::mt19937 rng(seed);
    std::uniform_real_distribution<float> U(-1.0f, 1.0f);
    std::vector<float> in(static_cast<std::size_t>(p.N) * p.C * p.H * p.W);
    std::vector<float> wt(static_cast<std::size_t>(p.K) * p.C * p.R * p.S);
    std::vector<float> bias(p.K);
    for (auto& v : in) v = U(rng);
    for (auto& v : wt) v = U(rng);
    for (auto& v : bias) v = U(rng);
    const std::size_t out_n = static_cast<std::size_t>(p.N) * p.K * p.outH() * p.outW();
    std::vector<float> ref(out_n), got(out_n);
    std::vector<float> scratch(im2col_floats(p));
    conv2d_naive(p, in.data(), wt.data(), bias.data(), ref.data());
    conv2d_im2col(p, in.data(), wt.data(), bias.data(), got.data(), scratch.data());
    // Different summation order -> tiny fp differences; scale tolerance by reduction length.
    const float tol = 1e-5f * static_cast<float>(p.C * p.R * p.S);
    assert(max_abs_diff(ref, got) <= tol);
}

int main() {
    // Hand-checked: 1x1x3x3 input of ones, 3x3 kernel of ones, pad 1 -> corner 4, edge 6, center 9.
    {
        ConvParams p{1, 1, 3, 3, 1, 3, 3, 1, 1, 1, 1};
        std::vector<float> in(9, 1.0f), wt(9, 1.0f), out(9);
        conv2d_naive(p, in.data(), wt.data(), nullptr, out.data());
        const float expect[9] = {4, 6, 4, 6, 9, 6, 4, 6, 4};
        for (int i = 0; i < 9; ++i) assert(out[i] == expect[i]);
        std::vector<float> scratch(im2col_floats(p)), out2(9);
        assert(scratch.size() == 81u);  // C*R*S*OH*OW = 1*3*3*3*3
        conv2d_im2col(p, in.data(), wt.data(), nullptr, out2.data(), scratch.data());
        assert(out == out2);
    }
    //           N  C   H   W  K  R  S sh sw ph pw
    check_case({1, 3, 8, 8, 4, 3, 3, 1, 1, 0, 0}, 1);   // valid 3x3
    check_case({2, 3, 8, 8, 4, 3, 3, 1, 1, 1, 1}, 2);   // same 3x3, batch 2
    check_case({1, 4, 9, 7, 5, 3, 3, 2, 2, 1, 1}, 3);   // stride 2, odd sizes
    check_case({1, 2, 6, 10, 3, 3, 5, 1, 2, 1, 2}, 4);  // non-square kernel/stride
    check_case({1, 8, 5, 5, 6, 1, 1, 1, 1, 0, 0}, 5);   // pointwise fast path
    check_case({1, 1, 1, 1, 1, 3, 3, 1, 1, 1, 1}, 6);   // 1x1 image, padding only
    {
        ConvParams p{1, 16, 28, 28, 32, 3, 3, 1, 1, 1, 1};
        assert(p.outH() == 28 && p.outW() == 28);
        assert(im2col_floats(p) == 16u * 9 * 28 * 28);  // 112,896 floats = 441 KiB
    }
    std::puts("ok");
}
```

## Complexity & bytes moved
- **FLOPs** (both): `2 * N * K * OH * OW * C * R * S` (MAC = 2 FLOPs). 3x3, C=K=16, 28x28: ~3.6 MFLOP.
- **Naive memory**: no extra buffer. Input re-read `K*R*S` times from cache; weights re-read per pixel.
  Performance is bounded by address arithmetic and non-unit stride, not by FLOPs.
- **im2col memory**: extra `C*R*S*OH*OW` elements. Bytes moved per image: write the col buffer once
  (`4*C*R*S*OH*OW`), then GEMM streams it `K` times unless blocked (a tiled GEMM keeps a panel in L1/L2
  and streams it ~once). The im2col copy is O(input * R*S) - cheap relative to the O(K) GEMM reuse when K is large,
  expensive (pure overhead) when K is small, e.g. depthwise.
- **Arithmetic intensity** of the GEMM: `M*N*Kd / (M*Kd + Kd*N + M*N)` MACs per element - high, which is exactly why
  the transformation pays off on anything with SIMD and caches.

## Pitfalls
- Output size off-by-one: it is `(H + 2p - R)/s + 1`, integer division floors. Test odd sizes and stride 2.
- Forgetting padding in im2col - the col buffer must contain explicit zeros, otherwise stale scratch leaks in.
- Mixing up weight layouts: KCRS flatten order must match im2col row order `(c, r, s)`; if weights are KRSC
  (TFLite style) the im2col row order must be `(r, s, c)`.
- `int` index overflow for large tensors: use `size_t` for buffer offsets (done for the batch/GEMM strides).
- Comparing fp32 results with `==` after reordering sums. Use a tolerance scaled by reduction length.
- Zeroing / bias init of `C` before accumulating in GEMM.
- Allocating the im2col buffer per call on an MCU - fragmentation and latency spikes. Use a preplanned arena.

## Follow-ups a senior interviewer asks (with answers)
- **Why NHWC in TFLite / CMSIS-NN / most edge runtimes?** In NHWC, the channels of one pixel are contiguous, so a
  receptive field `(r, s, c)` is `R` runs of `S*C` contiguous elements - im2col becomes a few `memcpy`s, and a 1x1 conv
  is a GEMM with no transform at all. Depthwise conv vectorizes naturally over C. NCHW is friendlier for GPUs /
  Winograd over large spatial planes. Pick the layout your kernel library and NPU want; transposes cost bandwidth.
- **How do you cut the im2col memory?** Partial im2col: materialize only a strip (e.g. 2 output pixels in CMSIS-NN's
  `arm_convolve_s8`, or a few output rows) and run GEMM on it; or implicit GEMM, which computes col addresses on the
  fly inside the GEMM micro-kernel (common on GPUs/NPUs). Buffer drops from `C*R*S*OH*OW` to `C*R*S*tile`.
- **Loop order for the direct conv?** Put the reduction-free, contiguous dimension innermost: for NCHW, iterate
  `ow` innermost with `c, r, s` outside and keep a row of accumulators (output-stationary). Or weight-stationary:
  load one weight scalar, sweep it across a whole output row. Both give unit stride.
- **Winograd?** F(2x2, 3x3) computes a 2x2 output tile from a 4x4 input tile with 16 multiplies instead of 36
  (2.25x fewer), F(4x4, 3x3) gets 4x. Costs: transform overhead, extra memory for transformed weights, and worse
  numerics - it is risky in int8 because transforms grow the dynamic range. Only for 3x3, stride 1.
- **FFT conv?** Wins only for large kernels; almost never on edge CNNs.
- **Depthwise conv with im2col?** Bad fit: each channel is an independent tiny GEMM (M=1), so the copy costs as
  much as the math. Use a direct kernel vectorized over channels (NHWC) instead.
- **int8 version?** Same structure; accumulate in int32, fold the input zero point into a precomputed per-output-
  channel bias (`-zp_in * sum(w)`), requantize per channel (see the int8 FC capstone).
- **How would you test on target?** Golden vectors from a reference (naive or PyTorch) with fixed seeds, sweep odd
  sizes/strides/pads, and include padding-only corners (1x1 image with pad 1) like the tests above.
