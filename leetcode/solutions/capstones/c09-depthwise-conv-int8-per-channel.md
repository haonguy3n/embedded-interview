# C09. Depthwise 3x3 Conv, int8 NHWC, Per-Channel Requantization

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Implement the MobileNet depthwise 3x3 layer as a TFLite-style int8 kernel:

- Input `[H][W][C]` int8 (NHWC) with scale `s_in` and zero point `zp_in`; weights `[3][3][C]` int8, symmetric,
  **one scale per channel** `s_w[c]`; bias int32 per channel with scale `s_in * s_w[c]`.
- SAME padding, stride 1 or 2, depth multiplier 1.
- Requantize each channel with its own `(multiplier, shift)` = quantized form of `s_in * s_w[c] / s_out`, add `zp_out`,
  and clamp to `[act_min, act_max]` - ReLU6 fused as quantized bounds.
- Write the fixed-point helpers yourself (SQRDMULH, rounding shift, multiplier quantization) and verify against a
  float reference to within 1 LSB.

## Clarifying questions to ask first
- Which rounding semantics must match - TFLite reference (gemmlowp double-rounding) or the newer single-rounding
  (`TFLITE_SINGLE_ROUNDING`)? Bit-exactness against the reference implementation is usually a requirement.
- Depth multiplier always 1? Dilation? Only 3x3, or also 5x5?
- SAME padding convention: TF puts the odd extra pad at bottom/right - confirm.
- Are per-channel multipliers/shifts precomputed offline (yes on MCU - no `double` at runtime)?
- Max `C`? Bounds the accumulator scratch and whether channels are processed in chunks.
- Is output allowed to alias input (in-place)? For stride 1 depthwise, no - neighbors are still needed.

## Constraints / assumptions
- Weight zero point is 0 (TFLite int8 spec: symmetric per-channel weights in [-127, 127]).
- Accumulator bound: 9 taps x 255 x 127 + bias - nowhere near int32 limits.
- Multipliers < 1 in practice (`shift <= 0`); the helper supports `shift > 0` too (left shift before the high-mul).
- No heap in the kernel; per-pixel accumulators live on the stack in a 16-channel chunk.

## Approach
- **Integer math per output:** `acc = bias[c] + sum_taps (x - zp_in) * w[c]`, then
  `y = clamp(MBQM(acc, m[c], sh[c]) + zp_out, act_min, act_max)`.
- **Padding = zero point.** A padded pixel has real value 0, i.e. quantized value `zp_in`, so `(x - zp_in) = 0`:
  out-of-bounds taps are simply skipped. (Padding with integer 0 instead of `zp_in` is the classic bug.)
- **Loop order for NHWC:** pixel, then a chunk of 16 channels, then taps, then channels innermost. The inner loop is
  unit-stride in input, weights and accumulators - it maps directly to one Helium Q-register of int8 lanes or NEON
  `SMLAL` pairs. Channel-outer/tap-inner would stride by `C` on every load.
- **Fused ReLU6:** `act_min = max(-128, zp_out)` (real 0), `act_max = min(127, zp_out + round(6 / s_out))`.
  No separate activation pass.
- **Verification:** build a float model with channel magnitudes spanning 64x, quantize it, run the int8 kernel, and
  compare against the float reference evaluated on the *dequantized* weights/bias (must match within 1 LSB). Also
  compare per-channel vs per-tensor quantization against the *original* float weights.

## Code
```cpp
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <limits>
#include <random>
#include <vector>

// ---------- fixed-point helpers (gemmlowp / TFLite reference semantics) ----------
// SQRDMULH: round(a*b / 2^31) with saturation of the single overflow case.
int32_t sqrdmulh(int32_t a, int32_t b) {
    if (a == std::numeric_limits<int32_t>::min() && b == a) return std::numeric_limits<int32_t>::max();
    const int64_t ab = int64_t(a) * b;
    const int64_t nudge = ab >= 0 ? (1LL << 30) : (1 - (1LL << 30));
    return int32_t((ab + nudge) / (1LL << 31));   // '/' truncates toward zero
}

// x / 2^exp rounded to nearest, ties away from zero (matches ARM VRSHL-based kernels).
int32_t rounding_divide_by_pot(int32_t x, int exp) {
    assert(exp >= 0 && exp <= 31);
    const int32_t mask = int32_t((1LL << exp) - 1);
    const int32_t remainder = x & mask;
    const int32_t threshold = (mask >> 1) + (x < 0 ? 1 : 0);
    return (x >> exp) + (remainder > threshold ? 1 : 0);   // >> of negative is arithmetic in C++20
}

// real multiplier -> (Q0.31 mantissa in [2^30, 2^31), power-of-two exponent). real ~= m * 2^(shift-31).
void quantize_multiplier(double real, int32_t& m, int& shift) {
    if (real == 0.0) { m = 0; shift = 0; return; }
    const double q = std::frexp(real, &shift);            // real = q * 2^shift, q in [0.5, 1)
    int64_t q_fixed = std::llround(q * double(1LL << 31));
    if (q_fixed == (1LL << 31)) { q_fixed /= 2; ++shift; } // rounding hit 1.0
    if (shift < -31) { shift = 0; q_fixed = 0; }           // underflows to zero
    m = int32_t(q_fixed);
}

int32_t multiply_by_quantized_multiplier(int32_t x, int32_t m, int shift) {
    const int left = shift > 0 ? shift : 0, right = shift > 0 ? 0 : -shift;
    return rounding_divide_by_pot(sqrdmulh(x * (1 << left), m), right);
}

// ---------- depthwise 3x3, NHWC int8, per-channel requant, SAME padding ----------
struct DwParams {
    int H, W, C, stride;           // input dims, stride 1 or 2
    int32_t in_zp, out_zp;         // weights are symmetric (zp = 0), per TFLite spec
    const int32_t* mult;           // per-channel Q31 multiplier  (in_scale * w_scale[c] / out_scale)
    const int* shift;              // per-channel exponent
    int32_t act_min, act_max;      // fused activation as quantized bounds
};

constexpr int out_dim(int in, int stride) { return (in + stride - 1) / stride; }   // SAME: ceil(in/s)
constexpr int pad_before(int in, int stride) {
    const int total = std::max((out_dim(in, stride) - 1) * stride + 3 - in, 0);
    return total / 2;              // TF convention: odd extra pad goes after (bottom/right)
}

// in [H][W][C], w [3][3][C], bias [C] (scale in_scale*w_scale[c]), out [Ho][Wo][C].
void depthwise3x3_s8(const int8_t* in, const int8_t* w, const int32_t* bias, int8_t* out, const DwParams& p) {
    constexpr int kChunk = 16;     // channels per pass: one Helium Q-reg of int8 / 4 of int32 accumulators
    const int Ho = out_dim(p.H, p.stride), Wo = out_dim(p.W, p.stride);
    const int pt = pad_before(p.H, p.stride), pl = pad_before(p.W, p.stride);
    for (int oy = 0; oy < Ho; ++oy)
        for (int ox = 0; ox < Wo; ++ox)
            for (int c0 = 0; c0 < p.C; c0 += kChunk) {
                const int cn = std::min(kChunk, p.C - c0);
                int32_t acc[kChunk];
                for (int c = 0; c < cn; ++c) acc[c] = bias[c0 + c];
                for (int ky = 0; ky < 3; ++ky) {
                    const int iy = oy * p.stride - pt + ky;
                    if (iy < 0 || iy >= p.H) continue;         // padded value == in_zp -> contributes 0
                    for (int kx = 0; kx < 3; ++kx) {
                        const int ix = ox * p.stride - pl + kx;
                        if (ix < 0 || ix >= p.W) continue;
                        const int8_t* x = in + (std::size_t(iy) * p.W + ix) * p.C + c0;
                        const int8_t* k = w + (ky * 3 + kx) * p.C + c0;
                        for (int c = 0; c < cn; ++c)          // unit stride in x, k and acc: vectorizes
                            acc[c] += (int32_t(x[c]) - p.in_zp) * k[c];
                    }
                }
                int8_t* o = out + (std::size_t(oy) * Wo + ox) * p.C + c0;
                for (int c = 0; c < cn; ++c) {
                    int32_t v = multiply_by_quantized_multiplier(acc[c], p.mult[c0 + c], p.shift[c0 + c]);
                    v += p.out_zp;
                    o[c] = int8_t(std::clamp(v, p.act_min, p.act_max));
                }
            }
}

// ---------- float reference (same SAME/stride semantics, ReLU6) ----------
void depthwise3x3_ref(const std::vector<float>& x, const std::vector<float>& w, const std::vector<float>& b,
                      std::vector<float>& y, int H, int W, int C, int s) {
    const int Ho = out_dim(H, s), Wo = out_dim(W, s), pt = pad_before(H, s), pl = pad_before(W, s);
    y.assign(std::size_t(Ho) * Wo * C, 0.f);
    for (int oy = 0; oy < Ho; ++oy)
        for (int ox = 0; ox < Wo; ++ox)
            for (int c = 0; c < C; ++c) {
                double acc = b[c];
                for (int ky = 0; ky < 3; ++ky)
                    for (int kx = 0; kx < 3; ++kx) {
                        const int iy = oy * s - pt + ky, ix = ox * s - pl + kx;
                        if (iy >= 0 && iy < H && ix >= 0 && ix < W)
                            acc += double(x[(std::size_t(iy) * W + ix) * C + c]) * w[(ky * 3 + kx) * C + c];
                    }
                y[(std::size_t(oy) * Wo + ox) * C + c] = float(std::clamp(acc, 0.0, 6.0));   // ReLU6
            }
}

struct Case { int H, W, C, s; float out_scale; int32_t out_zp; };

// Quantizes a float model (per-channel or per-tensor weights), runs the int8 kernel, and returns
// {max |int8 - quantized float ref of the SAME dequantized model|, mean |int8 - quantized float ref of TRUE model|}.
static std::pair<int, double> run(const Case& t, bool per_channel, std::mt19937& rng) {
    const float in_scale = 0.05f; const int32_t in_zp = -10;
    std::uniform_int_distribution<int> di(-128, 127);
    std::uniform_real_distribution<float> du(-1.f, 1.f);
    std::vector<int8_t> xq(std::size_t(t.H) * t.W * t.C);
    for (auto& v : xq) v = int8_t(di(rng));
    // Channel magnitudes span ~100x (common after BN folding in depthwise layers).
    std::vector<float> wf(9 * t.C), bf(t.C);
    for (int c = 0; c < t.C; ++c) {
        const float mag = 0.02f * float(1 << (c % 7));             // 0.02 .. 1.28
        for (int k = 0; k < 9; ++k) wf[k * t.C + c] = mag * du(rng);
        bf[c] = 0.5f * du(rng);
    }
    std::vector<float> ws(t.C);
    float gmax = 0.f;
    for (float v : wf) gmax = std::max(gmax, std::fabs(v));
    for (int c = 0; c < t.C; ++c) {
        float cmax = 0.f;
        for (int k = 0; k < 9; ++k) cmax = std::max(cmax, std::fabs(wf[k * t.C + c]));
        ws[c] = (per_channel ? cmax : gmax) / 127.f;
    }
    std::vector<int8_t> wq(9 * t.C); std::vector<int32_t> bq(t.C), mult(t.C); std::vector<int> sh(t.C);
    for (int c = 0; c < t.C; ++c) {
        for (int k = 0; k < 9; ++k)
            wq[k * t.C + c] = int8_t(std::clamp<long>(std::lround(wf[k * t.C + c] / ws[c]), -127, 127));
        bq[c] = int32_t(std::lround(bf[c] / (in_scale * ws[c])));
        quantize_multiplier(double(in_scale) * ws[c] / t.out_scale, mult[c], sh[c]);
    }
    const int32_t act_min = std::max<int32_t>(-128, t.out_zp);
    const int32_t act_max = std::min<int32_t>(127, t.out_zp + int32_t(std::lround(6.0 / t.out_scale)));
    DwParams p{t.H, t.W, t.C, t.s, in_zp, t.out_zp, mult.data(), sh.data(), act_min, act_max};
    const int Ho = out_dim(t.H, t.s), Wo = out_dim(t.W, t.s);
    std::vector<int8_t> yq(std::size_t(Ho) * Wo * t.C);
    depthwise3x3_s8(xq.data(), wq.data(), bq.data(), yq.data(), p);

    std::vector<float> xf(xq.size()), wdq(wf.size()), bdq(t.C), yref, ytrue;
    for (std::size_t i = 0; i < xq.size(); ++i) xf[i] = in_scale * float(xq[i] - in_zp);
    for (int c = 0; c < t.C; ++c) {
        for (int k = 0; k < 9; ++k) wdq[k * t.C + c] = ws[c] * wq[k * t.C + c];
        bdq[c] = float(bq[c]) * in_scale * ws[c];
    }
    depthwise3x3_ref(xf, wdq, bdq, yref, t.H, t.W, t.C, t.s);   // what int8 should reproduce
    depthwise3x3_ref(xf, wf, bf, ytrue, t.H, t.W, t.C, t.s);    // the original float model
    auto q = [&](float v) { return std::clamp<long>(std::lround(v / t.out_scale) + t.out_zp, -128, 127); };
    int max_err = 0; double sum_true = 0;
    for (std::size_t i = 0; i < yq.size(); ++i) {
        assert(yq[i] >= act_min && yq[i] <= act_max);
        max_err = std::max<int>(max_err, int(std::labs(yq[i] - q(yref[i]))));
        sum_true += double(std::labs(yq[i] - q(ytrue[i])));
    }
    return {max_err, sum_true / double(yq.size())};
}

int main() {
    // Helper unit checks.
    assert(sqrdmulh(INT32_MIN, INT32_MIN) == INT32_MAX);
    assert(sqrdmulh(1 << 30, 1 << 30) == 1 << 29);                 // 0.5 * 0.5 = 0.25 in Q31
    assert(rounding_divide_by_pot(5, 1) == 3 && rounding_divide_by_pot(-5, 1) == -3);
    assert(rounding_divide_by_pot(4, 1) == 2 && rounding_divide_by_pot(-7, 2) == -2);
    int32_t m; int s;
    quantize_multiplier(0.5, m, s);   assert(m == (1 << 30) && s == 0);
    assert(multiply_by_quantized_multiplier(100, m, s) == 50);
    // Ties in SQRDMULH round toward +inf (like the instruction): 1.5 -> 2 but -1.5 -> -1.
    assert(multiply_by_quantized_multiplier(3, m, s) == 2 && multiply_by_quantized_multiplier(-3, m, s) == -1);
    quantize_multiplier(0.0123, m, s);
    assert(multiply_by_quantized_multiplier(100000, m, s) == 1230);
    quantize_multiplier(1.5, m, s);   assert(s == 1 && multiply_by_quantized_multiplier(10, m, s) == 15);

    // SAME geometry: H=8, s=2 -> 4 outputs, pad 0 before / 1 after. H=7, s=2 -> 4 outputs, pad 1 / 1.
    static_assert(out_dim(8, 2) == 4 && pad_before(8, 2) == 0);
    static_assert(out_dim(7, 2) == 4 && pad_before(7, 2) == 1);
    static_assert(out_dim(7, 1) == 7 && pad_before(7, 1) == 1);

    std::mt19937 rng(7);
    const Case cases[] = {
        {7, 7, 24, 1, 6.f / 255, -128},   // ReLU6 over the full int8 range
        {7, 7, 24, 2, 6.f / 255, -128},
        {8, 8, 40, 2, 0.05f, -20},        // act_max = -20 + 120 = 100: the "6" clamp is active
        {5, 9, 3, 2, 0.05f, -20},         // non-square, C < chunk
        {1, 1, 17, 1, 0.03f, -128},       // only the centre tap is in bounds; C = chunk + 1
        {2, 3, 16, 2, 0.04f, 5},
    };
    for (const Case& t : cases) {
        auto [pc_max, pc_mean] = run(t, true, rng);
        auto [pt_max, pt_mean] = run(t, false, rng);
        assert(pc_max <= 1 && pt_max <= 1);   // integer kernel == float math of the quantized model, +-1 LSB
        std::printf("H=%d W=%d C=%d s=%d  mean |err| vs float model: per-channel %.3f LSB, per-tensor %.3f LSB\n",
                    t.H, t.W, t.C, t.s, pc_mean, pt_mean);
    }
    std::puts("c09 ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined c09.cpp`.

Output (`mean |err|` is against the original float model, so it includes weight-quantization error):
```
H=7 W=7 C=24 s=1  mean |err| vs float model: per-channel 0.071 LSB, per-tensor 0.503 LSB
H=7 W=7 C=24 s=2  mean |err| vs float model: per-channel 0.083 LSB, per-tensor 0.409 LSB
H=8 W=8 C=40 s=2  mean |err| vs float model: per-channel 0.044 LSB, per-tensor 0.211 LSB
...
```

## Complexity & bytes moved
- MACs: `Ho * Wo * C * 9` - e.g. 112x112x32 at stride 1: 3.6 M MACs, tiny next to the following 1x1 conv.
- Bytes: input read ~`9/stride^2` times per pixel from cache (each pixel feeds up to 9 outputs), weights `9C` bytes
  (stay in registers/L1), output `Ho*Wo*C`, plus 8 bytes/channel of multiplier+shift and 4 of bias.
- **Arithmetic intensity is low** (~9 MAC per input byte best case, 1 MAC per weight byte per pixel): depthwise is
  usually memory/latency-bound, not MAC-bound. On NPUs it often runs at a small fraction of peak because the MAC array
  is built for channel reduction, which depthwise does not have.
- Scratch: `16 * 4 = 64` bytes of accumulators per chunk.

## Why per-channel matters especially for depthwise
- In a regular conv each output channel sums over all input channels, and channel ranges average out somewhat. In
  depthwise **each output channel is computed from one 3x3 filter only**, and after batch-norm folding the per-channel
  gamma/sigma factors can differ by 100x or more.
- Per-tensor scale is set by the largest channel: in the test, the smallest channel (|w| <= 0.02) against a global max
  of 1.28 gets `0.02 / (1.28/127) ~ 2` - weights collapse to {-2..2}, or all zero for truly small channels. Per-channel
  gives every filter the full [-127, 127]. This is the reason MobileNet v1/v2 per-tensor PTQ was historically poor and
  why TFLite made per-channel weights mandatory for conv/depthwise in the int8 spec.
- Cost is negligible: a multiplier/shift/bias per channel (12 bytes) and a per-channel load in the epilogue.
- Activations stay per-tensor: per-channel activation scales would break the shared-zero-point arithmetic of the
  next layer's reduction.

## Pitfalls
- **Padding with 0 instead of `zp_in`** (or subtracting zp but still accumulating padded taps as `0 - zp_in`).
- **SAME padding asymmetry** - for even `H` with stride 2 TF pads 0 before, 1 after; getting it backwards shifts the
  whole feature map by one pixel and still "looks" plausible.
- **SQRDMULH rounding:** ties round toward +inf (`-1.5 -> -1`), while the rounding shift rounds ties away from zero.
  Using `std::round` or plain `>>` gives off-by-one results that fail bit-exact tests.
- `INT32_MIN * INT32_MIN` in the high-mul is the one saturating case.
- `x * (1 << left_shift)` can overflow for multipliers > 1; clamp or pre-check.
- Bias must be quantized with `s_in * s_w[c]` (per channel!), not `s_out`.
- `quantize_multiplier` rounding the mantissa up to exactly 2^31 - must renormalize (`q /= 2, ++shift`).
- Forgetting to clamp to `act_min/act_max` after adding `zp_out` (clamp in the quantized domain, not before).

## Follow-ups a senior interviewer asks
- **What comes next in MobileNet?** A pointwise 1x1 conv: `[H*W] x [C_in]` times `[C_in] x [C_out]` - that *is* a GEMM
  (see [C08](c08-tiled-int8-gemm.md)): `M = H*W` pixels, `K = C_in`, `N = C_out`. NHWC makes each pixel's channel
  vector contiguous, so no im2col is needed. It holds ~90% of the block's MACs.
- **Fuse depthwise + pointwise?** Yes: compute a strip of depthwise output rows into a small int8 buffer and feed it
  straight into the 1x1 GEMM; saves writing/reading the full intermediate tensor (a big arena win on MCUs).
- **Speed up the borders?** Split into interior (no bounds checks, fully unrolled 9 taps) and border loops;
  CMSIS-NN's `arm_depthwise_conv_3x3_s8` and `_opt` variants do exactly this.
- **Why fold `-zp_in` into the loop rather than into bias?** For depthwise you can precompute
  `bias'[c] = bias[c] - zp_in * sum(w[c])` only for interior pixels; at borders fewer taps contribute, so the
  correction differs per border position. Simpler to subtract per tap (Helium: `VADD` of a broadcast offset).
- **Dequantize-to-float alternative?** On Cortex-M with FPU it is possible but 4x the memory traffic and no bit
  exactness with the reference - int8 with fixed-point requant is what matches TFLite Micro / NPU outputs.
- **How do you verify bit-exactness in CI?** Golden vectors generated by the TFLite reference kernel for random
  shapes (including H=1, even/odd sizes, C not multiple of the vector width) and compared byte-for-byte; our float
  comparison (+-1 LSB) is the sanity layer on top.
