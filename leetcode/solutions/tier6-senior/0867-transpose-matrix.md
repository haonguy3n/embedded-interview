# 867. Transpose Matrix

**Difficulty:** Easy · **Pattern:** Layout transform / cache blocking · **Link:** [LeetCode 867](https://leetcode.com/problems/transpose-matrix/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an `m x n` matrix (not necessarily square), return its `n x m` transpose: element `(i, j)` moves to `(j, i)`.
Example: `[[1,2,3],[4,5,6]]` -> `[[1,4],[2,5],[3,6]]`.

## Key insight
- Algorithmically trivial: `out[j][i] = in[i][j]`. The interesting part is **memory access**: one side is read or
  written with stride `m` (or `n`), so every access in the naive loop can touch a new cache line.
- Fix by **tiling**: transpose `B x B` blocks so that both the `B` source lines and the `B` destination lines stay in
  cache (or in registers) while the block is processed. Pick `B` so `2 * B` lines fit in L1 - e.g. `B = 8..32`.
- Non-square in-place transpose is a permutation-cycle problem (hard); out-of-place into a second buffer is the norm.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    std::vector<std::vector<int>> transpose(std::vector<std::vector<int>>& matrix) {
        const size_t m = matrix.size(), n = matrix[0].size();
        std::vector<std::vector<int>> out(n, std::vector<int>(m));
        for (size_t i = 0; i < m; ++i)          // read rows sequentially,
            for (size_t j = 0; j < n; ++j)      // write columns with stride (one row vector each)
                out[j][i] = matrix[i][j];
        return out;
    }
};
```

## Embedded variant
Cache-blocked out-of-place transpose on flat row-major buffers with explicit strides (so it works on sub-tiles and
padded rows), plus the in-place square case. Typical uses: NCHW <-> NHWC-style layout changes on a channel plane,
preparing the `B^T` operand for a GEMM kernel that wants both operands K-contiguous, and turning a row-wise
running-sum pass into a column-wise one.
```cpp
// dst[j * dst_stride + i] = src[i * src_stride + j] for i < rows, j < cols. Buffers must not overlap.
template <typename T, size_t B = 16>
void transpose_tiled(const T* src, size_t rows, size_t cols, size_t src_stride, T* dst, size_t dst_stride) {
    for (size_t i0 = 0; i0 < rows; i0 += B) {
        const size_t i1 = std::min(i0 + B, rows);
        for (size_t j0 = 0; j0 < cols; j0 += B) {
            const size_t j1 = std::min(j0 + B, cols);
            for (size_t i = i0; i < i1; ++i)       // inside a tile both access patterns stay within
                for (size_t j = j0; j < j1; ++j)   // B source lines and B destination lines
                    dst[j * dst_stride + i] = src[i * src_stride + j];
        }
    }
}

// In-place transpose of an n x n matrix: swap across the diagonal, tile by tile.
template <typename T, size_t B = 16>
void transpose_square_inplace(T* a, size_t n) {
    for (size_t i0 = 0; i0 < n; i0 += B)
        for (size_t j0 = i0; j0 < n; j0 += B) {  // only tiles on or above the diagonal
            const size_t i1 = std::min(i0 + B, n), j1 = std::min(j0 + B, n);
            for (size_t i = i0; i < i1; ++i)
                for (size_t j = (i0 == j0 ? i + 1 : j0); j < j1; ++j) std::swap(a[i * n + j], a[j * n + i]);
        }
}
```

## Complexity
- O(mn) time for every version; the difference is cache misses. Naive: up to one miss per element on the strided
  side once a column of destination lines exceeds the cache (m lines of 64 B). Tiled: about `mn / (line/elem)` misses
  per side - near the streaming minimum.
- Bytes moved: `2 * m * n * sizeof(T)` minimum (read once, write once). A transpose is purely bandwidth bound;
  measure GB/s against `memcpy` of the same size - a good tiled transpose gets within ~2x.
- In-place square: O(1) extra, same traffic.

## Pitfalls
- `out` must be `n x m`, not `m x n` - the most common bug on non-square input.
- In-place only for square matrices; for `m != n` in place you need cycle-following (and a bitmap or cycle-leader
  math), which is rarely worth it on device - use a scratch buffer.
- Tile size is not free: `B` too large thrashes L1 (and cache-set conflicts when the stride is a power of two - pad
  the row stride by one cache line to break the aliasing).
- The inner loop over `j` writes with stride `dst_stride`; on MCUs without cache (Cortex-M4 SRAM) tiling does not
  help - there, the win comes from DMA 2D transfers or reading 4 bytes at once and scattering.

## Interview angle (senior)
- "Layout transform" is a real line item in edge inference latency. NHWC vs NCHW, int8 GEMM kernels that want
  `B` pre-transposed / pre-packed (done once, offline, at model conversion) - avoid runtime transposes when you can.
- Follow-up: *why pad the stride?* With a 4096-byte row stride, every row of a column maps to the same cache set;
  a 16-way L1 then holds only 16 of them. Stride 4096 + 64 spreads them out.
- Follow-up: *SIMD transpose?* 4x4 of floats with unpack/shuffle (`_MM_TRANSPOSE4_PS`) or NEON `vtrn`/`vzip`;
  8x8 of int8 via three rounds of `vtrn` - register-level tiles inside cache-level tiles.
- Follow-up: *zero-copy alternative?* Swap strides in the tensor view (see 566) and let the consumer read strided -
  fine if the consumer is not bandwidth-sensitive, otherwise materialize once.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 2, 3}, {4, 5, 6}};
    assert((s.transpose(a) == std::vector<std::vector<int>>{{1, 4}, {2, 5}, {3, 6}}));
    std::vector<std::vector<int>> one{{7}};
    assert((s.transpose(one) == one));
    std::vector<std::vector<int>> col{{1}, {2}, {3}};
    assert((s.transpose(col) == std::vector<std::vector<int>>{{1, 2, 3}}));

    // Tiled vs naive on shapes that do not divide the tile size, with padded strides.
    const size_t shapes[][2] = {{1, 1}, {3, 5}, {16, 16}, {17, 33}, {40, 7}};
    for (auto& sh : shapes) {
        const size_t r = sh[0], c = sh[1], ss = c + 3, ds = r + 1;
        std::vector<int16_t> src(r * ss, -1), dst(c * ds, 0);
        for (size_t i = 0; i < r; ++i)
            for (size_t j = 0; j < c; ++j) src[i * ss + j] = static_cast<int16_t>(i * 100 + j);
        transpose_tiled<int16_t, 8>(src.data(), r, c, ss, dst.data(), ds);
        for (size_t j = 0; j < c; ++j)
            for (size_t i = 0; i < r; ++i) assert(dst[j * ds + i] == static_cast<int16_t>(i * 100 + j));
    }
    for (size_t n : {1u, 2u, 7u, 16u, 21u}) {
        std::vector<int32_t> m(n * n);
        for (size_t i = 0; i < n * n; ++i) m[i] = static_cast<int32_t>(i);
        transpose_square_inplace<int32_t, 4>(m.data(), n);
        for (size_t i = 0; i < n; ++i)
            for (size_t j = 0; j < n; ++j) assert(m[i * n + j] == static_cast<int32_t>(j * n + i));
    }
    puts("ok");
}
```
