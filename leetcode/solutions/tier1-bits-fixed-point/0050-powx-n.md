# 50. Pow(x, n)

**Difficulty:** Medium · **Pattern:** Binary exponentiation · **Link:** [LeetCode 50](https://leetcode.com/problems/powx-n/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Compute `x` raised to an integer power `n` (which may be negative) for a double `x`, without calling `pow`.
Example: `x = 2.0, n = -2` -> `0.25`.

## Key insight
- Write `n` in binary: `x^13 = x^8 * x^4 * x^1`. Repeatedly square `x` and multiply it into the result when the
  current exponent bit is 1: O(log n) multiplies instead of O(n).
- Negative exponent: invert `x` once, use `|n|`. Compute `|n|` in **unsigned** so `n = INT_MIN` works.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <climits>
#include <cmath>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    double myPow(double x, int n) {
        // -n overflows for n == INT_MIN; take the magnitude in unsigned arithmetic instead.
        uint32_t e = n < 0 ? 0u - static_cast<uint32_t>(n) : static_cast<uint32_t>(n);
        if (n < 0) x = 1.0 / x;
        double result = 1.0;
        while (e != 0) {  // square-and-multiply: one squaring per exponent bit
            if (e & 1u) result *= x;
            e >>= 1;
            if (e != 0) x *= x;  // skip the last, unused squaring (avoids a spurious overflow to inf)
        }
        return result;
    }
};
```

## Embedded variant
Same algorithm on a core without an FPU. The interesting parts are the widening multiply, rounding, and saturation.

```cpp
// No FPU: Q16.16 unsigned fixed point, e.g. a decay factor alpha^n for an EMA / leaky integrator,
// or a learning-rate schedule. Each product is widened to 64 bits, rounded, and saturated.
constexpr uint32_t kQ16One = 1u << 16;

constexpr uint32_t q16_mul_sat(uint32_t a, uint32_t b) {
    const uint64_t p = (static_cast<uint64_t>(a) * b + (1u << 15)) >> 16;  // round half up
    return p > UINT32_MAX ? UINT32_MAX : static_cast<uint32_t>(p);
}

constexpr uint32_t q16_pow(uint32_t x, uint32_t n) {
    uint32_t r = kQ16One;
    while (n != 0) {
        if (n & 1u) r = q16_mul_sat(r, x);
        n >>= 1;
        if (n != 0) x = q16_mul_sat(x, x);
    }
    return r;
}

static_assert(q16_pow(kQ16One / 2, 3) == kQ16One / 8);              // 0.5^3 = 0.125 (exact)
static_assert(q16_pow(3 * kQ16One / 2, 2) == 9 * kQ16One / 4);      // 1.5^2 = 2.25
static_assert(q16_pow(1000 * kQ16One, 3) == UINT32_MAX);            // saturates instead of wrapping
```

## Complexity
- O(log |n|) multiplies (at most 32 squarings + 32 products for a 32-bit exponent), O(1) space.
- Fixed-point variant: each step is one 32x32->64 multiply (`UMULL`, single-cycle on Cortex-M4) plus add and shift.

## Pitfalls
- `n = INT_MIN`: `-n` is signed overflow (UB). Widen or use unsigned magnitude.
- Inverting first (`(1/x)^|n|`) vs last (`1/(x^|n|)`): inverting last overflows to inf when the true answer is a tiny
  subnormal (`2^-1074`); inverting first amplifies the rounding error of `1/x` by `|n|`. Know the trade-off.
- `x = 0` with `n < 0` gives `inf` (division by zero in IEEE, not UB for doubles) - decide the policy.
- Accuracy: squaring doubles the relative error already present, so the worst-case bound is still ~|n| * eps -
  about the same as the naive loop. Binary exponentiation buys speed, not accuracy; libm `pow` goes through
  `exp(n * log x)` with extra internal precision to stay within ~1 ulp.
- Fixed point: without saturation an overflowing product silently wraps to a small number - the worst possible
  failure mode for a control loop or an activation.

## Interview angle (senior)
- **Why it matters:** square-and-multiply is the template for any associative "power": matrix powers (linear
  recurrences, state-space models), modular exponentiation (crypto/secure boot), and repeated application of a
  fixed-point decay.
- **"How big is the fixed-point error?"** Not just O(log n) LSB: an error in `x^(2^k)` is amplified by every later
  squaring. For 0.99^n the Quick test sees up to ~11 LSB (relative ~4e-4). Fixes: more fractional bits for the
  intermediate (Q0.32 / 64-bit), or precompute a table of `alpha^(2^k)` in high precision offline.
- **"Which gets rounding error: Q16.16 or float?"** Q16.16 has constant *absolute* error (2^-17 per multiply),
  float has constant *relative* error. For `alpha^n` with `alpha < 1` the value shrinks, so Q16.16 loses relative
  precision fast - use a Q0.32 or Q1.31 format for values in [0, 1), or keep the result in float if an FPU exists.
- **"Compute exp(x) on an MCU?"** Range-reduce `x = k*ln2 + r`, polynomial or LUT for `e^r`, then scale by `2^k`
  (a shift or exponent add). Softmax in int8 kernels (CMSIS-NN) uses exactly this kind of fixed-point exp.
- **"Is the last squaring really a problem?"** Yes for fixed point/integers: an unused `x*x` can overflow (UB for
  signed ints) even though the result fits. Skipping it costs one branch.

## Quick test
```cpp
static bool close(double a, double b) { return std::fabs(a - b) <= 1e-9 * std::fmax(1.0, std::fabs(b)); }

int main() {
    Solution s;
    assert(close(s.myPow(2.0, 10), 1024.0));
    assert(close(s.myPow(2.1, 3), 9.261));
    assert(close(s.myPow(2.0, -2), 0.25));
    assert(s.myPow(5.0, 0) == 1.0);
    assert(s.myPow(0.0, 7) == 0.0);
    assert(s.myPow(1.0, INT_MIN) == 1.0);
    assert(s.myPow(-1.0, INT_MIN) == 1.0);   // even exponent
    assert(s.myPow(-1.0, INT_MAX) == -1.0);  // odd exponent
    assert(s.myPow(2.0, INT_MIN) == 0.0);    // underflows to 0, no crash
    assert(close(s.myPow(1.0000001, 1 << 20), std::pow(1.0000001, 1 << 20)));
    for (int n = -30; n <= 30; ++n) assert(close(s.myPow(-1.7, n), std::pow(-1.7, n)));

    // Fixed point vs float reference: 0.99^n. Rounding error made in early squarings is amplified by the
    // later ones (x^(2^k) carries ~2^k times the relative error of x); observed max here is ~11 LSB.
    const uint32_t alpha = 64881;  // round(0.99 * 65536)
    for (uint32_t n = 0; n <= 1000; ++n) {
        const double ref = std::pow(alpha / 65536.0, n) * 65536.0;
        assert(std::fabs(q16_pow(alpha, n) - ref) <= 16.0);
    }
    puts("ok");
}
```
