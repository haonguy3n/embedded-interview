# 1143. Longest Common Subsequence

**Difficulty:** Medium · **Pattern:** 2D DP on strings, rolling rows · **Link:** [LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given two strings, return the length of the longest sequence of characters that appears in both in the same
relative order (not necessarily contiguous). Example: "abcde" and "ace" give 3 ("ace"). "abc" and "def" give 0.

## Key insight
- `dp[i][j]` = the LCS of the prefixes `a[0..i)` and `b[0..j)`. Row 0 and column 0 are 0.
- If `a[i-1] == b[j-1]`, extend the diagonal: `dp[i-1][j-1] + 1`. Otherwise drop a character from one
  side: `max(dp[i-1][j], dp[i][j-1])`.
- Row i only reads row i-1 and itself, so keep **two rows** and swap the pointers after each row. That's
  O(min(m, n)) memory. A single row plus a `diag` scalar also works (see [72](0072-edit-distance.md)).
  Two rows are easier to get right under interview pressure.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <string>
#include <vector>

class Solution {
public:
    int longestCommonSubsequence(std::string text1, std::string text2) {
        const std::size_t m = text1.size(), n = text2.size();
        // Flat (m+1) x (n+1) table: one allocation, row-major, dp[i*(n+1)+j].
        // dp(i, j) = LCS length of text1[0..i) and text2[0..j); row/col 0 are 0.
        std::vector<int> dp((m + 1) * (n + 1), 0);
        auto at = [&](std::size_t i, std::size_t j) -> int& { return dp[i * (n + 1) + j]; };
        for (std::size_t i = 1; i <= m; ++i)
            for (std::size_t j = 1; j <= n; ++j)
                at(i, j) = text1[i - 1] == text2[j - 1]
                               ? at(i - 1, j - 1) + 1                   // extend a match
                               : std::max(at(i - 1, j), at(i, j - 1));  // drop one char
        return at(m, n);
    }
};
```

## Embedded variant
This version keeps two rolling rows in caller scratch, swaps pointers instead of copying, puts the shorter
string in the row, and uses 16-bit cells.
```cpp
#include <cstddef>
#include <cstdint>
#include <string_view>
#include <utility>

// Rolling rows: `prev` = row i-1, `cur` = row i, swapped by pointer after
// each outer step (no copying). Caller provides scratch of 2 * (min(m,n) + 1)
// cells. uint16_t is enough for strings up to 65535 chars and halves traffic.
inline std::uint16_t lcs_length(std::string_view a, std::string_view b,
                                std::uint16_t* scratch) noexcept {
    if (a.size() < b.size()) std::swap(a, b);        // rows span the shorter string
    const std::size_t n = b.size();
    std::uint16_t* prev = scratch;
    std::uint16_t* cur = scratch + n + 1;
    for (std::size_t j = 0; j <= n; ++j) prev[j] = 0;
    cur[0] = 0;                                        // column 0 stays 0 in every row
    for (std::size_t i = 1; i <= a.size(); ++i) {
        const char ai = a[i - 1];
        for (std::size_t j = 1; j <= n; ++j) {
            if (ai == b[j - 1])
                cur[j] = static_cast<std::uint16_t>(prev[j - 1] + 1);
            else
                cur[j] = prev[j] > cur[j - 1] ? prev[j] : cur[j - 1];
        }
        std::swap(prev, cur);                          // row i becomes "previous"
    }
    return prev[n];                                    // after the final swap, prev = last row
}
```

## Complexity
- Time O(m * n). Space: table O(m * n) (1000 x 1000 ints = 4 MB). Rolling rows need O(min(m, n)), which is
  about 4 KB for 1000 chars with uint16.
- Both rows fit in L1, so the inner loop streams `b`, `prev`, and `cur` sequentially. The flat table beats
  `vector<vector<int>>` (one allocation, no per-row pointer chase) but still writes 4mn bytes, which rolling
  rows avoid.

## Pitfalls
- Returning `cur[n]` after the final swap reads the stale row. After the swap the last computed row is
  `prev`.
- Not initializing `cur[0] = 0`: column 0 is never written inside the loop, so it must be zeroed once in
  both buffers (`prev` is fully zeroed, `cur[0]` explicitly).
- Confusing subsequence with substring: longest common **substring** resets to 0 on a mismatch and
  takes the max over all cells.
- A narrow cell type (`uint16_t`) must bound the answer by the shorter length. State the limit (65535).
- The `?:` in the Solution requires both branches to be the same type (`int`). Mixing unsigned cells with
  `int` would trigger `-Wsign-compare` surprises.

## Interview angle (senior)
- **"Relation to edit distance?"** With insert and delete only (no replace), the distance is
  `m + n - 2 * LCS`. That's what `diff` minimizes.
- **"Reconstruct the subsequence with rolling rows?"** Not directly. Use Hirschberg (O(min) space, about 2x
  time), or keep the full table of 1-bit or 2-bit directions (mn/8 bytes). This trade-off comes up with
  every DP.
- **"Faster in practice?"** Bit-parallel LCS (Allison-Dix / Hyyro) processes 64 cells per word op. When
  matches are sparse, Hunt-Szymanski reduces to an LIS over match pairs, giving O((r + n) log n) (see
  [300](0300-longest-increasing-subsequence.md)).
- **"Parallelize?"** Cells on the same anti-diagonal are independent, so a wavefront maps onto SIMD lanes
  or GPU threads. This is the same dependency structure as DTW, Smith-Waterman, and CTC alignment.
- **"Embedded relevance?"** DTW for gesture and keyword templates on MCUs, sequence alignment of sensor
  events, and model diffing (layer-name alignment between two graph versions) all use this same 2-row
  kernel.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    assert(s.longestCommonSubsequence("abcde", "ace") == 3);
    assert(s.longestCommonSubsequence("abc", "abc") == 3);
    assert(s.longestCommonSubsequence("abc", "def") == 0);
    assert(s.longestCommonSubsequence("", "abc") == 0);

    std::uint16_t scratch[2 * 64];
    assert(lcs_length("abcde", "ace", scratch) == 3);
    assert(lcs_length("ace", "abcde", scratch) == 3);
    assert(lcs_length("", "", scratch) == 0 && lcs_length("x", "", scratch) == 0);
    assert(lcs_length("AGGTAB", "GXTXAYB", scratch) == 4);   // GTAB

    std::mt19937 rng(13);
    auto rnd = [&] {
        std::string w(rng() % 20, 'a');
        for (char& ch : w) ch = static_cast<char>('a' + rng() % 4);
        return w;
    };
    for (int iter = 0; iter < 3000; ++iter) {
        std::string x = rnd(), y = rnd();
        const int want = s.longestCommonSubsequence(x, y);
        assert(lcs_length(x, y, scratch) == want && lcs_length(y, x, scratch) == want);
        assert(static_cast<std::size_t>(want) <= std::min(x.size(), y.size()));
    }
    puts("ok");
}
```
