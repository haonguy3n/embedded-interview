# Capstone 2: int8 fully connected layer

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md)

## Task
Implement a quantized fully connected (dense) layer `y = W x + b` with int8 activations and weights, int32
accumulation and int32 bias, and requantize the result to int8 using only integer arithmetic (multiplier + shift).
Support a fused activation clamp (ReLU / ReLU6). Show that it matches a float reference to within 1 LSB.

## Clarifying questions to ask first
- Quantization scheme: per-tensor or per-channel weight scales? Symmetric weights (zp = 0)? Asymmetric activations?
  (TFLite int8 spec: weights symmetric per-channel, activations asymmetric per-tensor, bias int32 at `sx*sw`.)
- Rounding mode expected (must match the reference runtime bit-for-bit, or is 1 LSB ok)?
- Weight layout: `[out][in]` row-major (TFLite) or transposed? Batch size?
- Is a fused activation required? Output type int8 or uint8?
- Target ISA (Cortex-M with SMLAD, Cortex-A with SDOT, x86 with VNNI)? That changes the inner loop shape.
- Can weights be preprocessed at load time (row sums, reordering/packing)? Usually yes - they are constants.

## Constraints / assumptions
- `real_x = sx*(qx - zx)`, `real_w = sw*qw` (zw = 0), `real_b = sx*sw*qb`, `real_y = sy*(qy - zy)`.
- Weights in `[-127, 127]` (symmetric, avoiding -128 so `-w` never overflows and SIMD tricks stay safe).
- `|qw * (qx - zx)| <= 127 * 255`, so int32 accumulation is safe for `in_dim` up to ~66,000. Real layers are far smaller.
- No allocation in the hot path; `bias_eff` is precomputed once at model-load time.

## Approach
1. **Derive the integer equation.**
   `real_y_i = sx*sw * ( sum_j qw_ij*(qx_j - zx) + qb_i )`, so
   `qy_i = zy + round( M * acc_i )`, with `M = sx*sw/sy` and `acc_i = sum_j qw_ij*(qx_j - zx) + qb_i`.
2. **Hoist the zero-point term out of the inner loop.**
   `sum_j qw_ij*(qx_j - zx) = sum_j qw_ij*qx_j - zx * sum_j qw_ij`. The second part depends only on the constant
   weights, so fold it into the bias once: `bias_eff_i = qb_i - zx * rowsum_i`. The hot loop is now a pure
   `int8 x int8 -> int32` dot product - exactly what SDOT/SMLAD/VNNI accelerate - with no per-element subtract.
   (If weights were asymmetric too, you would also need `- zw * sum_j qx_j` per input vector, plus a constant
   `in_dim*zx*zw`; that is why weights are kept symmetric.)
3. **Requantize with integer-only math.** Represent `M` as `m0 * 2^(shift-31)` with `m0` in `[2^30, 2^31)`
   (Q31 mantissa from `frexp`). Then `round(M*acc)` = `rounding_divide_by_pot(sqrdmulh(acc, m0), -shift)`.
   `sqrdmulh` = ARM `SQRDMULH`: rounding, doubling, high half of a 32x32 multiply. Full treatment in
   [drill d02](../drills/d02-requantize.md); the helpers here are self-contained.
4. **Add output zero point, clamp** to `[act_min, act_max]`. Fused ReLU is simply `act_min = zy` (the quantized
   value of real 0); ReLU6 adds `act_max = zy + round(6/sy)`. Free, because we clamp to int8 anyway.

## Code
```cpp
// fc_s8.cpp - int8 fully connected layer (TFLite/CMSIS-NN style quantization).
// g++ -std=c++20 -Wall -Wextra -O2 fc_s8.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <limits>
#include <random>
#include <vector>

// ---------------------------------------------------------------------------
// Fixed-point requantization helpers (gemmlowp semantics; see drills/d02).
// ---------------------------------------------------------------------------
// ARM SQRDMULH: (a*b*2 + 2^31) >> 32, i.e. round(a*b / 2^31), saturating.
inline int32_t sqrdmulh(int32_t a, int32_t b) {
    if (a == INT32_MIN && b == INT32_MIN) return INT32_MAX;  // only overflow case
    const int64_t ab = static_cast<int64_t>(a) * b;
    const int64_t nudge = ab >= 0 ? (int64_t{1} << 30) : (1 - (int64_t{1} << 30));
    return static_cast<int32_t>((ab + nudge) / (int64_t{1} << 31));  // truncating div
}

// Arithmetic right shift with round-half-away-from-zero. exp in [0, 31].
inline int32_t rounding_divide_by_pot(int32_t x, int exp) {
    assert(exp >= 0 && exp <= 31);
    const int64_t mask = (int64_t{1} << exp) - 1;
    const int64_t rem = x & mask;
    const int64_t thr = (mask >> 1) + (x < 0 ? 1 : 0);
    return (x >> exp) + (rem > thr ? 1 : 0);  // >> on negative is arithmetic in C++20
}

// real multiplier M > 0  ->  M ~= m0 * 2^-31 * 2^shift, m0 in [2^30, 2^31).
inline void quantize_multiplier(double M, int32_t& m0, int& shift) {
    assert(M > 0.0);
    const double q = std::frexp(M, &shift);  // M = q * 2^shift, q in [0.5, 1)
    int64_t qf = std::llround(q * static_cast<double>(int64_t{1} << 31));
    if (qf == (int64_t{1} << 31)) { qf /= 2; ++shift; }
    m0 = static_cast<int32_t>(qf);
}

inline int32_t multiply_by_quantized_multiplier(int32_t acc, int32_t m0, int shift) {
    const int left = shift > 0 ? shift : 0;
    const int right = shift > 0 ? 0 : -shift;
    int64_t x = static_cast<int64_t>(acc) * (int64_t{1} << left);
    x = std::clamp<int64_t>(x, INT32_MIN, INT32_MAX);
    return rounding_divide_by_pot(sqrdmulh(static_cast<int32_t>(x), m0), right);
}

// ---------------------------------------------------------------------------
// FC layer.  real_x = sx*(qx - zx)   (asymmetric int8 activations)
//            real_w = sw*qw          (symmetric int8 weights, zw = 0)
//            bias   : int32, scale sx*sw, zero point 0
//            real_y = sy*(qy - zy)
// acc_i = sum_j qw[i][j]*(qx[j]-zx) + b_i
//       = sum_j qw[i][j]*qx[j]  +  (b_i - zx * sum_j qw[i][j])   <- second term is constant
// ---------------------------------------------------------------------------
struct FcParams {
    int in_dim, out_dim;
    int32_t in_zp, out_zp;
    int32_t out_mult;  // m0
    int out_shift;     // power-of-two exponent (negative = right shift)
    int32_t act_min, act_max;  // e.g. [out_zp, 127] = fused ReLU
};

// Offline / init-time: fold bias and input zero point. Weights are constant, so
// this runs once, not per inference.
void fc_prepare(const FcParams& p, const int8_t* w, const int32_t* bias, int32_t* bias_eff) {
    for (int i = 0; i < p.out_dim; ++i) {
        int32_t row_sum = 0;
        for (int j = 0; j < p.in_dim; ++j) row_sum += w[i * p.in_dim + j];
        bias_eff[i] = (bias ? bias[i] : 0) - p.in_zp * row_sum;
    }
}

// Hot path: pure int8 x int8 -> int32 dot products, then requantize + clamp.
void fc_s8(const FcParams& p, const int8_t* x, const int8_t* w,
           const int32_t* bias_eff, int8_t* y) {
    for (int i = 0; i < p.out_dim; ++i) {
        const int8_t* wr = w + i * p.in_dim;
        int32_t acc = 0;
        for (int j = 0; j < p.in_dim; ++j)  // vectorizes to SDOT / PMADDWD / SMLAD
            acc += static_cast<int32_t>(wr[j]) * static_cast<int32_t>(x[j]);
        acc += bias_eff[i];
        int32_t q = multiply_by_quantized_multiplier(acc, p.out_mult, p.out_shift);
        q += p.out_zp;
        q = std::clamp(q, p.act_min, p.act_max);
        y[i] = static_cast<int8_t>(q);
    }
}

// ---------------------------------------------------------------------------
// Tests
// ---------------------------------------------------------------------------
struct QParams { double scale; int32_t zp; };

static QParams choose_asym(float lo, float hi) {  // int8 [-128, 127]
    lo = std::min(lo, 0.0f); hi = std::max(hi, 0.0f);  // 0 must be representable
    const double s = (static_cast<double>(hi) - lo) / 255.0;
    const int32_t zp = static_cast<int32_t>(std::lround(-128.0 - lo / s));
    return {s, std::clamp(zp, -128, 127)};
}
static int8_t quant(float v, QParams q) {
    const long r = std::lround(v / q.scale) + q.zp;
    return static_cast<int8_t>(std::clamp<long>(r, -128, 127));
}

static int run_case(int in_dim, int out_dim, bool relu, unsigned seed) {
    std::mt19937 rng(seed);
    std::uniform_real_distribution<float> Ux(-0.7f, 2.3f), Uw(-0.5f, 0.5f), Ub(-1.f, 1.f);
    std::vector<float> xf(in_dim), wf(in_dim * out_dim), bf(out_dim);
    for (auto& v : xf) v = Ux(rng);
    for (auto& v : wf) v = Uw(rng);
    for (auto& v : bf) v = Ub(rng);

    // Quantize: activations asymmetric, weights symmetric per-tensor, bias int32 @ sx*sw.
    const QParams qx = choose_asym(*std::min_element(xf.begin(), xf.end()),
                                   *std::max_element(xf.begin(), xf.end()));
    float wmax = 0; for (float v : wf) wmax = std::max(wmax, std::fabs(v));
    const QParams qw{wmax / 127.0, 0};
    std::vector<int8_t> x(in_dim), w(in_dim * out_dim);
    std::vector<int32_t> b(out_dim);
    for (int j = 0; j < in_dim; ++j) x[j] = quant(xf[j], qx);
    for (std::size_t k = 0; k < wf.size(); ++k)
        w[k] = static_cast<int8_t>(std::clamp<long>(std::lround(wf[k] / qw.scale), -127, 127));
    for (int i = 0; i < out_dim; ++i)
        b[i] = static_cast<int32_t>(std::lround(bf[i] / (qx.scale * qw.scale)));

    // Float reference on the DEQUANTIZED operands (isolates the integer pipeline's error).
    std::vector<double> yref(out_dim);
    float ylo = 0, yhi = 0;
    for (int i = 0; i < out_dim; ++i) {
        double s = b[i] * qx.scale * qw.scale;
        for (int j = 0; j < in_dim; ++j)
            s += (qw.scale * w[i * in_dim + j]) * (qx.scale * (x[j] - qx.zp));
        yref[i] = s;
        ylo = std::min(ylo, static_cast<float>(s)); yhi = std::max(yhi, static_cast<float>(s));
    }
    const QParams qy = choose_asym(ylo, yhi);

    FcParams p{in_dim, out_dim, qx.zp, qy.zp, 0, 0, relu ? qy.zp : -128, 127};
    quantize_multiplier(qx.scale * qw.scale / qy.scale, p.out_mult, p.out_shift);
    std::vector<int32_t> beff(out_dim);
    std::vector<int8_t> y(out_dim);
    fc_prepare(p, w.data(), b.data(), beff.data());
    fc_s8(p, x.data(), w.data(), beff.data(), y.data());

    int max_err = 0;
    for (int i = 0; i < out_dim; ++i) {
        long r = std::lround(yref[i] / qy.scale) + qy.zp;
        r = std::clamp<long>(r, p.act_min, p.act_max);
        max_err = std::max(max_err, static_cast<int>(std::labs(r - y[i])));
        if (relu) assert(y[i] >= qy.zp);  // real value >= 0
    }
    return max_err;
}

int main() {
    // Helper sanity.
    assert(sqrdmulh(INT32_MIN, INT32_MIN) == INT32_MAX);
    assert(sqrdmulh(1 << 30, 1 << 30) == 1 << 29);        // 0.5 * 0.5 = 0.25 in Q31
    assert(rounding_divide_by_pot(5, 1) == 3);            // 2.5 -> 3
    assert(rounding_divide_by_pot(-5, 1) == -3);          // -2.5 -> -3 (away from zero)
    assert(rounding_divide_by_pot(-4, 1) == -2);
    assert(rounding_divide_by_pot(7, 0) == 7);
    int32_t m0; int sh;
    quantize_multiplier(0.25, m0, sh);
    assert(m0 == (1 << 30) && sh == -1);
    assert(multiply_by_quantized_multiplier(1000, m0, sh) == 250);
    quantize_multiplier(3.0, m0, sh);                     // M > 1 -> left shift path
    assert(multiply_by_quantized_multiplier(100, m0, sh) == 300);

    // Hand-checked tiny layer: M = 1, zp_in = 3, zp_out = -1.
    {
        FcParams p{2, 1, 3, -1, 0, 0, -128, 127};
        quantize_multiplier(1.0, p.out_mult, p.out_shift);
        const int8_t x[2] = {5, 1}, w[2] = {2, -3};
        const int32_t b[1] = {10};
        int32_t beff[1]; int8_t y[1];
        fc_prepare(p, w, b, beff);
        assert(beff[0] == 10 - 3 * (2 - 3));              // 13
        fc_s8(p, x, w, beff, y);
        // 2*(5-3) + -3*(1-3) + 10 = 20 -> +zp_out -> 19
        assert(y[0] == 19);
        p.act_max = 10;                                   // clamp check
        fc_s8(p, x, w, beff, y);
        assert(y[0] == 10);
    }

    // Randomized vs float reference: <= 1 LSB.
    int worst = 0;
    unsigned seed = 1;
    for (int in_dim : {1, 7, 64, 256, 1000})
        for (int out_dim : {1, 10, 33})
            for (bool relu : {false, true})
                worst = std::max(worst, run_case(in_dim, out_dim, relu, seed++));
    assert(worst <= 1);
    std::printf("max error vs float reference: %d LSB\nok\n", worst);
}
```

## Complexity & bytes moved
- **Compute**: `out_dim * in_dim` MACs; requantization is `O(out_dim)` - negligible for big `in_dim`.
- **Bytes**: weights `out_dim*in_dim` bytes (read once per inference - FC is *memory bound* at batch 1: one MAC per
  weight byte), input `in_dim` bytes (re-read per row, stays in L1), bias `4*out_dim`, output `out_dim`.
  e.g. 1024x1000 FC = 1 MB of weights streamed per inference: on an MCU at 100 MB/s flash that is ~10 ms no matter
  how fast the MACs are. That is why int8 (4x less traffic than fp32) matters more for FC than for conv.
- **Precompute saving**: removes `in_dim` subtracts per row (or, in CMSIS-NN's style, an add of the offset to every
  input element) and keeps the inner loop in the exact form the dot-product instructions want.
- **Memory**: `4*out_dim` bytes for `bias_eff` (replaces the original bias, so zero net cost if you overwrite).

## Pitfalls
- Forgetting the zero-point correction, or applying it inside the loop per element (slow) - or with the wrong sign.
- Accumulating in int16: `127*128` fits, but the sum of two does not. Always int32 (SMLAD accumulates in 32 bits).
- `int8_t * int8_t` promotes to `int`, fine; but `uint8` weights with a signed input need explicit casts.
- `quantize_multiplier` edge case: `llround(q*2^31)` can round up to exactly `2^31` - renormalize (`m0/=2, ++shift`).
- Right shift of a negative number is arithmetic only since C++20 (implementation-defined before); rounding must be
  half-away-from-zero (gemmlowp) to match TFLite, not plain truncation (biases negatives by up to 1 LSB).
- `sqrdmulh(INT32_MIN, INT32_MIN)` overflows - saturate.
- Shift range: extremely small `M` gives right shifts > 31; clamp or treat as zero output.
- Weight value -128 in a symmetric scheme: breaks some SIMD paths and asymmetry; clamp weights to `[-127, 127]`.
- Bias quantized at the wrong scale (must be `sx*sw`, zp 0), or rounded to int8 instead of int32.

## Follow-ups a senior interviewer asks (with answers)
- **Per-channel weights?** Each output row gets its own `sw_i`, so its own `(m0_i, shift_i)` - arrays instead of scalars.
  Nothing else changes, because the zero-point fold is per row already. Per-channel recovers most of the accuracy
  loss of per-tensor on conv/depthwise weights with very different ranges per channel.
- **Why symmetric weights but asymmetric activations?** Asymmetric activations use the full int8 range after ReLU
  (which is all non-negative). Weights are roughly zero-centered, so symmetric loses little, and `zw = 0` removes
  the `zw * sum(x)` term which would depend on the *input* and could not be precomputed.
- **Why not just use float for the rescale?** Many MCUs lack an FPU (or have single-precision only, with a different
  rounding result), and bit-exactness against the reference runtime / NPU requires a defined integer rounding.
- **How would you speed up the inner loop on Cortex-M4/M7?** Pack pairs of int8 into int16 lanes (SXTB16) and use
  SMLAD (dual 16x16 MAC into int32); process 2-4 output rows at once so each loaded input word is reused
  across rows (register blocking). On Cortex-A: SDOT does 4 int8 MACs per lane, 16 per instruction.
- **Batch > 1?** It becomes a GEMM: weights are reused across the batch, turning the memory-bound FC compute-bound -
  tile so a weight panel stays in cache.
- **Where does the error come from?** The input and weight quantization (dominant, modeled by the dequantized
  float reference), then one rounding in requantize (<= 0.5 LSB) and the Q31 approximation of `M` (~2^-31 relative,
  only matters at rounding ties). Hence 0-1 LSB vs float on the same quantized operands.
- **Overflow of the accumulator?** Bound: `in_dim * 127 * 255 + |bias|`. For `in_dim` beyond ~60k split the reduction
  or use int64; mention it, then note real models never get close.
- **Weight-only int8 (fp32 activations)?** Common for LLM/transformer layers on CPU: dequantize weights on the fly
  per block; saves bandwidth (the actual bottleneck) without requantizing activations.
