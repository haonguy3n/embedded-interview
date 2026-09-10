# 62. Unique Paths

**Difficulty:** Medium · **Pattern:** Grid DP / combinatorics · **Link:** [LeetCode 62](https://leetcode.com/problems/unique-paths/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
A robot starts at the top-left of an `m x n` grid and may only step right or down. Count the distinct routes
to the bottom-right cell. Example: a 3 x 7 grid has 28 routes. A 3 x 2 grid has 3 (RDD, DRD, DDR).

## Key insight
- DP: `paths(i, j) = paths(i-1, j) + paths(i, j-1)`, where the first row and column are 1. Each row only
  needs the previous row, and updating in place left to right makes it **one row**: `row[j] += row[j-1]`.
- Closed form: every route is a sequence of `m-1` downs and `n-1` rights, so the answer is
  `C(m+n-2, m-1)`. Choose `k = min(m-1, n-1)` for the fewest iterations.
- **Overflow-safe incremental nCk:** multiply and divide alternately so the running value is always
  `C(N-k+i, i)`, an exact integer. Cancelling gcds first means the multiply overflows only when the true
  binomial does.

## Solution (C++, LeetCode signature)
```cpp
#include <vector>

class Solution {
public:
    int uniquePaths(int m, int n) {
        // paths(i, j) = paths(i-1, j) + paths(i, j-1). One row suffices:
        // before the update row[j] still holds "up", row[j-1] already holds "left".
        std::vector<int> row(n, 1);                 // first row: one path to each cell
        for (int i = 1; i < m; ++i)
            for (int j = 1; j < n; ++j)
                row[j] += row[j - 1];
        return row[n - 1];                          // LeetCode bounds the answer by 2e9 < INT_MAX
    }
};
```

## Embedded variant
This is the O(min(m, n)) time, O(1) space closed form. It reports overflow instead of silently wrapping.
```cpp
#include <algorithm>
#include <cstdint>
#include <numeric>
#include <optional>

// Closed form: choose which k = min(m, n) - 1 of the N = m + n - 2 moves go
// the short way, i.e. C(N, k). Built incrementally: after step i,
// res == C(N - k + i, i), an exact integer at every step. Cancelling gcds
// before multiplying means res * num overflows only if that exact
// intermediate binomial does, and the intermediates are non-decreasing,
// so nullopt <=> the final answer does not fit in 64 bits.
inline std::optional<std::uint64_t> unique_paths_comb(std::uint32_t m, std::uint32_t n) noexcept {
    if (m == 0 || n == 0) return 0;
    const std::uint64_t N = std::uint64_t{m} + n - 2;
    const std::uint64_t k = std::min(m, n) - 1;
    std::uint64_t res = 1;
    for (std::uint64_t i = 1; i <= k; ++i) {
        std::uint64_t num = N - k + i, den = i;
        const std::uint64_t g1 = std::gcd(num, den);
        num /= g1;
        den /= g1;
        res /= den;             // exact: gcd(num, den) == 1 and den | res * num => den | res
        if (res > UINT64_MAX / num) return std::nullopt;
        res *= num;
    }
    return res;
}
```

## Complexity
- 1D DP: O(m * n) time, O(n) space (use `min(m, n)` as the row length to get O(min)). The 2D table would be
  O(m * n).
- Closed form: O(min(m, n)) iterations, each with a gcd (O(log) divisions), and O(1) space. It has no
  memory traffic at all and suits a constexpr or compile-time table. On cores without a hardware divider,
  the gcd and division cost matters, but k is small.

## Pitfalls
- **Naive `N! / (k! (N-k)!)`**: 21! already overflows uint64. Never compute factorials.
- **`res = res * num / i`** without gcd cancellation is exact (division always divides), but `res * num` can
  overflow even when the result fits. For example, the step to C(66,33) multiplies about 3.6e18 by 66
  before dividing by 33. Cancel `gcd(num, i)` first, then divide `res` by what's left.
- `res / i * num` (dividing first) is **wrong**: `res` need not be divisible by `i` on its own.
- 32-bit DP: the LeetCode answer is at most 2e9 < INT_MAX, but just barely. Every row cell is at most the
  final answer, so bounding the answer bounds every cell. Outside those constraints, use `uint64_t` or
  check bounds.
- `m == 1 || n == 1` gives 1. Both implementations handle it without special-casing (the empty loop).

## Interview angle (senior)
- **"DP or formula?"** The formula when there are no obstacles. DP as soon as the grid has obstacles (LC
  63) or weights (LC 64), because the closed form disappears but the rolling row survives unchanged.
- **"How do you know nullopt is exact?"** The intermediate values `C(N-k+i, i)` are non-decreasing in i
  (the ratio `(N-k+i+1)/(i+1)` is at least 1), so if any step overflows, the final answer overflows too. The
  overflow check is on the exact product, after cancellation.
- **"Modular answer?"** You can't divide under mod p directly. Multiply by the modular inverse (Fermat:
  `i^(p-2) mod p` for prime p), or precompute factorial and inverse-factorial tables.
- **"Why does this belong in an embedded interview?"** It checks integer-range discipline: knowing where
  intermediates overflow, choosing the order of operations to keep values exact, and reporting overflow
  rather than wrapping. That's the same discipline as requantization (`(acc * M) >> shift` with a 64-bit
  intermediate) in int8 kernels.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>

int main() {
    Solution s;
    assert(s.uniquePaths(3, 7) == 28);
    assert(s.uniquePaths(3, 2) == 3);
    assert(s.uniquePaths(1, 1) == 1 && s.uniquePaths(1, 100) == 1);
    assert(s.uniquePaths(17, 17) == 601080390);

    assert(unique_paths_comb(3, 7) == 28u && unique_paths_comb(7, 3) == 28u);
    assert(unique_paths_comb(34, 34) == 7219428434016265740ull);    // C(66,33) fits
    assert(unique_paths_comb(34, 35) == 14226520737620288370ull);   // C(67,33) fits
    assert(!unique_paths_comb(35, 35).has_value());                 // C(68,34) > 2^64
    assert(unique_paths_comb(2, 4000000000u) == 4000000000ull);     // wide dimension, k = 1

    // Cross-check against a saturating Pascal triangle (saturated == does not fit).
    constexpr std::uint64_t kSat = UINT64_MAX;
    static std::uint64_t C[80][80] = {};
    for (int a = 0; a < 80; ++a) {
        C[a][0] = C[a][a] = 1;
        for (int b = 1; b < a; ++b) {
            const std::uint64_t x = C[a - 1][b - 1], y = C[a - 1][b];
            C[a][b] = (x == kSat || y == kSat || x > kSat - y) ? kSat : x + y;
        }
    }
    for (std::uint32_t m = 1; m <= 40; ++m)
        for (std::uint32_t n = 1; n <= 40; ++n) {
            const std::uint64_t want = C[m + n - 2][m - 1];
            const auto got = unique_paths_comb(m, n);
            assert(want == kSat ? !got.has_value() : got == want);
            if (m <= 17 && n <= 17)
                assert(static_cast<std::uint64_t>(s.uniquePaths(static_cast<int>(m),
                                                                static_cast<int>(n))) == want);
        }
    puts("ok");
}
```
