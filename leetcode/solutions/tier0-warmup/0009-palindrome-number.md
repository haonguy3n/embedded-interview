# 9. Palindrome Number

**Difficulty:** Easy · **Pattern:** Math / digit manipulation · **Link:** [LeetCode 9](https://leetcode.com/problems/palindrome-number/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Decide whether an integer reads the same forwards and backwards in base 10, without converting it to a string.
Negative numbers are never palindromes because of the minus sign.
Example: `121` -> true, `-121` -> false, `10` -> false.

## Key insight
- Reversing the whole number can overflow (`2147483647` reversed is `7463847412`). Reverse only the *lower half*.
- Pop digits from `x` into `rev` until `rev >= x`: at that point you have consumed half the digits.
- Even digit count: `x == rev`. Odd digit count: the middle digit sits at the bottom of `rev`, so `x == rev / 10`.
- Any number ending in 0 (other than 0 itself) cannot be a palindrome - reject it up front, because the half-reversal
  loop cannot tell a trailing zero apart from "no digit" (see Pitfalls).

## Solution (C++, LeetCode signature)
```cpp
#include <climits>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    bool isPalindrome(int x) {
        if (x < 0 || (x % 10 == 0 && x != 0)) return false;
        int rev = 0;  // holds at most half the digits: never overflows
        while (x > rev) {
            rev = rev * 10 + x % 10;
            x /= 10;
        }
        return x == rev || x == rev / 10;
    }
};
```

## Embedded variant
Integer-only, no buffer, no `to_string`, unsigned arithmetic, generic over the width (8/16/32/64-bit sensor or ID
fields), and `constexpr` so it can be checked at compile time. On a Cortex-M0 (no hardware divide) each `/ 10` would be
a library call if the divisor were a variable; with a constant divisor the compiler emits multiply-high + shift.
```cpp
#include <concepts>

template <std::unsigned_integral U>
constexpr bool is_palindrome_u(U x) {
    if (x != 0 && x % 10 == 0) return false;
    U rev = 0;  // at most ceil(digits/2) digits: fits in U for every width
    while (x > rev) {
        rev = static_cast<U>(rev * 10 + x % 10);
        x = static_cast<U>(x / 10);
    }
    return x == rev || x == rev / 10;
}

// Signed wrapper: negatives are not palindromes. Never negate (INT32_MIN has no positive counterpart).
constexpr bool is_palindrome_i32(std::int32_t x) {
    return x >= 0 && is_palindrome_u(static_cast<std::uint32_t>(x));
}

static_assert(is_palindrome_u<std::uint64_t>(18446744066044764481ull));  // 20-digit palindrome, still no overflow
static_assert(!is_palindrome_u<std::uint16_t>(65535) && is_palindrome_u<std::uint16_t>(56765));
```

## Complexity
- O(d / 2) iterations for d decimal digits = O(log10 x). O(1) space.
- Cost per iteration is one divide-by-constant (a `umull`-style multiply-high plus shift after compiler strength
  reduction) and one multiply-add.

## Pitfalls
- Full reversal into `int` overflows for large inputs - that is UB, not just a wrong answer.
- Forgetting the trailing-zero guard: `10` would otherwise pass through the loop as `x = 1, rev = 0` then `x=0, rev=1`,
  and `x == rev / 10` becomes `0 == 0` -> wrongly true.
- `abs(INT_MIN)` / `-x` for negative inputs is UB; negatives are simply false.
- `x % 10` on negative `int` is negative in C++ (truncation toward zero) - another reason to reject negatives first.

## Interview angle (senior)
- This is really an overflow-reasoning question: can you bound every intermediate value? The same discipline applies
  to int32 accumulators in int8 GEMM (how many `int8 * int8` products fit before overflow: 2^31 / 2^14 = 131072).
- Follow-up: *why is division slow on MCUs?* Cortex-M0/M0+ have no divide instruction; M3/M4 `udiv` takes 2-12 cycles.
  Division by a constant is replaced by multiply-high and shift - check that your code keeps the divisor constant.
- Follow-up: *palindrome in another base?* Same loop with `% b` and `/ b`; for base 2 use bit reversal (LC 190) and
  compare with `x >> (32 - bit_width)`.
- Follow-up: *linked list or array?* Two pointers from both ends, or fast/slow pointers plus reversing half in place.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
int main() {
    Solution s;
    assert(s.isPalindrome(121));
    assert(!s.isPalindrome(-121));
    assert(!s.isPalindrome(10));
    assert(s.isPalindrome(0));
    assert(s.isPalindrome(7));
    assert(s.isPalindrome(1221));
    assert(!s.isPalindrome(1231));
    assert(!s.isPalindrome(INT_MAX));   // 2147483647: would overflow if fully reversed
    assert(s.isPalindrome(2147447412)); // largest int palindrome
    assert(!s.isPalindrome(INT_MIN));

    assert(is_palindrome_i32(2147447412) && !is_palindrome_i32(INT32_MIN) && !is_palindrome_i32(1000));
    assert(is_palindrome_u(0u) && is_palindrome_u(4294884924u) && !is_palindrome_u(4294967295u));
    assert(is_palindrome_u<std::uint8_t>(252) && !is_palindrome_u<std::uint8_t>(255));
    puts("ok");
}
```
