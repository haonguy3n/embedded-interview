# 7. Reverse Integer

**Difficulty:** Medium · **Pattern:** Math / overflow pre-check · **Link:** [LeetCode 7](https://leetcode.com/problems/reverse-integer/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Reverse the decimal digits of a signed 32-bit integer, keeping its sign. If the reversed value does not fit in
`int32_t`, return 0. You may not use a 64-bit type to hold the intermediate result.
Example: `-120 -> -21`; `1534236469 -> 0` (reversed value 9646324351 overflows).

## Key insight
- Pop digits with `x % 10` and `x / 10`; push with `r = r * 10 + d`.
- The check must happen **before** `r * 10 + d` is computed: signed overflow is undefined behavior, so "compute then
  test" is wrong in C++ (the optimizer may delete the test).
- Since C++11, `%` and `/` truncate toward zero, so for negative `x` the digit `d` is in `[-9, 0]` and `r` stays
  non-positive. That lets one loop handle both signs and INT_MIN with no `abs()` (which itself overflows on INT_MIN).
- Pre-check: `r > (MAX - d) / 10` for positive x, `r < (MIN - d) / 10` for negative x. Branch on the sign of `x`,
  not of `d` (d can be 0 for either sign); in each branch the right-hand side is computed without overflow.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <climits>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    int reverse(int x) {
        const bool neg = x < 0;
        int r = 0;
        while (x != 0) {
            const int d = x % 10;  // in [-9, 0] if neg else [0, 9] (truncation toward zero)
            x /= 10;
            if (neg ? r < (INT_MIN - d) / 10 : r > (INT_MAX - d) / 10) return 0;
            r = r * 10 + d;
        }
        return r;
    }
};
```

## Embedded variant
The classic "digit-by-digit with the 214748364 bound" form, and a generic checked multiply-accumulate using the
GCC/Clang overflow builtins (compile to a multiply plus a flag test - the same thing you want in a fixed-point MAC
that must detect saturation).
```cpp
inline int reverse_classic(int x) {
    int r = 0;
    while (x != 0) {
        const int d = x % 10;
        x /= 10;
        if (r > INT_MAX / 10 || (r == INT_MAX / 10 && d > 7)) return 0;
        if (r < INT_MIN / 10 || (r == INT_MIN / 10 && d < -8)) return 0;
        r = r * 10 + d;
    }
    return r;
}

// Returns false on overflow; *acc is unchanged in that case.
inline bool checked_mac(int32_t* acc, int32_t mul, int32_t add) {
    int32_t t;
    if (__builtin_mul_overflow(*acc, mul, &t)) return false;
    if (__builtin_add_overflow(t, add, &t)) return false;
    *acc = t;
    return true;
}
```

## Complexity
- O(log10 |x|) = at most 10 iterations; O(1) space.
- Two divisions per digit (`%` and `/` usually fuse into one `sdiv` + multiply-subtract). On a Cortex-M0 without a
  hardware divider each division is a library call - a reason to prefer multiply-by-reciprocal in hot loops.

## Pitfalls
- `std::abs(INT_MIN)` is UB; `-x` on INT_MIN is UB. Avoid negating.
- `long long r` passes LeetCode but violates the stated constraint and hides the real skill being tested.
- Testing `if (r * 10 / 10 != r)` after the fact is UB-based detection; `-fsanitize=undefined` flags it and the
  optimizer may fold it to `false`.
- Pre-C++11 (and C89) `%` with negative operands was implementation-defined; mention it if asked about old toolchains.
- Trailing zeros vanish (`120 -> 21`) - that is correct, not a bug.

## Interview angle (senior)
- The actual topic is "detect overflow before it happens". Same pattern appears in: accumulating int8 x int8 products
  into int32 (worst case (-128)*(-128) = 2^14 per term, so 2^17 - 1 terms are safe), requantization, timers.
- Follow-up: *why is signed overflow UB but unsigned wraps?* Historical ones-complement/sign-magnitude support and
  optimization freedom (loop induction). C++20 mandates two's complement representation but overflow is still UB.
- Follow-up: *what about saturating instead of returning 0?* ARM has `QADD`/`SSAT`; in C++ clamp with the same
  pre-check and return INT_MAX / INT_MIN.
- Follow-up: *without builtins, check a*b overflow?* For positive a, b: `a > INT_MAX / b`. Mixed signs need four cases,
  which is why the builtins exist.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    const int cases[][2] = {
        {123, 321}, {-123, -321}, {120, 21}, {0, 0}, {-120, -21},
        {1534236469, 0}, {INT_MAX, 0}, {INT_MIN, 0},
        {1463847412, 2147483641}, {-1463847412, -2147483641},  // largest-magnitude fits
        {1563847412, 0}, {-1563847412, 0}, {1000000003, 0}, {-1000000009, 0}, {7, 7}, {-8, -8},
    };
    for (auto& c : cases) {
        assert(s.reverse(c[0]) == c[1]);
        assert(reverse_classic(c[0]) == c[1]);
    }
    int32_t acc = 214748364;
    assert(checked_mac(&acc, 10, 7) && acc == INT_MAX);
    acc = 214748364;
    assert(!checked_mac(&acc, 10, 8) && acc == 214748364);
    acc = -214748364;
    assert(checked_mac(&acc, 10, -8) && acc == INT_MIN);
    puts("ok");
}
```
