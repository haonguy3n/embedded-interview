# 64. Minimum Path Sum

**Difficulty:** Medium · **Pattern:** Grid DP, rolling row / in place · **Link:** [LeetCode 64](https://leetcode.com/problems/minimum-path-sum/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Each cell of an `m x n` grid holds a non-negative cost. Moving only right or down from the top-left to the
bottom-right, find the route whose cells sum to the least. Example: `[[1,3,1],[1,5,1],[4,2,1]]` gives 7 via
1, 3, 1, 1, 1.

## Key insight
- `cost(i, j) = grid[i][j] + min(cost(i-1, j), cost(i, j-1))`. The first row and first column are prefix
  sums, since each cell there has only one possible predecessor.
- It's the same dependency shape as [62](0062-unique-paths.md), with `(min, +)` in place of `(+, x)`, so the
  same **single rolling row** works: `row[j] = min(row[j], row[j-1]) + grid[i][j]`.
- If you're allowed to destroy the input, the grid itself can be the table: **zero extra memory**.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    int minPathSum(std::vector<std::vector<int>>& grid) {
        const std::size_t m = grid.size(), n = grid[0].size();
        // row[j] = cheapest cost to reach (i, j). Before the update row[j] is
        // "from above"; row[j-1] was just updated and is "from the left".
        std::vector<int> row(n);
        row[0] = grid[0][0];
        for (std::size_t j = 1; j < n; ++j) row[j] = row[j - 1] + grid[0][j];
        for (std::size_t i = 1; i < m; ++i) {
            row[0] += grid[i][0];                        // first column: only from above
            for (std::size_t j = 1; j < n; ++j)
                row[j] = std::min(row[j], row[j - 1]) + grid[i][j];
        }
        return row[n - 1];
    }
};
```

## Embedded variant
This runs in place on a raw strided buffer, so it also works on a tile or sub-view of a larger cost map. It
uses int32 and needs no allocation.
```cpp
#include <cstddef>
#include <cstdint>

// In place, zero extra memory: overwrite the (row-major, strided) grid with
// prefix costs. Destroys the input -- fine for a scratch tensor, not for
// data you still need. `stride` >= cols lets this run on a sub-view of a
// larger buffer (e.g. a tile of a cost map) without copying.
inline std::int32_t min_path_sum_inplace(std::int32_t* g, std::size_t rows, std::size_t cols,
                                         std::size_t stride) noexcept {
    for (std::size_t j = 1; j < cols; ++j) g[j] += g[j - 1];
    for (std::size_t i = 1; i < rows; ++i) {
        std::int32_t* cur = g + i * stride;
        const std::int32_t* up = cur - stride;
        cur[0] += up[0];
        for (std::size_t j = 1; j < cols; ++j)
            cur[j] += up[j] < cur[j - 1] ? up[j] : cur[j - 1];
    }
    return g[(rows - 1) * stride + cols - 1];
}
```

## Complexity
- Time O(m * n). Space: one row gives O(n) (choose the shorter dimension as the row for O(min)). In place
  needs O(1) extra.
- Memory traffic: the rolling row reads the grid once (4mn bytes) and keeps the row in L1. In place does a
  read-modify-write of every cell (8mn bytes in total), but it needs no extra buffer. That's the right trade
  when SRAM is the constraint, and the wrong one when the grid lives in flash or is shared read-only.
- Row-major traversal matches the memory layout. A column-major walk over a row-major buffer would stride
  `4 * stride` bytes per access.

## Pitfalls
- The first column inside the loop: `row[0]` has no left neighbour. Handle it before the inner loop.
- `std::vector<std::vector<int>>&` in the LeetCode signature: rows are separate allocations. The flat
  strided pointer in the variant is what real image and tensor buffers look like.
- In place on an input you still need (for path reconstruction or a second query) destroys it. Document
  the side effect in the name (`_inplace`).
- Overflow: 200 x 200 cells of 200 each gives at most 8e4, which is fine. For general data, bound
  `(m + n - 1) * max_cost` against the accumulator width.
- Negative costs are still correct for this DAG DP (right/down moves only). They're not correct for
  Dijkstra-style solutions of the four-direction variant.

## Interview angle (senior)
- **"Moves in four directions?"** The graph has cycles, so the DP order no longer exists. Use Dijkstra with a
  binary heap (non-negative costs), or 0-1 BFS for costs in {0, 1}. That's a path planner over an occupancy
  or cost map.
- **"Recover the path?"** The in-place table still holds every prefix cost, so walk back from the goal,
  picking whichever of up or left has the smaller value. With the rolling row you'd need 1-bit decisions per
  cell (mn/8 bytes).
- **"Where does this appear in edge AI?"** Seam carving and dynamic time warping have the same min-plus
  grid recurrence. Stereo disparity semi-global matching (SGM) runs exactly this kind of scanline DP along
  several directions on embedded vision hardware.
- **"Vectorize?"** Within a row, `row[j-1]` creates a serial dependency. Process along anti-diagonals, or
  compute `min(up)` across the row with SIMD first and then do a serial prefix-min pass. On NPUs you
  restructure the problem so the dependency runs across tiles.
- **Guide rule recap:** full table, then one row, then in place. Say the memory cost of each step out loud.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
#include <cstdio>
#include <random>

static int brute(const std::vector<std::vector<int>>& g, std::size_t i, std::size_t j) {
    const int here = g[i][j];
    if (i + 1 == g.size() && j + 1 == g[0].size()) return here;
    int best = INT_MAX;
    if (i + 1 < g.size()) best = std::min(best, brute(g, i + 1, j));
    if (j + 1 < g[0].size()) best = std::min(best, brute(g, i, j + 1));
    return here + best;
}

int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 3, 1}, {1, 5, 1}, {4, 2, 1}};
    assert(s.minPathSum(a) == 7);                          // 1-3-1-1-1
    std::vector<std::vector<int>> b{{1, 2, 3}, {4, 5, 6}};
    assert(s.minPathSum(b) == 12);
    std::vector<std::vector<int>> one{{5}}, col{{1}, {2}, {3}};
    assert(s.minPathSum(one) == 5 && s.minPathSum(col) == 6);

    // In place on a 3x3 tile inside a 3x5 buffer (stride 5); padding untouched.
    std::int32_t buf[15] = {1, 3, 1, -9, -9,
                            1, 5, 1, -9, -9,
                            4, 2, 1, -9, -9};
    assert(min_path_sum_inplace(buf, 3, 3, 5) == 7);
    assert(buf[3] == -9 && buf[9] == -9 && buf[14] == -9);

    std::mt19937 rng(4);
    for (int iter = 0; iter < 500; ++iter) {
        const std::size_t m = 1 + rng() % 6, n = 1 + rng() % 6;
        std::vector<std::vector<int>> g(m, std::vector<int>(n));
        std::vector<std::int32_t> flat;
        for (auto& r : g)
            for (int& x : r) {
                x = static_cast<int>(rng() % 200);
                flat.push_back(x);
            }
        const int want = brute(g, 0, 0);
        assert(s.minPathSum(g) == want);
        assert(min_path_sum_inplace(flat.data(), m, n, n) == want);
    }
    puts("ok");
}
```
