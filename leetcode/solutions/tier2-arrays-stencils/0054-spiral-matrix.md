# 54. Spiral Matrix

**Difficulty:** Medium · **Pattern:** Boundary simulation / shrinking window · **Link:** [LeetCode 54](https://leetcode.com/problems/spiral-matrix/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an m x n matrix, output all of its elements in clockwise spiral order, starting at the top-left corner and
walking inward. Example: `[[1,2,3],[4,5,6],[7,8,9]]` gives `[1,2,3,6,9,8,7,4,5]`.

## Key insight
- Keep four inclusive bounds `top, bottom, left, right`. Walk the top row, right column, bottom row, left column,
  shrinking the matching bound after each edge.
- The only subtle part: after the first two edges the window may have collapsed to a single row or column, so guard
  the bottom-row and left-column walks with `top <= bottom` / `left <= right` to avoid emitting duplicates.
- No visited matrix needed: O(1) extra state beyond the output.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> spiralOrder(vector<vector<int>>& a) {
        vector<int> out;
        if (a.empty() || a[0].empty()) return out;
        int top = 0, bottom = static_cast<int>(a.size()) - 1;
        int left = 0, right = static_cast<int>(a[0].size()) - 1;
        out.reserve(a.size() * a[0].size());
        while (top <= bottom && left <= right) {
            for (int x = left; x <= right; ++x) out.push_back(a[top][x]);
            ++top;
            for (int y = top; y <= bottom; ++y) out.push_back(a[y][right]);
            --right;
            if (top <= bottom) {                         // still a row left?
                for (int x = right; x >= left; --x) out.push_back(a[bottom][x]);
                --bottom;
            }
            if (left <= right) {                         // still a column left?
                for (int y = bottom; y >= top; --y) out.push_back(a[y][left]);
                ++left;
            }
        }
        return out;
    }
};
```

## Embedded variant
Flat row-major source, caller-provided output buffer, no allocation. Signed indices because the bounds legitimately
go to -1 when the window closes.

```cpp
// Writes H*W elements of src (row-major, idx = y*W + x) in spiral order into dst.
// Returns number of elements written.
template <typename T>
std::size_t spiral_copy(const T* src, int H, int W, T* dst) {
    std::size_t k = 0;
    int top = 0, bottom = H - 1, left = 0, right = W - 1;
    while (top <= bottom && left <= right) {
        for (int x = left; x <= right; ++x) dst[k++] = src[top * W + x];          // contiguous
        ++top;
        for (int y = top; y <= bottom; ++y) dst[k++] = src[y * W + right];        // stride W
        --right;
        if (top <= bottom) {
            for (int x = right; x >= left; --x) dst[k++] = src[bottom * W + x];   // contiguous, reversed
            --bottom;
        }
        if (left <= right) {
            for (int y = bottom; y >= top; --y) dst[k++] = src[y * W + left];     // stride -W
            ++left;
        }
    }
    return k;
}
```

## Complexity
- Time O(m*n), extra space O(1) beyond the output.
- **Memory traffic is the real story.** Two of the four edges are column walks with stride `W * sizeof(T)`: for a
  1024-wide uint8 image every read on those edges is a new cache line (64x amplification), and on a DMA-fed MCU it
  defeats burst transfers. The output is written sequentially, which is the cheap side.

## Pitfalls
- Forgetting the `top <= bottom` / `left <= right` guards duplicates the middle row/column for non-square inputs
  (e.g. 3x4, 1xN, Nx1).
- Using `size_t` bounds: `right` and `bottom` go to -1 and wrap to huge values; keep them signed.
- Empty matrix or empty rows: `a[0]` on an empty vector is UB; check first.
- `top * W + x` in `int` overflows only past 2^31 elements - fine for images, but use `ptrdiff_t` for big tensors.

## Interview angle (senior)
- This is the canonical **non-contiguous access** exercise. The senior answer quantifies it: contiguous reads use
  every byte of a fetched cache line; strided reads use 1/64th of it. Same reason NCHW vs NHWC matters for
  depthwise vs pointwise convs, and why im2col exists (pay one reorganization pass to make the GEMM sequential).
- *"How would you make it cache-friendly?"* If the consumer tolerates it, reorder the traversal (e.g. process in
  tiles, or transpose once so both column edges become row reads). Otherwise prefetch the column edges or use 2D DMA
  with a stride descriptor so the CPU never sees the stride.
- *"Generate the inverse (fill a matrix in spiral order, LC 59)?"* Same loop with writes instead of reads.
- *"Direction-vector version?"* `dy/dx` arrays + visited set: simpler to reason about, but needs O(mn) extra state -
  bad trade on an MCU.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
int main() {
    Solution s;
    vector<vector<int>> a{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    assert((s.spiralOrder(a) == vector<int>{1, 2, 3, 6, 9, 8, 7, 4, 5}));
    vector<vector<int>> b{{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
    assert((s.spiralOrder(b) == vector<int>{1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7}));
    vector<vector<int>> row{{1, 2, 3}};
    assert((s.spiralOrder(row) == vector<int>{1, 2, 3}));
    vector<vector<int>> col{{1}, {2}, {3}};
    assert((s.spiralOrder(col) == vector<int>{1, 2, 3}));
    vector<vector<int>> empty;
    assert(s.spiralOrder(empty).empty());

    // flat variant agrees with the vector version on many shapes
    for (int H = 1; H <= 6; ++H)
        for (int W = 1; W <= 6; ++W) {
            vector<vector<int>> m(H, vector<int>(W));
            vector<int16_t> flat(H * W), out(H * W, -1);
            for (int y = 0; y < H; ++y)
                for (int x = 0; x < W; ++x) m[y][x] = flat[y * W + x] = static_cast<int16_t>(y * W + x);
            const vector<int> ref = s.spiralOrder(m);
            assert(spiral_copy(flat.data(), H, W, out.data()) == static_cast<std::size_t>(H * W));
            for (int k = 0; k < H * W; ++k) assert(out[k] == ref[k]);
        }
    puts("ok");
}
```
