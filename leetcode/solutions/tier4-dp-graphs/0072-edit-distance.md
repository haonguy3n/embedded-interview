# 72. Edit Distance

**Difficulty:** Medium · **Pattern:** 2D DP on strings (Levenshtein) · **Link:** [LeetCode 72](https://leetcode.com/problems/edit-distance/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Return the minimum number of single-character insertions, deletions, and replacements that turn `word1` into
`word2`. Example: "horse" to "ros" takes 3 (replace h with r, delete r, delete e).

## Key insight
- `dp[i][j]` = the cost of turning the first `i` chars of `a` into the first `j` chars of `b`.
  - Borders: `dp[i][0] = i` (delete everything) and `dp[0][j] = j` (insert everything).
  - Interior: `dp[i][j] = min(dp[i-1][j-1] + (a[i-1] != b[j-1]), dp[i-1][j] + 1, dp[i][j-1] + 1)`.
- Each cell reads **up**, **left**, and **up-left**. With a single row updated left to right, `row[j]` still
  holds "up", `row[j-1]` already holds "left", and "up-left" was overwritten one step earlier. Save it in a
  scalar `diag` before each overwrite.
- Put the shorter string along the row: O(min(m, n)) memory.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <string>
#include <vector>

class Solution {
public:
    int minDistance(std::string word1, std::string word2) {
        const std::size_t m = word1.size(), n = word2.size();
        // dp[i][j] = edits to turn word1[0..i) into word2[0..j)
        std::vector<std::vector<int>> dp(m + 1, std::vector<int>(n + 1));
        for (std::size_t i = 0; i <= m; ++i) dp[i][0] = static_cast<int>(i);   // delete all
        for (std::size_t j = 0; j <= n; ++j) dp[0][j] = static_cast<int>(j);   // insert all
        for (std::size_t i = 1; i <= m; ++i)
            for (std::size_t j = 1; j <= n; ++j) {
                const int sub = dp[i - 1][j - 1] + (word1[i - 1] != word2[j - 1]);
                dp[i][j] = std::min({sub,                  // replace (or free match)
                                     dp[i - 1][j] + 1,     // delete word1[i-1]
                                     dp[i][j - 1] + 1});   // insert word2[j-1]
            }
        return dp[m][n];
    }
};
```

## Embedded variant
This is the rolling-row version: one row plus a diagonal register, a caller-owned buffer, and no heap.
```cpp
#include <cstddef>
#include <cstdint>
#include <string_view>
#include <utility>

// Space-optimized: one row of min(m, n) + 1 cells (caller-provided, no heap)
// plus one scalar holding the diagonal dp[i-1][j-1] that the in-place update
// of row[j-1] has just overwritten.
inline std::uint32_t edit_distance(std::string_view a, std::string_view b,
                                   std::uint32_t* row) noexcept {
    if (a.size() < b.size()) std::swap(a, b);        // row spans the shorter string
    const std::size_t n = b.size();
    for (std::size_t j = 0; j <= n; ++j) row[j] = static_cast<std::uint32_t>(j);
    for (std::size_t i = 1; i <= a.size(); ++i) {
        std::uint32_t diag = row[0];                   // dp[i-1][0]
        row[0] = static_cast<std::uint32_t>(i);        // dp[i][0]
        const char ai = a[i - 1];
        for (std::size_t j = 1; j <= n; ++j) {
            const std::uint32_t up = row[j];           // dp[i-1][j], about to be overwritten
            const std::uint32_t sub = diag + (ai != b[j - 1]);
            const std::uint32_t ins_del = (up < row[j - 1] ? up : row[j - 1]) + 1;
            row[j] = sub < ins_del ? sub : ins_del;
            diag = up;                                 // becomes dp[i-1][j-1] for j+1
        }
    }
    return row[n];
}
```

## Complexity
- Time O(m * n). Space: 2D table O(m * n) (a `vector<vector<int>>` means m+1 separate heap blocks). The
  variant needs O(min(m, n)) cells.
- Memory traffic: the variant streams one row of `4 * (min + 1)` bytes per outer step, and that row stays in
  L1 (500 chars = 2 KB). The 2D version writes 4mn bytes and touches two rows per step.
- The row update carries a dependency through `row[j-1]` (left), so it doesn't vectorize directly. Wavefront
  (anti-diagonal) or bit-parallel (Myers) formulations are the SIMD route.

## Pitfalls
- Forgetting to save `diag` before overwriting `row[j]`. The variant then reads dp[i][j-1] as the
  diagonal and gives wrong answers.
- Resetting `row[0] = i` **before** capturing `diag = row[0]` for that row.
- Border initialization: `dp[0][j] = j`, not 0. Zeros compute a substring-matching variant instead.
- Swapping strings when you only need the distance is fine since the metric is symmetric. It is not fine if
  you're reconstructing an edit script, where insert and delete switch roles.
- `std::min({...})` needs `<algorithm>` and an initializer list with all the same type.

## Interview angle (senior)
- **"Recover the actual alignment in O(min) space?"** Use Hirschberg: divide and conquer on the middle row
  (a forward pass over the top half, a backward pass over the bottom half, split at the argmin, recurse).
  That's O(mn) time and O(min) space. Alternatively store 2-bit backpointers (mn/4 bytes).
- **"Only care if distance <= k?"** Use a banded DP: only cells with `|i - j| <= k` matter, giving O(k * n)
  time. Stop early once the whole band exceeds k. That's typical for fuzzy command matching on device.
- **"Faster?"** Myers' bit-vector algorithm packs a column into machine words, giving O(ceil(min/64) * max) with
  pure bit ops. That makes it a real candidate for a Cortex-M.
- **"Where does this show up in edge AI?"** Word error rate (WER/CER) for ASR evaluation is edit distance
  over tokens. So are fuzzy keyword and intent matching after speech recognition, and CTC-style alignment,
  which has the same DP lattice with log-probabilities instead of unit costs.
- **Guide rule:** for every DP, write the rolling-row version. It's the Embedded variant above, and it's
  what you'd actually put on the device.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    assert(s.minDistance("horse", "ros") == 3);
    assert(s.minDistance("intention", "execution") == 5);
    assert(s.minDistance("", "") == 0 && s.minDistance("abc", "") == 3 && s.minDistance("", "ab") == 2);

    std::uint32_t row[64];
    assert(edit_distance("horse", "ros", row) == 3);
    assert(edit_distance("ros", "horse", row) == 3);         // symmetric; row sized by min
    assert(edit_distance("", "", row) == 0 && edit_distance("kitten", "", row) == 6);
    assert(edit_distance("kitten", "sitting", row) == 3);

    std::mt19937 rng(8);
    auto rnd = [&] {
        std::string w(rng() % 12, 'a');
        for (char& ch : w) ch = static_cast<char>('a' + rng() % 3);
        return w;
    };
    for (int iter = 0; iter < 3000; ++iter) {
        std::string x = rnd(), y = rnd();
        const int want = s.minDistance(x, y);
        assert(edit_distance(x, y, row) == static_cast<std::uint32_t>(want));
        assert(edit_distance(y, x, row) == static_cast<std::uint32_t>(want));
    }
    puts("ok");
}
```
