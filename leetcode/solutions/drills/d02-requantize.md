# D02. Requantize int32 accumulator to int8 (TFLite / gemmlowp semantics)

**Type:** Custom drill (no LeetCode equivalent) · **Pattern:** Fixed-point scaling / bit-exact rounding

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Implement `int8_t requantize(int32_t acc, int32_t mult, int shift, int zero_point);` - the last step of every
int8 conv / fully-connected kernel. The real rescale factor `M = in_scale * w_scale / out_scale` has been encoded
offline as `M ~= mult * 2^(shift - 31)` (see [D07](./d07-quantize-multiplier.md)). Compute
`clamp(round(acc * M) + zero_point, -128, 127)` using only integer ops, **bit-exact with TFLite's reference kernels**.
Example: `acc = 1000`, `M = 0.0123` (`mult = 1690499128, shift = -6`), `zp = -5` -> `12.3 -> 12 -> 7`.

## Constraints / assumptions
- `mult` is a Q31 fraction, normally in `[2^30, 2^31)` (i.e. `[0.5, 1)`) after normalization.
- `shift` follows TFLite's `MultiplyByQuantizedMultiplier` convention: `shift > 0` = left shift (M >= 1),
  `shift <= 0` = right shift by `-shift` (M < 1, the common case). Right shift must be in `[0, 31]`.
- 64-bit intermediate allowed inside SQRDMULH (it is one instruction on the target); no floats at run time.
- Two roundings (multiply, then shift) are part of the spec - a single-rounding "better" version is *not*
  bit-exact with the reference and will fail golden tests.

## Approach
Three helpers, exactly as in gemmlowp `fixedpoint.h`:
1. **`SaturatingRoundingDoublingHighMul(a, b)`** = ARM `SQRDMULH`: the high 32 bits of `2*a*b`, rounded, i.e.
   `round(a * b / 2^31)`. Treats `b` as a Q31 fraction. The nudge is `+2^30` for non-negative products and
   `1 - 2^30` for negative ones, followed by **truncating** division: net effect is round-half-up (ties toward
   +inf), exactly matching the instruction. The one overflow is `INT32_MIN * INT32_MIN` (= +1.0), saturated to
   `INT32_MAX`.
2. **`RoundingDivideByPOT(x, e)`**: `x / 2^e` rounded half **away from zero**. `x >> e` is floor; compare the
   shifted-out bits (`x & mask`) to half (`mask >> 1`), with threshold +1 for negatives so ties go down (away).
3. **`MultiplyByQuantizedMultiplier`**: split `shift` into a left part (applied to `x` before the multiply, to keep
   precision) and a right part (applied after, with rounding). I saturate the left shift; TFLite writes
   `x * (1 << left_shift)` and relies on the converter never producing an overflowing case.
Then add `zero_point` (in 64-bit, since the scaled value can be near `INT32_MAX`) and clamp to `[-128, 127]`.
Fused ReLU / ReLU6 is just a tighter clamp: `[max(-128, zp), min(127, zp + q(6.0))]`.

## Code
```cpp
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <limits>
#include <random>

// SQRDMULH: high 32 bits of 2*a*b, rounded to nearest (ties toward +inf), saturated.
// Result = round(a * b / 2^31). Treats b as a Q31 fraction in [-1, 1).
inline int32_t saturating_rounding_doubling_high_mul(int32_t a, int32_t b) {
    if (a == INT32_MIN && b == INT32_MIN) return INT32_MAX;   // (-1)*(-1) = +1 not representable
    int64_t ab = int64_t(a) * int64_t(b);                      // |ab| <= 2^62, no overflow
    int64_t nudge = ab >= 0 ? (1LL << 30) : (1 - (1LL << 30));
    // Division truncates toward zero; with the asymmetric nudge the net effect is round-half-up,
    // bit-exact with ARM SQRDMULH and equal to (ab + 2^30) >> 31. Swapping only the division for
    // >> 31 while keeping this nudge is wrong: off by one for almost every negative product.
    return int32_t((ab + nudge) / (1LL << 31));
}

// x / 2^exponent, rounded to nearest, ties away from zero. exponent in [0, 31].
inline int32_t rounding_divide_by_pot(int32_t x, int exponent) {
    assert(exponent >= 0 && exponent <= 31);
    const int32_t mask = int32_t((1LL << exponent) - 1);
    const int32_t remainder = x & mask;                        // low bits that get shifted out
    const int32_t threshold = (mask >> 1) + (x < 0 ? 1 : 0);   // half, +1 for negatives (away from 0)
    return (x >> exponent) + (remainder > threshold ? 1 : 0);  // floor, then bump up if past half
}

// x << s with saturation (TFLite does a plain x * (1 << s) and assumes no overflow).
inline int32_t saturating_left_shift(int32_t x, int s) {
    int64_t v = int64_t(x) * (int64_t(1) << s);                // s <= 31 -> |v| < 2^62
    return int32_t(std::clamp<int64_t>(v, INT32_MIN, INT32_MAX));
}

// TFLite MultiplyByQuantizedMultiplier: x * (mult / 2^31) * 2^shift.
// shift > 0 = left shift (real multiplier >= 1), shift <= 0 = right shift (real multiplier < 1).
inline int32_t multiply_by_quantized_multiplier(int32_t x, int32_t mult, int shift) {
    const int left = shift > 0 ? shift : 0;
    const int right = shift > 0 ? 0 : -shift;
    return rounding_divide_by_pot(
        saturating_rounding_doubling_high_mul(saturating_left_shift(x, left), mult), right);
}

// int32 accumulator -> int8 output: scale, add output zero point, clamp.
inline int8_t requantize(int32_t acc, int32_t mult, int shift, int zero_point) {
    int32_t v = multiply_by_quantized_multiplier(acc, mult, shift);
    int64_t w = int64_t(v) + zero_point;                       // v can be near INT32_MAX
    return int8_t(std::clamp<int64_t>(w, -128, 127));
}

// ---------------------------------------------------------------- tests
// Independent reference of the exact integer semantics (two roundings), no shared code.
static int32_t ref_int_semantics(int32_t acc, int32_t mult, int shift) {
    int left = std::max(shift, 0), right = std::max(-shift, 0);
    int64_t x = std::clamp<int64_t>(int64_t(acc) << left, INT32_MIN, INT32_MAX);
    int64_t hi = (x == INT32_MIN && mult == INT32_MIN)
                     ? INT32_MAX
                     : (2 * x * mult + (1LL << 31)) >> 32;          // floor(2ab/2^32 + 1/2)
    return int32_t(std::round(double(hi) / std::ldexp(1.0, right)));  // exact in double; ties away
}
// Real-number reference: round once, in double.
static int ref_double(int32_t acc, int32_t mult, int shift, int zp) {
    double r = std::round(double(acc) * std::ldexp(double(mult), shift - 31)) + zp;
    return int(std::clamp(r, -128.0, 127.0));
}

int main() {
    using L = std::numeric_limits<int32_t>;
    // SQRDMULH edge cases.
    assert(saturating_rounding_doubling_high_mul(L::min(), L::min()) == L::max());
    assert(saturating_rounding_doubling_high_mul(L::min(), L::max()) == -L::max());
    assert(saturating_rounding_doubling_high_mul(1 << 30, 1 << 30) == 1 << 29);   // 0.5*0.5
    assert(saturating_rounding_doubling_high_mul(1, 1 << 30) == 1);    // +0.5 -> 1
    assert(saturating_rounding_doubling_high_mul(-1, 1 << 30) == 0);   // -0.5 -> 0  (half up)
    assert(saturating_rounding_doubling_high_mul(-3, 1 << 30) == -1);  // -1.5 -> -1 (half up)
    // RoundingDivideByPOT: ties away from zero.
    assert(rounding_divide_by_pot(5, 1) == 3 && rounding_divide_by_pot(-5, 1) == -3);
    assert(rounding_divide_by_pot(3, 1) == 2 && rounding_divide_by_pot(-3, 1) == -2);
    assert(rounding_divide_by_pot(-4, 3) == -1 && rounding_divide_by_pot(-3, 3) == 0);
    assert(rounding_divide_by_pot(L::min(), 31) == -1 && rounding_divide_by_pot(L::max(), 31) == 1);
    assert(rounding_divide_by_pot(7, 0) == 7);
    // End-to-end hand case: acc=1000, real scale 0.0123 -> 12.3 -> 12, +zp -5 -> 7.
    // 0.0123 = 0.7872 * 2^-6 -> mult = round(0.7872 * 2^31) = 1690499128, shift = -6.
    assert(requantize(1000, 1690499128, -6, -5) == 7);
    assert(requantize(L::max(), 1 << 30, 4, 0) == 127 && requantize(L::min(), 1 << 30, 4, 0) == -128);

    std::mt19937_64 rng(42);
    std::uniform_int_distribution<int32_t> any32(L::min(), L::max());
    std::uniform_int_distribution<int32_t> acc_small(-(1 << 20), 1 << 20);    // realistic accumulators
    std::uniform_int_distribution<int32_t> m_norm(1 << 30, L::max());       // normalized multiplier
    std::uniform_int_distribution<int> sh(-31, 8), zpd(-128, 127);
    const int32_t special[] = {L::min(), L::min() + 1, -(1 << 30), -2, -1, 0, 1, 2, 1 << 30, L::max()};

    long exact = 0, off_by_one = 0;
    for (int i = 0; i < 3'000'000; ++i) {
        int32_t acc = (i & 1) ? acc_small(rng) : any32(rng);
        int32_t mult = (i % 7 == 0) ? any32(rng) : m_norm(rng);
        if (i % 97 == 0) acc = special[i % 10];
        if (i % 89 == 0) mult = special[(i / 89) % 10];
        int shift = sh(rng), zp = zpd(rng);
        // 1) bit-exact vs independent integer reference (unclamped 32-bit value)
        assert(multiply_by_quantized_multiplier(acc, mult, shift) == ref_int_semantics(acc, mult, shift));
        // 2) within 1 of the real-number answer (two roundings -> at most 1 off, and only near ties).
        // If the left shift saturates, the int8 clamp still hides it provided |mult| >= 2^30.
        int64_t shifted = int64_t(acc) * (int64_t(1) << std::max(shift, 0));
        bool sat = shifted != int32_t(shifted);
        bool normalized = mult >= (1 << 30) || mult <= -(1 << 30);
        if ((acc != L::min() || mult != L::min()) && (!sat || normalized)) {
            int d = requantize(acc, mult, shift, zp) - ref_double(acc, mult, shift, zp);
            assert(d >= -1 && d <= 1);
            (d == 0 ? exact : off_by_one)++;
        }
    }
    // RoundingDivideByPOT vs std::round for every x in a window and every exponent (all tie patterns).
    for (int32_t x = -70000; x <= 70000; ++x)
        for (int s = 0; s <= 31; ++s)
            assert(rounding_divide_by_pot(x, s) == int32_t(std::round(x / std::ldexp(1.0, s))));
    std::printf("ok (exact %ld, off-by-one %ld)\n", exact, off_by_one);
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d02.cpp` - prints
`ok (exact 2979882, off-by-one 361)`. Check 1 is bit-exact against an independently written integer model
(floor-based SQRDMULH + `std::round` shift). Check 2 compares with single-rounded double math: always within 1,
and off by one only near ties (double rounding), about 1 in 10,000 random cases.

## Complexity & bytes moved
O(1) per output: one 32x32->64 multiply, a handful of ALU ops. Per output channel the kernel reads `mult`,
`shift` (per-channel quantization: 8 bytes/channel, hoisted out of the inner loop) and writes 1 byte. On NEON:
`vqrdmulhq_s32` + `vrshlq_s32` + `vqmovn` handle 4 lanes; on Cortex-M with DSP ext, `SMMULR` gives the rounding
high multiply (without the doubling; adjust the shift by one).

## Pitfalls
- Replacing `/ (1LL << 31)` with `>> 31` in SQRDMULH but keeping the asymmetric nudge is off by one for almost
  every negative product (floor vs truncation). The consistent shift form is `(ab + (1LL << 30)) >> 31`
  (verified equal on 10^8 random pairs) - pick one form, do not mix them.
- NEON `vrshl` (rounding shift right) rounds half **up**, not away from zero; TFLite's optimized kernels add a
  fixup that subtracts 1 from negative `x` first (`vqaddq(x, vshrq_n(vandq(x, shift_vec), 31))`, where the
  negative `shift_vec` supplies the sign bit) to stay bit-exact with the reference. Know this if you port kernels.
- `mask = (1 << 31) - 1` in 32-bit int is UB (signed overflow) - compute in 64-bit or unsigned.
- Forgetting the `INT32_MIN * INT32_MIN` case: `2^62 * 2 / 2^32 = 2^31` wraps to `INT32_MIN`, a sign flip.
- Left shift overflow for `M > 1` with big accumulators: saturate, or keep accumulators bounded.
- Adding `zero_point` in int32 before clamping can overflow when the scaled value is near `INT32_MAX`.
- Output zero point is added **after** scaling; input/weight zero points are handled in the accumulator
  (`sum (x - zx)(w - zw)`, usually expanded and precomputed as a per-channel bias term).

## Interview angle / follow-ups
- *Why not just use float for the rescale?* Many MCUs/NPUs have no FPU or a slow one; more importantly the
  integer pipeline is **bit-exact** across CPU/DSP/NPU, which is how you validate an accelerator against the TFLite
  reference with `memcmp` rather than tolerances.
- *Why the "doubling" high multiply?* It makes `b` a Q31 fraction so `mult` uses all 31 bits of precision; the
  normalization `mult >= 2^30` guarantees at least 30 significant bits.
- *Why two roundings?* History (gemmlowp mapped them to two NEON ops). Newer TFLite has `TFLITE_SINGLE_ROUNDING`
  (one 64-bit multiply + one rounding shift) - better accuracy, different bits. Which one your golden data used
  matters more than which is "right".
- *Where does the error budget go?* Rounding here is <= 1 LSB of int8 output; far smaller than the weight
  quantization error, so it rarely moves accuracy, but it moves bit-exactness.
- *Per-channel?* Same function, `mult/shift` indexed by output channel; weights symmetric (zp = 0) so no
  cross-term per channel.
