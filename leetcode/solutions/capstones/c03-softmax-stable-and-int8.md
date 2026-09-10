# Capstone 3: Softmax - numerically stable fp32 and integer-only int8

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md)

## Task
1. Implement a numerically stable fp32 softmax and log-softmax over a vector of logits.
2. Implement an int8 softmax with no floating point at inference time: int8 logits with scale `s_in` in,
   probabilities with scale 1/256 out (int8 with zp = -128, or uint8 with zp = 0). Compare against float and
   explain where precision is lost.

## Clarifying questions to ask first
- Vector length range (10-class classifier vs 1000 classes vs a 4096-token attention row)? Drives accumulator width.
- Output format: the TFLite int8 spec fixes output scale 1/256 and zp -128. uint8 needed too?
- Is `beta` (temperature) used? It folds into the LUT for free.
- Is the input scale known at prepare time? (Yes in static-quantized graphs -> LUT can be built offline.)
- Do we actually need the probabilities? For argmax/top-1 you can skip softmax entirely (monotonic).
- Accuracy contract: bit-exact with a reference runtime, or 1 LSB?

## Constraints / assumptions
- fp32: any finite input, including very large logits (no overflow, no NaN).
- int8: `x_i - max` is in `[-255, 0]` (both int8), so `exp(s_in * (x_i - max))` takes at most 256 distinct values.
- Input zero point is irrelevant: softmax is shift-invariant and we only use differences.
- `n <= 2047` so that the int32 sum of Q20 LUT entries cannot overflow (asserted; see follow-ups for more).

## Approach
**fp32.** `softmax(x) = softmax(x - c)` for any constant `c`. With `c = max(x)`, every exponent is `<= 0`, so
`exp` is in `(0, 1]` (no overflow) and at least one term equals 1 (sum `>= 1`, no division by ~0). Compute one
reciprocal and multiply. **log-softmax** = `(x_i - m) - log(sum exp(x_j - m))` (log-sum-exp); never compute
`log(softmax)` because softmax underflows to 0 and `log(0) = -inf` - the test shows `exp(-200)` becoming 0 while
log-softmax stays exactly -200.

**int8 pipeline:**
1. **Max in the integer domain** - exact, no dequantization.
2. **exp via LUT**: `d = max - x_i` in `[0, 255]`; `lut[d] = round(exp(-beta*s_in*d) * 2^20)`. 256 entries x 4 B =
   1 KiB, built once at prepare time. Replaces the most expensive op with one load.
3. **int32 sum**: largest term is exactly `2^20`, so `sum` is in `[2^20, n*2^20]`.
4. **One reciprocal**: `recip = round(2^44 / sum)` (one integer divide per vector, not per element). Then
   `p_i * 256 = (lut[d_i] * recip) >> 36` with rounding - a 32x32->64 multiply (one `UMULL` on Cortex-M).
5. **Zero point + clamp**: add `-128` (int8) or `0` (uint8); `p = 1.0` gives 256, which saturates to 255/127.

**Where precision dies (in order of impact):**
- **Output quantization (dominant).** Step is 1/256: any probability below 1/512 becomes exactly 0, and the top
  probability cannot exceed 255/256. Low-probability classes are indistinguishable; do not take log of int8 output.
- **Input quantization.** Logits are only known to `s_in`; a difference of one step changes the ratio of two
  probabilities by `exp(s_in)` (10% at `s_in = 0.1`). Large `s_in` -> coarse probabilities; small `s_in` -> the
  int8 range clips logits at `255*s_in` apart (at `s_in = 0.02`, everything more than 5.1 below the max is
  clamped, so tail classes get too much mass).
- **LUT resolution.** Entries below `2^-21` round to 0 (differences beyond ~14.5 in real units) - harmless, those
  are far below 1/512 anyway. A Q15 uint16 LUT (512 B) is usually still fine for small `n`.
- **Reciprocal.** `recip >= 2^13`, so its relative rounding error is `< 2^-14` - under 0.02 LSB at the output.
- **Accumulation overflow** is the correctness trap: `n * 2^20` must fit in int32.

## Code
```cpp
// softmax.cpp - stable fp32 softmax / log-softmax and an integer-only int8 softmax.
// g++ -std=c++20 -Wall -Wextra -O2 softmax.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <limits>
#include <random>
#include <vector>

// ---------------------------------------------------------------------------
// fp32: subtract the max so every exp argument is <= 0 -> exp in (0, 1], no overflow,
// and the largest term is exactly 1 so the sum is >= 1 (no divide-by-~0).
// ---------------------------------------------------------------------------
void softmax_f32(const float* x, int n, float* y) {
    const float m = *std::max_element(x, x + n);
    float sum = 0.0f;
    for (int i = 0; i < n; ++i) { y[i] = std::exp(x[i] - m); sum += y[i]; }
    const float inv = 1.0f / sum;  // one divide, n multiplies
    for (int i = 0; i < n; ++i) y[i] *= inv;
}

// log_softmax_i = (x_i - m) - log(sum_j exp(x_j - m)). Never takes log of a tiny p.
void log_softmax_f32(const float* x, int n, float* y) {
    const float m = *std::max_element(x, x + n);
    float sum = 0.0f;
    for (int i = 0; i < n; ++i) sum += std::exp(x[i] - m);
    const float lse = std::log(sum);
    for (int i = 0; i < n; ++i) y[i] = (x[i] - m) - lse;
}

// ---------------------------------------------------------------------------
// int8 softmax. Input: int8 logits with scale s_in (zero point cancels in x_i - max).
// Output: probability with scale 1/256; int8 uses zp = -128 (TFLite), uint8 uses zp = 0.
// ---------------------------------------------------------------------------
constexpr int kLutFracBits = 20;       // exp(0) = 2^20
constexpr int kMaxN = (1 << (31 - kLutFracBits)) - 1;  // sum of n entries fits int32

struct SoftmaxLut {
    uint32_t e[256];  // e[d] = round(exp(-beta * s_in * d) * 2^20), d = max - x_i in [0, 255]
};

// Prepare time (scale known offline): 256 exp() calls once, none per inference.
void softmax_lut_init(SoftmaxLut& lut, float s_in, float beta = 1.0f) {
    for (int d = 0; d < 256; ++d)
        lut.e[d] = static_cast<uint32_t>(
            std::lround(std::exp(-static_cast<double>(beta) * s_in * d) * (1 << kLutFracBits)));
}

template <typename OutT>
void softmax_q(const int8_t* x, int n, const SoftmaxLut& lut, int32_t out_zp, OutT* y) {
    assert(n >= 1 && n <= kMaxN);
    // 1) integer max
    int32_t m = x[0];
    for (int i = 1; i < n; ++i) m = std::max<int32_t>(m, x[i]);
    // 2) exp via LUT, int32 sum. Largest term is 2^20, so sum in [2^20, n * 2^20].
    int32_t sum = 0;
    for (int i = 0; i < n; ++i) sum += static_cast<int32_t>(lut.e[m - x[i]]);
    // 3) one reciprocal: recip = 2^44 / sum  (in [2^13, 2^24]) - no per-element divide.
    const int64_t recip = ((int64_t{1} << 44) + sum / 2) / sum;
    // 4) p_i * 256 = e_i * 256 / sum = (e_i * recip) >> 36, rounded; then zp + clamp.
    constexpr int32_t lo = std::numeric_limits<OutT>::min(), hi = std::numeric_limits<OutT>::max();
    for (int i = 0; i < n; ++i) {
        const int64_t prod = static_cast<int64_t>(lut.e[m - x[i]]) * recip;
        int32_t q = static_cast<int32_t>((prod + (int64_t{1} << 35)) >> 36) + out_zp;
        y[i] = static_cast<OutT>(std::clamp(q, lo, hi));  // p = 1.0 -> 256 saturates to 255
    }
}

inline void softmax_s8(const int8_t* x, int n, const SoftmaxLut& l, int8_t* y) { softmax_q(x, n, l, -128, y); }
inline void softmax_u8(const int8_t* x, int n, const SoftmaxLut& l, uint8_t* y) { softmax_q(x, n, l, 0, y); }

// ---------------------------------------------------------------------------
// Tests
// ---------------------------------------------------------------------------
static int max_err_vs_float(const std::vector<int8_t>& q, float s_in) {
    const int n = static_cast<int>(q.size());
    std::vector<float> xf(n), pf(n);
    for (int i = 0; i < n; ++i) xf[i] = s_in * q[i];  // zp irrelevant (shift-invariant)
    softmax_f32(xf.data(), n, pf.data());
    SoftmaxLut lut;
    softmax_lut_init(lut, s_in);
    std::vector<int8_t> ys(n);
    std::vector<uint8_t> yu(n);
    softmax_s8(q.data(), n, lut, ys.data());
    softmax_u8(q.data(), n, lut, yu.data());
    int worst = 0;
    for (int i = 0; i < n; ++i) {
        const long ref = std::clamp<long>(std::lround(pf[i] * 256.0f), 0, 255);
        worst = std::max(worst, static_cast<int>(std::labs(ref - yu[i])));
        assert(ys[i] + 128 == yu[i]);  // same value, different zero point
    }
    return worst;
}

int main() {
    // fp32 stability: huge logits would overflow exp() without max subtraction.
    {
        const float x[3] = {1000.f, 1001.f, 1002.f};
        float y[3], z[3];
        softmax_f32(x, 3, y);
        const float xs[3] = {0.f, 1.f, 2.f};  // shift-invariant
        softmax_f32(xs, 3, z);
        float s = 0;
        for (int i = 0; i < 3; ++i) { assert(std::isfinite(y[i])); assert(std::fabs(y[i] - z[i]) < 1e-6f); s += y[i]; }
        assert(std::fabs(s - 1.0f) < 1e-6f);
        assert(std::fabs(y[2] - 0.66524096f) < 1e-6f);
    }
    // log-softmax: finite even when softmax underflows to 0.
    {
        const float x[2] = {0.f, -200.f};
        float p[2], lp[2];
        softmax_f32(x, 2, p);
        log_softmax_f32(x, 2, lp);
        assert(p[1] == 0.0f);                       // exp(-200) underflows fp32
        assert(std::fabs(lp[1] - (-200.0f)) < 1e-4f);  // but log-softmax is exact
        assert(std::fabs(lp[0]) < 1e-6f);
        const float x2[4] = {0.5f, -1.f, 2.f, 0.f};
        float p2[4], lp2[4];
        softmax_f32(x2, 4, p2);
        log_softmax_f32(x2, 4, lp2);
        for (int i = 0; i < 4; ++i) assert(std::fabs(std::log(p2[i]) - lp2[i]) < 1e-5f);
    }
    // int8 hand checks.
    {
        SoftmaxLut lut;
        softmax_lut_init(lut, 0.1f);
        const int8_t eq[4] = {7, 7, 7, 7};
        uint8_t yu[4];
        softmax_u8(eq, 4, lut, yu);
        for (uint8_t v : yu) assert(v == 64);        // 0.25 * 256
        const int8_t one[1] = {-100};
        int8_t ys[1];
        softmax_s8(one, 1, lut, ys);
        assert(ys[0] == 127);                         // p = 1 saturates: 256 - 128 -> 127
        const int8_t far[2] = {127, -128};            // diff 255: exp(-25.5) ~ 0
        softmax_u8(far, 2, lut, yu);
        assert(yu[0] == 255 && yu[1] == 0);
    }
    // int8 vs float reference, several scales and lengths: <= 1 LSB (of 1/256).
    std::mt19937 rng(42);
    std::uniform_int_distribution<int> U(-128, 127);
    int worst = 0;
    for (float s_in : {0.02f, 0.0625f, 0.1f, 0.25f})
        for (int n : {1, 2, 10, 100, 1000, kMaxN}) {
            std::vector<int8_t> q(n);
            for (auto& v : q) v = static_cast<int8_t>(U(rng));
            worst = std::max(worst, max_err_vs_float(q, s_in));
        }
    assert(worst <= 1);
    std::printf("int8 softmax max error: %d LSB (1/256)\nok\n", worst);
}
```

## Complexity & bytes moved
- Both versions: 2-3 passes over `n` elements, `O(n)` time, `O(1)` extra space (in-place friendly).
- fp32: `n` exps (tens of cycles each, far more without an FPU), `n` multiplies, 1 divide. Reads `4n` B twice,
  writes `4n` B.
- int8: `n` LUT loads (1 KiB table stays in L1 / TCM), `n` 64-bit multiplies, 1 integer divide. Reads `n` B two to
  three times, writes `n` B - 4x less traffic than fp32, and no `exp` in the loop.
- A fused version keeps `x` in registers/L1: max pass, exp+sum pass, normalize pass. For long rows (attention),
  an **online softmax** does max and sum in one pass: when the running max rises from `m` to `m'`, rescale
  `sum *= exp(m - m')`.

## Pitfalls
- Skipping max subtraction: `exp(89)` overflows fp32 to inf -> inf/inf = NaN.
- `log(softmax(x))` instead of log-sum-exp: -inf for underflowed entries, NaN gradients in training.
- int8: computing `x_i - max` in int8 (wraps); do it in int32. Index the LUT with `max - x_i`, not `x_i - max`.
- Forgetting that `p = 1.0` maps to 256 - saturate to the output type max.
- Dividing per element (slow) or computing `recip = 2^k / sum` with too few bits (visible bias on large outputs).
- Overflow in the sum for long rows - pick LUT fraction bits from the maximum `n`, or accumulate in int64.
- Building the LUT per inference (256 `exp` calls) instead of at prepare time.
- Sum order: summing floats of very different magnitudes; with max subtraction the dominant term is 1, which helps.

## Follow-ups a senior interviewer asks (with answers)
- **Why is softmax shift-invariant?** `exp(x_i - c) / sum exp(x_j - c)` - the `exp(-c)` factor cancels. That also
  means the input zero point cancels in the int8 version.
- **Do we need softmax at inference?** For top-1 classification, no: argmax of logits equals argmax of
  probabilities. Skip it and save the latency. Needed when thresholds or calibrated confidences are required.
- **What does TFLite / CMSIS-NN do?** TFLite reference int8 softmax uses a LUT approach like this; CMSIS-NN's
  `arm_softmax_s8` uses gemmlowp fixed-point `exp_on_negative_values` on Q5.26 and a fixed-point reciprocal
  (Newton-Raphson) - no LUT, but more ALU work. Both avoid floats entirely.
- **Longer vectors (e.g. 4096 attention scores)?** Reduce LUT fraction bits (Q16 allows 32767 elements), or
  accumulate in int64 / uint32 with a known bound; attention usually runs softmax in fp16/fp32 anyway.
- **int16 softmax?** Difference range grows to 65535, so a direct LUT is too big; use a two-level LUT (exp(a+b) =
  exp(a)*exp(b)) or interpolated 513-entry LUT (TFLite's int16 path).
- **How do you validate?** Sweep scales (small and large), lengths 1..max, ties, all-equal rows (exact 1/n),
  extreme differences (255), and compare against float on dequantized inputs as done above.
- **What about temperature / beta?** Fold `beta * s_in` into the LUT; zero runtime cost.
