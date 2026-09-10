# D07. Quantized multiplier + affine quantization parameters

**Type:** Custom drill (no LeetCode equivalent) · **Pattern:** Offline quantization math / fixed-point encoding

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
1. Given a real rescale factor `M = input_scale * weight_scale / output_scale`, produce the `int32` multiplier and
   shift consumed by [D02 requantize](./d02-requantize.md), exactly like TFLite `QuantizeMultiplier`:
   `M ~= mult * 2^(shift - 31)` with `mult` in `[2^30, 2^31)`.
2. Implement affine quantization `real = scale * (q - zero_point)`: choose `scale`/`zero_point` from a
   `[min, max]` range (asymmetric, for activations) or an abs-max (symmetric, for weights, per-tensor or
   per-channel), plus `quantize` / `dequantize` for int8.
Example: `M = 0.0123 = 0.7872 * 2^-6` -> `mult = round(0.7872 * 2^31) = 1690499128`, `shift = -6`.

## Constraints / assumptions
- Multiplier/params are computed offline (converter, or model init) in double; the runtime is integer-only.
- int8 activations use `[-128, 127]` with a zero point; int8 weights are symmetric in `[-127, 127]`, zp = 0
  (TFLite spec) - so the `sum(x_zp * w_zp)` cross terms vanish and per-channel scales are cheap.
- Bias is int32 with `scale = input_scale * weight_scale[c]` and zp = 0.

## Approach
- **QuantizeMultiplier.** `std::frexp(M, &shift)` splits `M = q * 2^shift`, `q in [0.5, 1)`. Encode `q` in Q31:
  `mult = llround(q * 2^31)`. Edge case: `q` just below 1 rounds to exactly `2^31`, which does not fit in int32 -
  halve it (`2^30`) and increment `shift`. If `shift < -31` the right shift would exceed 31 bits and every output
  rounds to 0 anyway: emit `mult = 0, shift = 0`. Error: at most 2^-32 relative to 2^shift, i.e. ~31 bits of
  precision because `mult >= 2^30` (that is why the runtime uses the *doubling* high multiply).
- **Asymmetric params.** Extend the range to include 0 (zero padding and ReLU outputs must be exact), then
  `scale = (max - min) / 255`, ideal `zp = qmin - min/scale`.
- **Zero-point nudging.** The ideal zp is fractional; round it (and clamp to `[qmin, qmax]`). Now real `0.0`
  quantizes to exactly `zp` and dequantizes to exactly `0.0`; the representable range shifts by less than
  `scale/2`. Without this, zero padding in a conv would inject a constant bias error at every border pixel.
- **Symmetric params.** `scale = absmax / 127`, `zp = 0`. **Per-channel**: one scale per output channel
  (row of `[out_ch][k]`), which matters for depthwise/conv weights whose channel ranges differ by 100x; each
  channel then gets its own `(mult, shift)`.
- **quantize** = `clamp(round(x / scale) + zp)`: clamp in float first so `1e30` cannot overflow the float->int
  conversion (UB), round half away from zero, add zp after rounding (TFLite order - `round` is not
  translation-invariant at ties). **dequantize** = `scale * (q - zp)`.

## Code
```cpp
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <random>
#include <vector>

// ---- Offline: real multiplier -> (Q31 mantissa, power-of-two exponent), TFLite QuantizeMultiplier.
// real ~= mult * 2^(shift - 31), mult in [2^30, 2^31). shift > 0 means left shift (real >= 1).
void quantize_multiplier(double real, int32_t* mult, int* shift) {
    if (real == 0.0) { *mult = 0; *shift = 0; return; }
    const double q = std::frexp(real, shift);             // real = q * 2^shift, q in [0.5, 1)
    int64_t q_fixed = std::llround(q * double(1LL << 31));
    if (q_fixed == (1LL << 31)) { q_fixed /= 2; ++*shift; }  // q rounded up to 1.0: renormalize
    if (*shift < -31) { *shift = 0; q_fixed = 0; }          // too small: result is always 0
    *mult = int32_t(q_fixed);
}

// ---- Runtime requantization (from D02, TFLite reference semantics).
inline int32_t srdhm(int32_t a, int32_t b) {
    if (a == INT32_MIN && b == INT32_MIN) return INT32_MAX;
    int64_t ab = int64_t(a) * b;
    int64_t nudge = ab >= 0 ? (1LL << 30) : (1 - (1LL << 30));
    return int32_t((ab + nudge) / (1LL << 31));
}
inline int32_t rounding_divide_by_pot(int32_t x, int e) {
    const int32_t mask = int32_t((1LL << e) - 1), rem = x & mask;
    const int32_t threshold = (mask >> 1) + (x < 0 ? 1 : 0);
    return (x >> e) + (rem > threshold ? 1 : 0);
}
inline int8_t requantize(int32_t acc, int32_t mult, int shift, int zp) {
    int64_t x = std::clamp<int64_t>(int64_t(acc) * (int64_t(1) << std::max(shift, 0)), INT32_MIN, INT32_MAX);
    int64_t v = rounding_divide_by_pot(srdhm(int32_t(x), mult), std::max(-shift, 0)) + int64_t(zp);
    return int8_t(std::clamp<int64_t>(v, -128, 127));
}

// ---- Affine quantization: real = scale * (q - zero_point).
struct QParams { float scale; int32_t zero_point; };

// Asymmetric (activations): map [rmin, rmax] onto [qmin, qmax]; 0.0 must be exactly representable.
QParams choose_asymmetric(float rmin, float rmax, int qmin = -128, int qmax = 127) {
    rmin = std::min(rmin, 0.0f);                       // range must contain 0 (padding, ReLU zeros)
    rmax = std::max(rmax, 0.0f);
    if (rmin == rmax) return {1.0f, 0};                // all-zero tensor: any scale works
    const double scale = (double(rmax) - rmin) / (qmax - qmin);
    // Nudge: the ideal zero point qmin - rmin/scale is fractional; round it to an integer so that
    // real 0.0 maps to an exact code. The representable range shifts by < scale/2 as a result.
    const double zp = std::round(qmin - rmin / scale);
    return {float(scale), int32_t(std::clamp<double>(zp, qmin, qmax))};
}

// Symmetric (weights): zero_point = 0, range [-127, 127] (-128 unused keeps it symmetric).
QParams choose_symmetric(float absmax) {
    return {absmax > 0 ? absmax / 127.0f : 1.0f, 0};
}

// Per-channel symmetric scales for weights laid out [out_ch][k].
void choose_per_channel(const float* w, int out_ch, int k, float* scales) {
    for (int c = 0; c < out_ch; ++c) {
        float m = 0;
        for (int i = 0; i < k; ++i) m = std::max(m, std::fabs(w[c * k + i]));
        scales[c] = choose_symmetric(m).scale;
    }
}

int8_t quantize(float x, QParams p, int qmin = -128, int qmax = 127) {
    if (std::isnan(x)) return int8_t(p.zero_point);    // policy choice: NaN -> 0.0
    // Clamp before rounding so huge x cannot overflow the float->int conversion (bounds are integers,
    // so clamp-then-round == round-then-clamp). Round half away from zero, then add zp (TFLite order).
    const float v = std::clamp(x / p.scale, float(qmin - p.zero_point), float(qmax - p.zero_point));
    return int8_t(int32_t(std::round(v)) + p.zero_point);
}
float dequantize(int8_t q, QParams p) { return p.scale * float(int32_t(q) - p.zero_point); }

// ---------------------------------------------------------------- tests
int main() {
    int32_t m; int s;
    quantize_multiplier(1.0, &m, &s);  assert(m == (1 << 30) && s == 1);
    quantize_multiplier(0.5, &m, &s);  assert(m == (1 << 30) && s == 0);
    quantize_multiplier(1.0 - 1e-12, &m, &s); assert(m == (1 << 30) && s == 1);   // rounds up to 1.0
    quantize_multiplier(1e-12, &m, &s); assert(m == 0 && s == 0);
    quantize_multiplier(0.0123, &m, &s); assert(m == 1690499128 && s == -6);     // D02's example

    std::mt19937 rng(123);
    std::uniform_real_distribution<double> e(-30, 4);
    for (int i = 0; i < 1'000'000; ++i) {                 // reconstruction error <= 2^-32 * 2^shift
        double real = std::exp2(e(rng));
        quantize_multiplier(real, &m, &s);
        assert(m >= (1 << 30));
        double back = std::ldexp(double(m), s - 31);
        assert(std::fabs(back - real) <= std::ldexp(1.0, s - 32));
    }

    // Zero is exact, round trip within scale/2, saturation, for random asymmetric ranges.
    std::uniform_real_distribution<float> u(-10, 10);
    for (int i = 0; i < 20'000; ++i) {
        float a = u(rng), b = u(rng);
        QParams p = choose_asymmetric(std::min(a, b), std::max(a, b));
        assert(quantize(0.0f, p) == p.zero_point && dequantize(int8_t(p.zero_point), p) == 0.0f);
        float lo = dequantize(-128, p), hi = dequantize(127, p);
        for (int t = 0; t < 20; ++t) {
            float x = lo + (hi - lo) * float(t) / 19.0f;
            assert(std::fabs(dequantize(quantize(x, p), p) - x) <= p.scale * 0.5f * (1 + 1e-5f));
        }
        assert(quantize(1e30f, p) == 127 && quantize(-1e30f, p) == -128);
    }
    assert(quantize(NAN, {0.1f, 5}) == 5);

    // End-to-end fully-connected layer: int8 pipeline vs float math on the same quantized values.
    constexpr int C = 16, K = 64;
    std::vector<float> w(C * K), x(K), bias(C), wscale(C);
    long exact = 0, total = 0;
    for (int trial = 0; trial < 300; ++trial) {
        for (auto& v : w) v = u(rng) * 0.05f;
        for (auto& v : x) v = u(rng) * 0.3f + 1.0f;       // skewed activations: asymmetric params
        for (auto& v : bias) v = u(rng) * 0.1f;
        auto [xmin, xmax] = std::minmax_element(x.begin(), x.end());
        QParams px = choose_asymmetric(*xmin, *xmax);
        QParams po = choose_asymmetric(-2.0f, 3.0f);
        choose_per_channel(w.data(), C, K, wscale.data());
        std::vector<int8_t> qx(K);
        for (int i = 0; i < K; ++i) qx[i] = quantize(x[i], px);
        for (int c = 0; c < C; ++c) {
            QParams pw{wscale[c], 0};
            const double acc_scale = double(px.scale) * pw.scale;
            int32_t acc = int32_t(std::lround(bias[c] / acc_scale));          // int32 bias, zp 0
            for (int i = 0; i < K; ++i)
                acc += (int32_t(qx[i]) - px.zero_point) * quantize(w[c * K + i], pw, -127, 127);
            quantize_multiplier(acc_scale / po.scale, &m, &s);
            int got = requantize(acc, m, s, po.zero_point);
            double ref = std::clamp(std::round(acc * acc_scale / po.scale) + po.zero_point, -128.0, 127.0);
            assert(std::fabs(got - ref) <= 1);
            exact += got == int(ref); ++total;
        }
    }
    assert(exact * 1000 >= total * 995);
    std::printf("ok (fc outputs exact %ld / %ld)\n", exact, total);
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d07.cpp` - prints
`ok (fc outputs exact 4796 / 4800)`. Tests: multiplier edge cases and 10^6 random factors (reconstruction bound);
zero exactness, round-trip error <= scale/2, saturation and NaN for 20k random ranges; and a 16x64 per-channel
fully-connected layer where the integer pipeline (int32 bias, asymmetric input, `quantize_multiplier` +
`requantize`) matches `round(acc * M) + zp` in double within 1 LSB (exact in 99.9%).

## Complexity & bytes moved
All offline or once per tensor: O(elements) scans for min/max. Runtime cost per output channel is two stored
values (`mult`, `shift`: 8 bytes) plus an int32 bias - small next to the `K` int8 weights of that channel.
Quantizing activations to int8 cuts their memory and bandwidth 4x vs fp32.

## Pitfalls
- Forgetting the `2^31` renormalization: `int32_t(2^31)` becomes `INT32_MIN`, a negative multiplier - outputs
  flip sign for factors within ~2^-32 of a power of two (e.g. `1 - 1e-12`, tested above).
- Not including 0 in the range, or not rounding the zero point: 0.0 is not representable; padding is wrong.
- Scale of 0 from an all-zero tensor/channel -> division by zero; pick any positive scale.
- Per-channel shift can be very negative for dead channels; `shift < -31` must be handled (not passed to a
  32-bit shift).
- `int8_t(std::round(x / scale))` without clamping: out-of-range float->int conversion is UB, and wrapping
  `128 -> -128` is a sign flip.
- Using float (not double) to compute `M`: loses bits before you ever encode Q31; compute offline in double.
- Symmetric weights using -128: breaks symmetric-kernel assumptions; TFLite restricts int8 weights to [-127, 127].

## Interview angle / follow-ups
- *Why is `M` usually < 1?* The int32 accumulator has scale `sx * sw`, which is much finer than the output scale;
  `M` in (0, 1) gives a right shift. `M >= 1` happens (e.g. add/concat rescaling) - hence the left-shift branch.
- *Symmetric vs asymmetric activations?* Asymmetric uses all 256 codes for skewed ranges (ReLU outputs are
  all >= 0: half the codes wasted if symmetric); symmetric avoids zp arithmetic entirely. Weights: symmetric.
- *Per-tensor vs per-channel?* Per-channel typically recovers most of the int8 accuracy loss for depthwise
  convs; cost is a per-channel `(mult, shift)` lookup, no inner-loop change.
- *Where does min/max come from?* Calibration (representative dataset, possibly percentile clipping instead of
  raw min/max to ignore outliers) or QAT, where fake-quant nodes learn/track the ranges.
- *Can the runtime avoid `(x - zx)` in the inner loop?* Expand `sum (x - zx) w = sum x w - zx * sum w`; the
  second term is a per-channel constant folded into the bias offline.
