# 74. Search a 2D Matrix

**Difficulty:** Medium · **Pattern:** Binary search over a flattened index · **Link:** [LeetCode 74](https://leetcode.com/problems/search-a-2d-matrix/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Each row of an m x n matrix is sorted ascending, and every row starts with a value larger than the last value of the
previous row. Decide whether a target value occurs, in O(log(m*n)). Example: in `[[1,3,5,7],[10,11,16,20],[23,30,34,60]]`
the target 3 is present and 13 is not.

## Key insight
- Read row by row, the matrix is one sorted array of length `m*n`. Binary search on the virtual index `k` and map
  it back: `row = k / n`, `col = k % n`. That is exactly `idx = y*W + x` inverted.
- No need for a two-level search (find row, then column); one search over the flat range is simpler and has the same
  complexity.
- Use half-open `[lo, hi)` bounds and `lo + (hi - lo) / 2` - no overflow, no off-by-one.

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
        const size_t m = a.size(), n = a[0].size();
        size_t lo = 0, hi = m * n;                     // half-open [lo, hi)
        while (lo < hi) {
            const size_t mid = lo + (hi - lo) / 2;
            const int v = a[mid / n][mid % n];
            if (v == target) return true;
            if (v < target) lo = mid + 1;
            else            hi = mid;
        }
        return false;
    }
};
```

## Embedded variant
When the data really is one row-major buffer (a quantisation lookup table, a sorted breakpoint table for a
piecewise-linear activation, a calibration LUT), there is no 2D at all: it is `std::lower_bound` on a flat array.
Returning the insertion point is more useful than a bool - it gives the segment to interpolate in.

```cpp
// Returns first index i in [0, len) with buf[i] >= target, or len if none (lower_bound semantics).
// Branch-light form: the loop trip count depends only on len, which is friendly to timing analysis.
template <typename T>
std::size_t lower_bound_flat(const T* buf, std::size_t len, T target) {
    const T* base = buf;
    std::size_t n = len;
    while (n > 1) {
        const std::size_t half = n / 2;
        base = (base[half - 1] < target) ? base + half : base;   // compiles to a cmov on most targets
        n -= half;
    }
    return static_cast<std::size_t>(base - buf) + (n == 1 && *base < target);
}

template <typename T>
bool contains_2d(const T* buf, std::size_t H, std::size_t W, T target) {
    const std::size_t i = lower_bound_flat(buf, H * W, target);
    return i < H * W && buf[i] == target;             // (i / W, i % W) is the cell if found
}
```

## Complexity
- Time O(log(m*n)), space O(1).
- One `/` and one `%` by `n` per probe (a single `divmod`); on a Cortex-M0 without hardware divide this is a
  library call, so if `n` is a power of two use shifts/masks - or search per level (row then column) to avoid division.
- Binary search is cache-hostile for big tables (every probe a miss); for LUTs that fit in SRAM it is irrelevant.
  For huge static tables an Eytzinger (BFS-order) layout makes probes prefetchable.

## Pitfalls
- `(lo + hi) / 2` overflows for signed ints near INT_MAX; use `lo + (hi - lo) / 2`.
- `hi = m*n - 1` with unsigned types underflows when empty; half-open bounds avoid it.
- `m * n` in `int` can overflow for huge inputs (not on LeetCode, but on a 16-bit MCU `int` is 16 bits).
- Dividing by `m` instead of `n` when mapping back - the row stride is the number of columns.

## Interview angle (senior)
- The embedded skill here is **index arithmetic on a flat buffer** and knowing that 2D is just a view: tensors are
  `(N, C, H, W)` with strides, and "flattening" is free if the layout is contiguous.
- *"Where do sorted tables show up in inference?"* Piecewise-linear approximations of sigmoid/tanh/GELU in
  fixed point, histogram bin edges during calibration, bucketized features, top-k thresholds.
- *"Worst-case timing?"* The branchless version always runs `ceil(log2(len))` iterations - deterministic WCET, no
  branch mispredict penalty, and no data-dependent timing (matters for secure elements too).
- *"What if rows are sorted but not chained (LC 240)?"* Flattening breaks; use the staircase walk from a corner.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cstdio>
int main() {
    Solution s;
    vector<vector<int>> a{{1, 3, 5, 7}, {10, 11, 16, 20}, {23, 30, 34, 60}};
    assert(s.searchMatrix(a, 3));
    assert(!s.searchMatrix(a, 13));
    assert(s.searchMatrix(a, 1) && s.searchMatrix(a, 60));
    assert(!s.searchMatrix(a, 0) && !s.searchMatrix(a, 61));
    vector<vector<int>> one{{5}};
    assert(s.searchMatrix(one, 5) && !s.searchMatrix(one, 4));
    vector<vector<int>> empty;
    assert(!s.searchMatrix(empty, 1));

    // lower_bound_flat agrees with std::lower_bound for all lengths / targets
    vector<int16_t> v;
    for (int len = 0; len <= 20; ++len) {
        v.clear();
        for (int k = 0; k < len; ++k) v.push_back(static_cast<int16_t>(2 * k));   // 0,2,4,...
        for (int t = -2; t <= 2 * len + 1; ++t) {
            const auto want = std::lower_bound(v.begin(), v.end(), static_cast<int16_t>(t)) - v.begin();
            assert(lower_bound_flat(v.data(), v.size(), static_cast<int16_t>(t)) == static_cast<size_t>(want));
        }
    }
    const int flat[12] = {1, 3, 5, 7, 10, 11, 16, 20, 23, 30, 34, 60};
    assert(contains_2d(flat, 3, 4, 34) && !contains_2d(flat, 3, 4, 35) && !contains_2d(flat, 3, 4, 100));
    puts("ok");
}
```
