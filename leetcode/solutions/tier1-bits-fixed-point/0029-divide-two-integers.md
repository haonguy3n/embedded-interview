# 29. Divide Two Integers

**Difficulty:** Medium · **Pattern:** Shift-subtract long division · **Link:** [LeetCode 29](https://leetcode.com/problems/divide-two-integers/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Compute the integer quotient of two 32-bit signed integers, rounded toward zero, without using multiplication,
division or modulo. If the true quotient does not fit in a signed 32-bit int, return `INT_MAX`.
Example: `divide(7, -3)` -> `-2`.

## Key insight
- It is binary long division: bring down one dividend bit at a time into a running remainder; if the remainder
  is at least the divisor, subtract and set that quotient bit. 32 fixed steps, only shifts, compares and subtracts.
- Do all work on **unsigned magnitudes**, fix the sign at the end. `|INT_MIN|` fits in `uint32_t`, not in `int`.
- The only overflow is `INT_MIN / -1` (= 2^31); handle it first.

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
    int divide(int dividend, int divisor) {
        if (dividend == INT_MIN && divisor == -1) return INT_MAX;  // the only overflowing case
        const bool neg = (dividend < 0) != (divisor < 0);
        // Work on unsigned magnitudes: |INT_MIN| = 2^31 is representable in uint32_t, not in int.
        const uint32_t a = dividend < 0 ? 0u - static_cast<uint32_t>(dividend) : static_cast<uint32_t>(dividend);
        const uint32_t b = divisor < 0 ? 0u - static_cast<uint32_t>(divisor) : static_cast<uint32_t>(divisor);
        uint32_t q = 0, r = 0;
        for (int i = 31; i >= 0; --i) {  // restoring long division: one quotient bit per step
            r = (r << 1) | ((a >> i) & 1u);  // r < b <= 2^31 before the shift, so no overflow
            if (r >= b) {
                r -= b;
                q |= 1u << i;
            }
        }
        // C++20: unsigned -> signed conversion is modular, so 2^31 -> INT_MIN is well defined.
        return static_cast<int>(neg ? 0u - q : q);
    }
};
```

## Embedded variant
This is what `__aeabi_uidiv` / `__udivsi3` does on a core with no divide instruction. Returning quotient and
remainder together matters: callers often need both (ring index wrap, base conversion, fixed-point scaling).

```cpp
// Software unsigned divide for cores without a hardware divider (Cortex-M0/M0+, RV32I without M).
// CLZ-aligns the divisor under the dividend so the loop runs clz(b) - clz(a) + 1 times, not 32.
// (M0 has no CLZ instruction either - there std::countl_zero becomes a short sequence or a LUT.)
struct UDiv {
    uint32_t q, r;
};

constexpr UDiv udiv32(uint32_t a, uint32_t b) {  // precondition: b != 0
    if (a < b) return {0, a};
    int shift = std::countl_zero(b) - std::countl_zero(a);  // >= 0 because a >= b
    uint32_t d = b << shift;  // top set bit of d aligned with top set bit of a: cannot overflow
    uint32_t q = 0;
    for (; shift >= 0; --shift, d >>= 1) {
        q <<= 1;
        if (a >= d) {
            a -= d;
            q |= 1u;
        }
    }
    return {q, a};  // a is now the remainder
}

static_assert(udiv32(100, 7).q == 14 && udiv32(100, 7).r == 2);
static_assert(udiv32(0xFFFFFFFFu, 1).q == 0xFFFFFFFFu);
```

## Complexity
- LeetCode form: exactly 32 iterations, O(1) space - constant time, which is also a side-channel-friendly property.
- Variant: `clz(b) - clz(a) + 1` iterations (early exit when `a < b`), worst case still 32. Each iteration is ~4
  instructions on Thumb-1; a full 32-bit software divide costs on the order of 50-150 cycles versus 2-12 on a
  Cortex-M3/M4 `UDIV`.

## Pitfalls
- `-INT_MIN` and `abs(INT_MIN)` are signed-overflow UB. Negate in unsigned: `0u - uint32_t(x)`.
- `INT_MIN / -1` traps (SIGFPE) on x86 even with the hardware divider - it is not just a LeetCode quirk.
- The "doubling" approach (`while (b << 1 <= a)`) overflows unless done in unsigned/64-bit with care; the fixed
  32-step loop avoids that entirely because `r < b` before each shift.
- C++ truncates toward zero; floor division (Python) differs for negatives - be explicit about which you need.
- Division by zero is a precondition violation here; on a device decide: assert, saturate, or return an error.

## Interview angle (senior)
- **Why it matters:** Cortex-M0/M0+ (and many small RISC-V cores) have no divider. A single `/` in an inner loop
  (e.g. per-pixel normalization) silently pulls in a libgcc routine costing ~100 cycles.
- **"How do you avoid division entirely?"** Divide by a constant -> multiply by a precomputed reciprocal and shift
  (compilers do this automatically for literals). Runtime-constant divisor -> precompute the magic multiplier once.
  Power of two -> shift (careful: arithmetic shift rounds toward minus infinity, not zero, for negatives).
- **Quantization link:** TFLite-Micro/CMSIS-NN requantization never divides: the real scale ratio
  `s_in * s_w / s_out` is folded offline into an int32 multiplier M0 and a shift, applied as
  `(acc * M0 + round) >> (31 + shift)`. Being able to explain that is the senior answer to "where do divides go?".
- **"Signed version on M0?"** Take magnitudes, call `udiv32`, fix signs: quotient sign = XOR of signs, remainder
  takes the sign of the dividend (C/C++ semantics).

## Quick test
```cpp
int main() {
    Solution s;
    assert(s.divide(10, 3) == 3);
    assert(s.divide(7, -3) == -2);  // truncates toward zero
    assert(s.divide(-7, 3) == -2);
    assert(s.divide(0, 5) == 0);
    assert(s.divide(INT_MIN, -1) == INT_MAX);  // clamp
    assert(s.divide(INT_MIN, 1) == INT_MIN);
    assert(s.divide(INT_MIN, 2) == INT_MIN / 2);
    assert(s.divide(INT_MIN, INT_MIN) == 1);
    assert(s.divide(INT_MAX, INT_MIN) == 0);
    assert(s.divide(INT_MAX, -1) == -INT_MAX);
    assert(s.divide(INT_MIN, INT_MAX) == -1);

    std::mt19937 rng(1);
    for (int i = 0; i < 200000; ++i) {
        const int a = static_cast<int>(rng()) >> (rng() % 31);  // spread magnitudes
        int b = static_cast<int>(rng()) >> (rng() % 31);
        if (b == 0) b = 1;
        if (a == INT_MIN && b == -1) continue;
        assert(s.divide(a, b) == a / b);
        const uint32_t ua = rng() >> (rng() % 32), ub = (rng() >> (rng() % 32)) | 1u;
        const UDiv d = udiv32(ua, ub);
        assert(d.q == ua / ub && d.r == ua % ub);
    }
    puts("ok");
}
```
