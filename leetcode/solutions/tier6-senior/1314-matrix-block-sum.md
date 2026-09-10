# 1314. Matrix Block Sum

**Difficulty:** Medium · **Pattern:** Integral image / box filter · **Link:** [LeetCode 1314](https://leetcode.com/problems/matrix-block-sum/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
For every cell `(i, j)` of an `m x n` matrix, output the sum of all cells within Chebyshev distance `k` - the
`(2k+1) x (2k+1)` square centered there, clipped to the matrix borders.
Example: `[[1,2,3],[4,5,6],[7,8,9]], k = 1` -> `[[12,21,16],[27,45,33],[24,39,28]]`.

## Key insight
- This is an unnormalized **box filter** with "valid pixels only" border handling. Naive cost is O(k^2) per pixel.
- Build the padded integral image once (see 304); each output is then 4 lookups after clamping the window corners:
  O(1) per pixel regardless of `k`.
- Alternative with less memory: the box kernel is **separable** (`ones(2k+1, 2k+1)` = column vector x row vector), so
  run a 1D sliding-window sum vertically, then horizontally. Also O(1) per pixel, and only one row of column sums is
  needed - no full-size table.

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
    std::vector<std::vector<int>> matrixBlockSum(std::vector<std::vector<int>>& mat, int k) {
        const int m = static_cast<int>(mat.size()), n = static_cast<int>(mat[0].size());
        std::vector<std::vector<int>> P(m + 1, std::vector<int>(n + 1, 0));  // max 100*100*100 = 1e6: int is fine
        for (int i = 0; i < m; ++i)
            for (int j = 0; j < n; ++j) P[i + 1][j + 1] = mat[i][j] + P[i][j + 1] + P[i + 1][j] - P[i][j];
        std::vector<std::vector<int>> out(m, std::vector<int>(n));
        for (int i = 0; i < m; ++i) {
            const int r0 = std::max(0, i - k), r1 = std::min(m, i + k + 1);  // half-open row range
            for (int j = 0; j < n; ++j) {
                const int c0 = std::max(0, j - k), c1 = std::min(n, j + k + 1);
                out[i][j] = P[r1][c1] - P[r0][c1] - P[r1][c0] + P[r0][c0];
            }
        }
        return out;
    }
};
```

## Embedded variant
Separable streaming box filter on a u8 image with flat buffers. State is one row of `uint32_t` column sums
(`W * 4` bytes) instead of an `(H+1)(W+1)` integral image. Rows are consumed in order, so it also suits a camera
that delivers the frame line by line - then keep a ring of the last 2k+2 lines, because the leaving row must still
be readable when it is subtracted (here the whole frame is in memory).
```cpp
// out[y*w + x] = sum of img over the clipped (2k+1)^2 window. colsum must hold w entries (caller-provided scratch).
inline void box_sum_separable(const uint8_t* img, size_t w, size_t h, size_t k, uint32_t* colsum, uint32_t* out) {
    for (size_t x = 0; x < w; ++x) colsum[x] = 0;
    for (size_t y = 0; y < h && y < k; ++y)  // prime: rows [0, k) (row k is added in the first iteration)
        for (size_t x = 0; x < w; ++x) colsum[x] += img[y * w + x];
    for (size_t y = 0; y < h; ++y) {
        if (y + k < h)  // row entering the vertical window
            for (size_t x = 0; x < w; ++x) colsum[x] += img[(y + k) * w + x];
        if (y >= k + 1)  // row leaving the vertical window
            for (size_t x = 0; x < w; ++x) colsum[x] -= img[(y - k - 1) * w + x];
        // Horizontal sliding window over colsum, same clip rule.
        uint32_t s = 0;
        for (size_t x = 0; x < w && x < k; ++x) s += colsum[x];
        for (size_t x = 0; x < w; ++x) {
            if (x + k < w) s += colsum[x + k];
            if (x >= k + 1) s -= colsum[x - k - 1];
            out[y * w + x] = s;
        }
    }
}
```

## Complexity
- Integral image: O(mn) build + O(1) per pixel; `(m+1)(n+1)` extra accumulators.
- Separable: about 4 adds per pixel (2 vertical, 2 horizontal), O(n) extra; sequential row access, cache friendly.
- Naive: O(mn k^2); direct separable convolution: O(mn k). Sliding sums remove the `k` factor entirely.

## Pitfalls
- Clamp the window **before** indexing the padded table: `r1 = min(m, i+k+1)` in padded coordinates, not `m - 1`.
- `k >= m` or `k >= n`: every output is the whole-matrix sum; the clamps handle it, and the separable version's
  "prime" loop must stop at `h` (`y < h && y < k`).
- Overflow: u8 images with large `k` - window sum is at most `255 * (2k+1)^2`; `uint16_t` overflows at `k >= 8`.
- Normalizing (to get a blur, not a sum) with clipped borders: divide by the *actual* window area, not `(2k+1)^2`.
- `mat[0]` access assumes a non-empty matrix (guaranteed by LeetCode constraints).

## Interview angle (senior)
- Contrast the two O(1)-per-pixel methods: integral image wins when you need **many different box sizes** from one
  table (Haar features, multi-scale), separable running sums win on **memory** (one row of state) for a single `k`.
- Follow-up: *Gaussian blur on an MCU?* Three passes of box blur approximate a Gaussian (central limit theorem) -
  each pass O(1) per pixel. True Gaussian: separable 1D kernels, O(k) per pixel.
- Follow-up: *general (non-separable) 2D conv?* O(k^2) per pixel; for CNN layers you go im2col + GEMM or Winograd;
  depthwise-separable convs (MobileNet) exist precisely to cut this cost on edge devices.
- Follow-up: *SIMD?* The vertical pass is perfectly vectorizable across `x` (independent columns); the horizontal
  running sum is a serial dependency - transpose tiles or use the integral-image form for that direction.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    assert((s.matrixBlockSum(a, 1) == std::vector<std::vector<int>>{{12, 21, 16}, {27, 45, 33}, {24, 39, 28}}));
    assert((s.matrixBlockSum(a, 2) == std::vector<std::vector<int>>(3, std::vector<int>(3, 45))));
    assert((s.matrixBlockSum(a, 0) == a));
    std::vector<std::vector<int>> one{{5}};
    assert((s.matrixBlockSum(one, 3) == std::vector<std::vector<int>>{{5}}));

    // Cross-check separable streaming version against the LeetCode solution on odd shapes and k values.
    const size_t shapes[][2] = {{1, 1}, {1, 7}, {6, 1}, {5, 9}, {8, 4}};
    for (auto& sh : shapes) {
        const size_t h = sh[0], w = sh[1];
        std::vector<uint8_t> img(h * w);
        std::vector<std::vector<int>> mat(h, std::vector<int>(w));
        for (size_t i = 0; i < h * w; ++i) {
            img[i] = static_cast<uint8_t>((i * 37 + 11) % 256);
            mat[i / w][i % w] = img[i];
        }
        for (int k = 0; k <= 10; ++k) {
            std::vector<uint32_t> col(w), out(h * w);
            box_sum_separable(img.data(), w, h, static_cast<size_t>(k), col.data(), out.data());
            auto ref = s.matrixBlockSum(mat, k);
            for (size_t i = 0; i < h * w; ++i) assert(out[i] == static_cast<uint32_t>(ref[i / w][i % w]));
        }
    }
    puts("ok");
}
```
