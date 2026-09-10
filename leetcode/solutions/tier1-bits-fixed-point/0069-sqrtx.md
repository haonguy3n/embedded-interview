# 69. Sqrt(x)

**Difficulty:** Easy · **Pattern:** Binary search / integer Newton · **Link:** [LeetCode 69](https://leetcode.com/problems/sqrtx/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a non-negative 32-bit integer, return the integer part of its square root (round down), without library
sqrt or exponent operators. Example: `8` -> `2` (the real root is 2.828...).

## Key insight
- `f(m) = m*m <= x` is monotone in `m`, so binary search for the last `m` where it holds. Write the test as
  `m <= x / m` so it never overflows.
- Integer Newton `r <- (r + x/r) / 2` started **above** the root decreases monotonically; stop at the first
  step that does not decrease - that value is exactly `floor(sqrt(x))`. Quadratic convergence: a handful of steps.
- Digit-by-digit gives one result bit per step with only shifts and subtracts (no divider needed).

## Solution (C++, LeetCode signature)
```cpp
#include <bit>
#include <cassert>
#include <climits>
#include <cstdint>
#include <cstdio>
#include <random>

class Solution {
public:
    int mySqrt(int x) {  // floor(sqrt(x)), x >= 0
        if (x < 2) return x;
        int lo = 1, hi = x / 2;  // sqrt(x) <= x/2 for x >= 4; x in {2,3} gives hi = 1 = answer
        while (lo < hi) {        // invariant: lo*lo <= x, answer in [lo, hi]
            const int mid = lo + (hi - lo + 1) / 2;  // upper mid, so lo = mid always makes progress
            if (mid <= x / mid) lo = mid;            // same as mid*mid <= x, but cannot overflow
            else hi = mid - 1;
        }
        return lo;
    }
};
```

## Embedded variant
Pick the algorithm by what the core has: divider -> Newton; no divider (M0) -> digit-by-digit. Both are
exercised below, plus the integer L2 norm that motivates them.

```cpp
// (a) Integer Newton: r <- (r + x/r) / 2. Seeded from above (2^ceil(bits/2) >= sqrt(x)), the iterate
//     decreases monotonically and the first non-decrease is exactly floor(sqrt(x)). ~3-6 iterations,
//     but each needs a divide - great with a hardware divider, poor on Cortex-M0.
constexpr uint32_t isqrt_newton(uint32_t x) {
    if (x < 2) return x;
    uint32_t r = 1u << ((std::bit_width(x) + 1) / 2);  // r <= 2^16, x / r < 2^16: sum fits easily
    while (true) {
        const uint32_t y = (r + x / r) >> 1;
        if (y >= r) return r;
        r = y;
    }
}

// (b) Digit-by-digit (restoring) square root: one result bit per iteration, only add/sub/shift.
//     16 iterations worst case, constant-ish time, no divide, no multiply - the M0-friendly choice.
constexpr uint32_t isqrt_bitwise(uint32_t x) {
    uint32_t res = 0, bit = 1u << 30;  // highest power of 4 representable
    while (bit > x) bit >>= 2;
    while (bit != 0) {
        if (x >= res + bit) {
            x -= res + bit;
            res = (res >> 1) + bit;
        } else {
            res >>= 1;
        }
        bit >>= 2;
    }
    return res;
}

// L2 norm of an int8 vector (e.g. for a per-channel quantization scale or RMS-norm) in integer only.
uint32_t l2_norm_i8(const int8_t* v, uint32_t n) {  // n <= 2^32 / 16384 = 262144 keeps sum in uint32
    uint32_t ss = 0;
    for (uint32_t i = 0; i < n; ++i) ss += static_cast<uint32_t>(v[i] * v[i]);  // int32 product <= 16384
    return isqrt_bitwise(ss);
}

static_assert(isqrt_newton(UINT32_MAX) == 65535 && isqrt_bitwise(UINT32_MAX) == 65535);
```

## Complexity
- Binary search: ~31 iterations, each with a divide (or use a 64-bit multiply instead of the divide).
- Newton: 3-6 iterations from the bit-width seed (the seed is within 2x of the root), each one divide.
- Digit-by-digit: at most 16 iterations of add/compare/shift - branchy but divide-free and predictable timing.
- All O(1) space.

## Pitfalls
- `mid * mid` overflows `int` for mid > 46340 - that is the classic bug. Use `mid <= x / mid` or 64-bit.
- Lower mid (`lo + (hi-lo)/2`) with `lo = mid` loops forever when `hi = lo + 1`; use upper mid.
- Newton seeded **below** the root oscillates / stops early; the monotone-descent proof needs a seed >= sqrt(x).
  Seeding with `x` itself works but costs ~16 extra iterations for large x.
- Newton with `r = 0` divides by zero - special-case `x < 2`.
- Sum of squares of int8 overflows int16 immediately and uint32 after 262144 elements of -128; size accumulators
  from worst-case bounds, not typical data.

## Interview angle (senior)
- **Why it matters:** integer-only inference needs sqrt for norms: RMSNorm/LayerNorm (I-BERT style integer
  Newton), L2-normalizing embeddings, and computing per-channel symmetric quantization scales
  (`scale = max|w| / 127`, or `k * std`, where std needs a sqrt).
- **"Actually you need 1/sqrt, not sqrt."** Normalization wants `rsqrt`. Use Newton on `y <- y (3 - x y^2) / 2`
  (divide-free!) in fixed point, seeded from a small LUT indexed by the top bits of `x` after CLZ normalization.
- **"Need more fractional precision?"** `sqrt(x * 2^(2f)) = sqrt(x) * 2^f`: pre-shift by an even amount to get f
  fractional bits of the root - same algorithm, wider integer (uint64 for Q16 results of 32-bit inputs).
- **"Which one would you ship?"** Measure: on M4 with `UDIV` (2-12 cycles) Newton wins; on M0 digit-by-digit wins
  and has near-constant timing; with an FPU, `vsqrt.f32` (~14 cycles) beats both.

## Quick test
```cpp
static bool is_floor_sqrt(uint64_t x, uint64_t r) { return r * r <= x && (r + 1) * (r + 1) > x; }

int main() {
    Solution s;
    assert(s.mySqrt(0) == 0 && s.mySqrt(1) == 1 && s.mySqrt(2) == 1 && s.mySqrt(3) == 1);
    assert(s.mySqrt(4) == 2 && s.mySqrt(8) == 2 && s.mySqrt(9) == 3);
    assert(s.mySqrt(INT_MAX) == 46340);          // 46340^2 = 2147395600, 46341^2 overflows int
    assert(s.mySqrt(2147395600) == 46340);
    assert(s.mySqrt(2147395599) == 46339);

    for (uint32_t x = 0; x < 200000; ++x) {      // exhaustive small range
        assert(is_floor_sqrt(x, isqrt_newton(x)));
        assert(is_floor_sqrt(x, isqrt_bitwise(x)));
        assert(static_cast<uint32_t>(s.mySqrt(static_cast<int>(x))) == isqrt_bitwise(x));
    }
    for (uint32_t k = 1; k <= 65535; ++k) {      // perfect squares and their neighbours
        const uint32_t sq = k * k;
        for (uint32_t x : {sq - 1, sq, sq + 1}) {
            assert(is_floor_sqrt(x, isqrt_newton(x)) && is_floor_sqrt(x, isqrt_bitwise(x)));
            if (x <= INT_MAX) assert(static_cast<uint32_t>(s.mySqrt(static_cast<int>(x))) == isqrt_newton(x));
        }
    }
    std::mt19937 rng(3);
    for (int i = 0; i < 200000; ++i) {
        const uint32_t x = rng();
        assert(is_floor_sqrt(x, isqrt_newton(x)) && is_floor_sqrt(x, isqrt_bitwise(x)));
    }
    const int8_t v[] = {3, -4, 0, 12};           // sqrt(9 + 16 + 144) = 13
    assert(l2_norm_i8(v, 4) == 13);
    const int8_t w[] = {-128, -128, -128, -128};  // sqrt(4 * 16384) = 256
    assert(l2_norm_i8(w, 4) == 256);
    puts("ok");
}
```
