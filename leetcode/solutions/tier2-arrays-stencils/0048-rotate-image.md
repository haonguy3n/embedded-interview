# 48. Rotate Image

**Difficulty:** Medium · **Pattern:** In-place matrix transform (transpose + reflect) · **Link:** [LeetCode 48](https://leetcode.com/problems/rotate-image/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You get an n x n square matrix and must turn it 90 degrees clockwise, modifying the matrix itself rather than
allocating a second one. Example: `[[1,2],[3,4]]` becomes `[[3,1],[4,2]]`.

## Key insight
- A clockwise rotation is a composition of two cheap in-place involutions: **transpose** (swap `a[i][j]` with
  `a[j][i]`) then **reverse every row**. Each step is just swaps, so O(1) extra memory.
- Counter-clockwise: transpose then reverse each column (or reverse rows first, then transpose).
- Alternative: rotate 4-cycles layer by layer (`top -> right -> bottom -> left`), touching each element exactly once.
  Fewer writes, but index math is easier to get wrong under pressure.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <utility>
#include <vector>
using namespace std;

class Solution {
public:
    void rotate(vector<vector<int>>& m) {
        const int n = static_cast<int>(m.size());
        for (int i = 0; i < n; ++i)              // transpose: upper triangle only
            for (int j = i + 1; j < n; ++j)
                swap(m[i][j], m[j][i]);
        for (auto& row : m)                      // mirror left-right
            reverse(row.begin(), row.end());
    }
};
```

## Embedded variant
Real image / tensor data lives in one flat row-major buffer, `idx = y * W + x`. The 4-cycle version touches each
element once and needs only one temporary; it works for any POD element type (int8 activations, uint16 pixels).

```cpp
// In-place 90-degree clockwise rotation of an n x n row-major buffer.
// Element (y, x) moves to (x, n-1-y).
template <typename T>
void rotate90_cw_inplace(T* buf, std::size_t n) {
    for (std::size_t layer = 0; layer < n / 2; ++layer) {
        const std::size_t first = layer, last = n - 1 - layer;
        for (std::size_t i = first; i < last; ++i) {
            const std::size_t off = i - first;
            T* top    = &buf[first * n + i];                 // (first, i)
            T* left   = &buf[(last - off) * n + first];      // (last-off, first)
            T* bottom = &buf[last * n + (last - off)];       // (last, last-off)
            T* right  = &buf[i * n + last];                  // (i, last)
            const T tmp = *top;
            *top = *left; *left = *bottom; *bottom = *right; *right = tmp;
        }
    }
}

// Non-square (H x W) cannot be rotated in place cheaply -> out-of-place into dst (W x H).
// Writes are strided here; for big images tile both loops (e.g. 8x8 or 32x32 blocks).
template <typename T>
void rotate90_cw(const T* src, T* dst, std::size_t H, std::size_t W) {
    for (std::size_t y = 0; y < H; ++y)
        for (std::size_t x = 0; x < W; ++x)
            dst[x * H + (H - 1 - y)] = src[y * W + x];
}
```

## Complexity
- Time O(n^2), extra space O(1) (in place) for square; out-of-place for rectangular.
- Transpose + reverse does ~2 passes over memory (n^2 reads + n^2 writes each, roughly); the 4-cycle version does one
  pass. The transpose reads column-wise, so for large n one side is always strided: blocked (tiled) transpose keeps
  both source and destination tiles in L1 / a DMA-friendly SRAM window.

## Pitfalls
- Transposing the full matrix (`j` from 0) swaps everything twice and leaves it unchanged; iterate `j > i` only.
- Direction mix-ups: transpose + reverse each row = clockwise; flip row order (vertical flip) + transpose = also
  clockwise; transpose + flip row order = counter-clockwise. Verify with a 2x2 on paper before coding.
- `size_t` loop counters with `n - 1 - layer` are fine only because `layer < n/2`; for n == 0 the loop never runs.
- Rectangular inputs are not square-rotatable in place without cycle-following permutation (O(1) space but slow).

## Interview angle (senior)
- **Layout transforms are this problem.** NCHW <-> NHWC conversion is a generalized transpose; image sensors deliver
  rotated/mirrored frames that must be fixed before the model; camera orientation in an edge vision pipeline is
  often a rotate-by-90 on a flat buffer. Interviewers want `idx = y*W + x` fluency.
- *"Can you avoid doing it at all?"* Yes: fold the rotation into the consumer's indexing (the first conv reads
  with swapped strides), or ask the ISP / DMA engine (2D DMA with negative stride) to do it for free.
- *"Cache behavior?"* Naive transpose is strided on one side; blocking by cache-line-sized tiles turns it into
  mostly sequential traffic. On SIMD: 4x4 / 8x8 in-register transposes (unpack/zip instructions).
- *"In-place for non-square?"* Possible with cycle-following over the permutation `k -> (k*H) mod (HW-1)`, but
  almost never worth it; an extra buffer from an arena is simpler and faster.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
int main() {
    Solution s;
    vector<vector<int>> a{{1, 2}, {3, 4}};
    s.rotate(a);
    assert((a == vector<vector<int>>{{3, 1}, {4, 2}}));
    vector<vector<int>> b{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    s.rotate(b);
    assert((b == vector<vector<int>>{{7, 4, 1}, {8, 5, 2}, {9, 6, 3}}));
    vector<vector<int>> one{{42}};
    s.rotate(one);
    assert(one[0][0] == 42);

    // flat buffer: 4 rotations == identity, and one rotation matches the vector version
    for (std::size_t n : {1u, 2u, 3u, 4u, 5u}) {
        vector<int8_t> buf(n * n), orig;
        for (std::size_t k = 0; k < n * n; ++k) buf[k] = static_cast<int8_t>(k);
        orig = buf;
        vector<vector<int>> ref(n, vector<int>(n));
        for (std::size_t y = 0; y < n; ++y)
            for (std::size_t x = 0; x < n; ++x) ref[y][x] = buf[y * n + x];
        s.rotate(ref);
        rotate90_cw_inplace(buf.data(), n);
        for (std::size_t y = 0; y < n; ++y)
            for (std::size_t x = 0; x < n; ++x) assert(buf[y * n + x] == ref[y][x]);
        for (int r = 0; r < 3; ++r) rotate90_cw_inplace(buf.data(), n);
        assert(buf == orig);
    }
    // rectangular 2x3 -> 3x2
    const int src[6] = {1, 2, 3, 4, 5, 6};  // [[1,2,3],[4,5,6]]
    int dst[6];
    rotate90_cw(src, dst, 2, 3);
    const int want[6] = {4, 1, 5, 2, 6, 3}; // [[4,1],[5,2],[6,3]]
    for (int k = 0; k < 6; ++k) assert(dst[k] == want[k]);
    puts("ok");
}
```
