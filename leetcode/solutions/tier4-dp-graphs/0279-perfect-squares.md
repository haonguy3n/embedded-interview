# 279. Perfect Squares

**Difficulty:** Medium · **Pattern:** 1D DP (unbounded knapsack) + number-theory shortcut · **Link:** [LeetCode 279](https://leetcode.com/problems/perfect-squares/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a positive integer `n`, return the smallest count of perfect squares (1, 4, 9, 16, ...) that add up to `n`;
the same square may be used repeatedly. Example: 12 = 4 + 4 + 4 -> 3; 13 = 4 + 9 -> 2.

## Key insight
- **DP:** `dp[i] = 1 + min over squares s <= i of dp[i - s]`, with `dp[0] = 0`. It is coin change where the coins
  are the squares; O(n sqrt n). Equivalent BFS view: levels = number of squares used, shortest path from n to 0.
- **Math shortcut (the senior answer):** the result is always 1..4.
  - Lagrange's four-square theorem: at most 4 squares are ever needed.
  - Legendre's three-square theorem: exactly 4 are needed iff `n = 4^a (8b + 7)`.
  - Otherwise test 1 (is `n` a square?) and 2 (is `n - x^2` a square for some `x`?); if neither, it is 3.
- The shortcut is O(sqrt n) time, O(1) memory, no table - it replaces a 40 KB DP table for n = 10^4.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstdint>
#include <vector>

class Solution {
public:
    int numSquares(int n) {
        // dp[i] = fewest perfect squares summing to i (unbounded knapsack / coin change).
        std::vector<int> dp(n + 1, n);         // n ones is always a valid upper bound
        dp[0] = 0;
        for (int i = 1; i <= n; ++i)
            for (int j = 1; j * j <= i; ++j)
                dp[i] = std::min(dp[i], dp[i - j * j] + 1);
        return dp[n];
    }
};
```

## Embedded variant
```cpp
// O(sqrt n) time, O(1) memory, any uint32 n -- number theory instead of DP:
//  * Lagrange: every n is a sum of at most 4 squares.
//  * Legendre: n needs 4 exactly when n = 4^a * (8b + 7).
//  * Otherwise: 1 if n is a square, 2 if n = x^2 + y^2 for some x, else 3.
static uint32_t isqrt_u32(uint32_t n) {           // exact floor(sqrt(n)), no float
    uint32_t r = 0;
    for (uint32_t bit = 1u << 30; bit; bit >>= 2) {  // digit-by-digit (base 4)
        if (n >= r + bit) { n -= r + bit; r = (r >> 1) + bit; }
        else r >>= 1;
    }
    return r;
}
static bool is_square(uint32_t n) { const uint32_t r = isqrt_u32(n); return r * r == n; }

int num_squares_math(uint32_t n) {
    if (n == 0) return 0;
    if (is_square(n)) return 1;
    uint32_t m = n;
    while ((m & 3u) == 0) m >>= 2;                 // strip factors of 4 (doesn't change the answer)
    if ((m & 7u) == 7) return 4;
    for (uint32_t x = 1; static_cast<uint64_t>(x) * x <= n / 2; ++x)  // x <= y suffices
        if (is_square(n - x * x)) return 2;
    return 3;
}
```

## Complexity
- DP: O(n sqrt n) time (~10^6 inner steps for n = 10^4), O(n) memory. The inner loop reads `dp[i - j*j]` at
  quadratically growing strides backwards - poor locality for large n, fine at 40 KB.
- Math: O(sqrt n) worst case (the two-square search), O(1) memory; integer-only `isqrt` costs 16 iterations.

## Pitfalls
- Using `std::sqrt` on floats/doubles for the square test: for large inputs `(int)sqrt(n)` can be off by one;
  always verify `r*r == n` (and neighbours) or use an exact integer square root as in the variant.
- Initializing `dp` with `INT_MAX` then adding 1 -> overflow. Use `n` (n ones) as the sentinel.
- The Legendre test must strip **all** factors of 4 first: 28 = 4 * 7 needs 4 squares, yet 28 mod 8 = 4.
- `x * x` overflows 32 bits once `x >= 65536` - bound the loop with a 64-bit product or `x*x <= n/2`.
- BFS formulation without a visited set revisits values exponentially.

## Interview angle (senior)
- **What they are testing:** can you recognize coin-change DP, and do you know when math beats the DP. Offer DP
  first (safe, general), then the theorem as the O(sqrt n), zero-memory upgrade - and say you would test it
  against the DP exhaustively, as done below for all n <= 10^4.
- **Memory-constrained follow-up:** "answer queries for n up to 10^6 on an MCU" - a DP table is 4 MB (int) or
  1 MB even with `uint8_t` (answers are <= 4, so 2 bits each = 250 KB). The closed form needs 0 bytes.
- **Generalization:** arbitrary coin sets (e.g. available kernel tile sizes that must sum exactly to a dimension)
  have no theorem - that is where DP (or bounded BFS) is the real tool. Mention `uint8_t` DP entries when the
  answer is known to be small: 4x less memory traffic.
- **Exact integer sqrt** is a reusable embedded primitive (no FPU on Cortex-M0/M3); the digit-by-digit method is
  branch-light and constant-time for fixed width.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>

int main() {
    Solution s;
    assert(s.numSquares(1) == 1 && s.numSquares(12) == 3 && s.numSquares(13) == 2);
    assert(s.numSquares(7) == 4 && s.numSquares(28) == 4 && s.numSquares(16) == 1);

    for (uint32_t v : {0u, 1u, 2u, 3u, 4u, 99u, 65535u, 65536u, 4294836225u, 4294967295u}) {
        const uint32_t r = isqrt_u32(v);
        assert(static_cast<uint64_t>(r) * r <= v && static_cast<uint64_t>(r + 1) * (r + 1) > v);
    }
    // DP table once, then compare every n up to 10^4 against the closed form.
    constexpr int N = 10000;
    std::vector<int> dp(N + 1, N);
    dp[0] = 0;
    for (int i = 1; i <= N; ++i)
        for (int j = 1; j * j <= i; ++j) dp[i] = std::min(dp[i], dp[i - j * j] + 1);
    for (int n = 0; n <= N; ++n) assert(num_squares_math(static_cast<uint32_t>(n)) == dp[n]);
    assert(s.numSquares(N) == dp[N] && s.numSquares(9999) == dp[9999]);

    assert(num_squares_math(4294967295u) == 4);   // 2^32-1 = 8b+7
    assert(num_squares_math(2147395600u) == 1);   // 46340^2
    assert(num_squares_math(1000000000u) == 2);   // 10^9 = 2^9 * 5^9: every prime is 1 mod 4 or 2
    puts("ok");
}
```
