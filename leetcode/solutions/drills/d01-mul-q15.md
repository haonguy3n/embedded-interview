# D01. Q15 fixed-point multiply with rounding

**Type:** Custom drill (no LeetCode equivalent) · **Pattern:** Fixed-point arithmetic / rounding / saturation

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Implement `int16_t mul_q15(int16_t a, int16_t b);` for Q15 operands (value = `x / 2^15`, range `[-1, 1 - 2^-15]`).
Return `a*b` in Q15, i.e. `(a*b) >> 15` **with rounding** to nearest, saturating the single overflow case.
Example: `mul_q15(16384, 16384)` is `0.5 * 0.5 = 0.25` -> `8192`.

## Constraints / assumptions
- No 64-bit arithmetic needed: `|a*b| <= 2^30`, so the Q30 product fits comfortably in `int32_t`
  (and `p + 0x4000` still fits: max is `2^30 + 2^14`).
- Must be exact for all 2^32 input pairs; the only overflow is `-32768 * -32768 = +1.0`, which saturates to `32767`.
- Two rounding modes are common; know both and say which one your target hardware implements.

## Approach
1. Widen both operands to `int32_t` **before** multiplying (int16 promotes to int anyway, but be explicit - on a
   16-bit-int DSP it would overflow).
2. Q15 x Q15 = Q30. To return to Q15, divide by 2^15. An arithmetic right shift is `floor`, so add half an output
   ulp (`1 << 14`) first:
   - **Round half up** (`+0x4000` then `>> 15`): ties go toward +inf. Cheapest, and bit-identical to ARM `SQRDMULH`
     / `VQRDMULH.S16` (`(2ab + 2^15) >> 16` is the same number). Slight positive bias on ties.
   - **Round half away from zero**: for negative `p` use bias `0x3FFF` instead, done branch-free with `+ (p >> 31)`.
     Symmetric (`f(-a,b) == -f(a,b)`), matches `std::round`.
3. Saturate: after rounding only `r == 32768` is out of range (from `-1 * -1`), clamp to `INT16_MAX`.
   Plain truncation `(a*b) >> 15` (CMSIS-DSP `arm_mult_q15` style) floors, adding a -0.5 ulp average bias.

## Code
```cpp
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>

// Q15: int16 x represents x / 2^15, range [-1, 1 - 2^-15].
// Product of two Q15 values is Q30 in an int32 (|a*b| <= 2^30, so no 64-bit needed);
// shift right by 15 to get back to Q15.

// Round half up (toward +inf): add 0.5 ulp = 0x4000, then arithmetic shift (floor).
// Bit-identical to ARM SQRDMULH on 16-bit lanes: (2ab + 2^15) >> 16 == (ab + 2^14) >> 15.
constexpr int16_t mul_q15_half_up(int16_t a, int16_t b) {
    int32_t p = int32_t(a) * int32_t(b);   // Q30, in [-2^30 + 2^15, 2^30]
    int32_t r = (p + (1 << 14)) >> 15;     // >> on negative is arithmetic (defined since C++20)
    if (r > INT16_MAX) r = INT16_MAX;      // only (-1) * (-1) = +1.0 overflows
    return int16_t(r);
}

// Round half away from zero (symmetric, matches std::round on the exact product).
// For p < 0 subtract 1 from the bias so exact ties go down (away from zero); branch-free
// because (p >> 31) is 0 or -1.
constexpr int16_t mul_q15_away(int16_t a, int16_t b) {
    int32_t p = int32_t(a) * int32_t(b);
    int32_t r = (p + (1 << 14) + (p >> 31)) >> 15;
    if (r > INT16_MAX) r = INT16_MAX;
    return int16_t(r);
}

// The default the drill asks for.
constexpr int16_t mul_q15(int16_t a, int16_t b) { return mul_q15_away(a, b); }

// ---------------------------------------------------------------- tests
static int16_t ref_sat(double r) { return int16_t(r > 32767.0 ? 32767.0 : r); }
static int16_t ref_half_up(int a, int b) { return ref_sat(std::floor(a * double(b) / 32768.0 + 0.5)); }
static int16_t ref_away(int a, int b)    { return ref_sat(std::round(a * double(b) / 32768.0)); }

static void check(int a, int b) {
    assert(mul_q15_half_up(int16_t(a), int16_t(b)) == ref_half_up(a, b));
    assert(mul_q15_away(int16_t(a), int16_t(b)) == ref_away(a, b));
}

int main() {
    // Hand-picked cases.
    static_assert(mul_q15(-32768, -32768) == 32767);      // +1.0 saturates
    static_assert(mul_q15(-32768, 32767) == -32767);      // exact
    static_assert(mul_q15(16384, 16384) == 8192);         // 0.5 * 0.5 = 0.25
    static_assert(mul_q15(1, 16384) == 1);                // 0.5 ulp -> 1 (both modes)
    static_assert(mul_q15_away(-1, 16384) == -1);         // -0.5 ulp -> -1 (away)
    static_assert(mul_q15_half_up(-1, 16384) == 0);       // -0.5 ulp -> 0 (up)
    static_assert(mul_q15_half_up(-3, 16384) == -1);      // -1.5 -> -1
    static_assert(mul_q15_away(-3, 16384) == -2);         // -1.5 -> -2

    // Edge values against each other (all pairs).
    const int edges[] = {-32768, -32767, -32766, -16385, -16384, -16383, -2, -1, 0,
                         1, 2, 16383, 16384, 16385, 32766, 32767};
    for (int a : edges) for (int b : edges) check(a, b);

    // Strided grid over the full 2^32 space (strides coprime-ish so we hit odd/even mixes).
    long n = 0;
    for (int a = -32768; a <= 32767; a += 61)
        for (int b = -32768; b <= 32767; b += 7) { check(a, b); ++n; }
    // Every a against every edge value; b = +-16384 with odd a hits exact ties (p = odd * 2^14).
    for (int a = -32768; a <= 32767; ++a)
        for (int b : edges) { check(a, b); check(b, a); n += 2; }

#ifdef EXHAUSTIVE   // g++ -O2 -DEXHAUSTIVE: all 2^32 pairs, ~25 s
    for (int a = -32768; a <= 32767; ++a)
        for (int b = -32768; b <= 32767; ++b) check(a, b);
    n += 1L << 32;
#endif
    std::printf("ok (%ld pairs)\n", n);
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d01.cpp` (12M pairs incl. every edge row).
Exhaustive: `g++ -std=c++20 -O2 -DEXHAUSTIVE d01.cpp` checks all 4,294,967,296 pairs against the double reference
(verified: passes, ~25 s). The double reference is exact because `a*b` (< 2^31) and division by 2^15 are exact in a
53-bit mantissa.

## Complexity & bytes moved
O(1): one 16x16->32 multiply, one add, one shift, one compare. On Cortex-M4/M7 `SMULBB` + add + `SSAT`
(or `QADD`); on NEON `vqrdmulhq_s16` does 8 lanes of the half-up variant in one instruction. 4 bytes in, 2 out.

## Pitfalls
- `a * b` with both `int16_t` is computed in `int` - fine on 32-bit targets, overflow on 16-bit-int DSPs. Cast.
- Right shift of negative values was implementation-defined before C++20 (arithmetic everywhere in practice);
  C++20 defines it as arithmetic (floor). Division `/ 32768` would round toward zero instead - different result.
- Forgetting the saturation: `-32768 * -32768` gives `32768`, which wraps to `-32768` in int16 - a sign flip,
  the worst possible error in a filter or activation.
- Rounding-mode mismatch between your C reference and the NPU/DSP gives off-by-one diffs on ties; bit-exact
  golden tests will flag it. Decide the mode first.
- Compound ops: rounding each multiply in a MAC chain accumulates error; keep products in Q30/int32 (or int64
  for long sums) and round once at the end.

## Interview angle / follow-ups
- *Why fixed point at all?* MCUs without FPU, deterministic bit-exact results across platforms, and 2x SIMD
  density vs fp32 (16-bit lanes). int8 inference is the same idea with per-tensor scales.
- *Round half up vs away from zero?* Half up is one add (and what SQRDMULH does); away-from-zero is unbiased for
  symmetric data and matches `round()`. gemmlowp uses half-up in the multiply and away-from-zero in the shift -
  see [D02](./d02-requantize.md).
- *Why only one saturation case?* Q15 range is asymmetric: -1 is representable, +1 is not; `(-1)^2` is the only
  product >= 1.
- *Q31 version?* Needs a 64-bit product (or `SMMULR` / `SQRDMULH.S32`); same bias trick with `1 << 30`, and
  `INT32_MIN * INT32_MIN` is again the only overflow.
- *How do you test it?* Exhaustively - 2^32 pairs is ~25 s on a laptop, so there is no excuse for sampling.
