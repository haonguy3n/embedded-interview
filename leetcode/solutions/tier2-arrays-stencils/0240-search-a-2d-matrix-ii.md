# 240. Search a 2D Matrix II

**Difficulty:** Medium · **Pattern:** Staircase walk from a corner (monotone 2D pruning) · **Link:** [LeetCode 240](https://leetcode.com/problems/search-a-2d-matrix-ii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
An m x n matrix has every row sorted left-to-right and every column sorted top-to-bottom (but rows are not chained
together). Report whether a target is present. Example: in `[[1,4,7],[2,5,8],[3,6,9]]`, 5 is present and 10 is not.

## Key insight
- Start at the **top-right** corner. That cell is the largest in its row and the smallest in its column, so one
  comparison discards a whole row or a whole column:
  - value > target -> everything below in this column is larger too -> move left (`x--`).
  - value < target -> everything left in this row is smaller too -> move down (`y++`).
- At most `m + n` steps. (Bottom-left works symmetrically; top-left and bottom-right do not, because both moves
  go the same direction in value.)
- Flattening + binary search (LC 74) is invalid here: rows are not chained.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <vector>
using namespace std;

class Solution {
public:
    bool searchMatrix(vector<vector<int>>& a, int target) {
        if (a.empty() || a[0].empty()) return false;
        const int H = static_cast<int>(a.size());
        int y = 0, x = static_cast<int>(a[0].size()) - 1;    // top-right corner
        while (y < H && x >= 0) {
            const int v = a[y][x];
            if (v == target) return true;
            if (v > target) --x;                             // drop column x
            else            ++y;                             // drop row y
        }
        return false;
    }
};
```

## Embedded variant
Flat row-major buffer with an explicit row stride (so it also works on a sub-window / ROI of a larger tensor without
copying). Walking from the bottom-left instead keeps the pointer moving forward in memory on "right" moves.

```cpp
// Staircase search on H x W window starting at base, row stride `stride` elements (stride >= W).
// Returns true and writes (oy, ox) if found.
template <typename T>
bool staircase_find(const T* base, int H, int W, std::ptrdiff_t stride, T target, int* oy, int* ox) {
    int y = H - 1, x = 0;                                     // bottom-left corner
    while (y >= 0 && x < W) {
        const T v = base[y * stride + x];
        if (v == target) { *oy = y; *ox = x; return true; }
        if (v > target) --y;                                  // drop row y
        else            ++x;                                  // drop column x
    }
    return false;
}

// Counting variant (building block for "k-th smallest in sorted matrix", LC 378): number of cells <= t, O(H+W).
template <typename T>
std::size_t count_leq(const T* base, int H, int W, std::ptrdiff_t stride, T t) {
    std::size_t cnt = 0;
    int y = H - 1, x = 0;
    while (y >= 0 && x < W) {
        if (base[y * stride + x] <= t) { cnt += static_cast<std::size_t>(y + 1); ++x; }  // whole column top..y
        else --y;
    }
    return cnt;
}
```

## Complexity
- Time O(m + n), space O(1). Every step removes one row or one column.
- Alternatives: binary search in each row O(m log n) - better only if m << n (then search rows and walk the short
  dimension); divide-and-conquer on quadrants O(n^1.58) - worse, don't.
- Memory: vertical moves are stride-W jumps (a cache miss each for wide rows); horizontal moves are sequential.
  Walking along the longer dimension horizontally keeps more of the steps cache-friendly.

## Pitfalls
- Starting at the top-left or bottom-right: both neighbours are larger (or both smaller), so no pruning decision.
- Signed/unsigned: `x = n - 1` with `size_t` and then `x >= 0` is always true -> infinite loop / OOB. Keep `int`.
- Empty matrix / empty rows.
- Duplicates are fine - any match returns true.

## Interview angle (senior)
- This is the "use the structure instead of brute force" question: two monotonic axes give linear search on a 2D
  grid. Senior follow-up is usually the counting form: `count_leq` + binary search on the value range gives
  k-th smallest in O((m+n) log range) with O(1) memory - the kind of trick used for **median / percentile
  selection over a sorted tile** (e.g. calibration percentile clipping) without sorting a copy.
- *"Why top-right?"* Say the invariant: the corner is max of its row and min of its column, so the comparison
  outcome eliminates a line in both cases.
- *"Strided sub-matrix?"* Pass base pointer + stride - the same way a conv kernel addresses a tile of a padded
  feature map. Using `ptrdiff_t` for stride avoids `int` overflow on large tensors.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
int main() {
    Solution s;
    vector<vector<int>> a{{1, 4, 7, 11, 15}, {2, 5, 8, 12, 19}, {3, 6, 9, 16, 22},
                          {10, 13, 14, 17, 24}, {18, 21, 23, 26, 30}};
    assert(s.searchMatrix(a, 5) && !s.searchMatrix(a, 20));
    assert(s.searchMatrix(a, 1) && s.searchMatrix(a, 30) && s.searchMatrix(a, 18) && s.searchMatrix(a, 15));
    assert(!s.searchMatrix(a, 0) && !s.searchMatrix(a, 31));
    vector<vector<int>> row{{1, 3, 5}};
    assert(s.searchMatrix(row, 3) && !s.searchMatrix(row, 4));
    vector<vector<int>> col{{1}, {3}, {5}};
    assert(s.searchMatrix(col, 5) && !s.searchMatrix(col, 2));
    vector<vector<int>> empty;
    assert(!s.searchMatrix(empty, 1));

    // flat variant on a 3x3 ROI inside a 5-wide buffer: a[1..3][1..3] = {5,8,12},{6,9,16},{13,14,17}
    int buf[25];
    for (int y = 0; y < 5; ++y)
        for (int x = 0; x < 5; ++x) buf[y * 5 + x] = a[y][x];
    const int* roi = buf + 1 * 5 + 1;
    int oy = -1, ox = -1;
    assert(staircase_find(roi, 3, 3, 5, 16, &oy, &ox) && oy == 1 && ox == 2);
    assert(!staircase_find(roi, 3, 3, 5, 4, &oy, &ox));    // 4 is outside the ROI
    assert(!staircase_find(roi, 3, 3, 5, 18, &oy, &ox));
    // count_leq vs brute force on the full 5x5
    for (int t = -1; t <= 31; ++t) {
        size_t brute = 0;
        for (int k = 0; k < 25; ++k) brute += buf[k] <= t;
        assert(count_leq(buf, 5, 5, 5, t) == brute);
    }
    puts("ok");
}
```
