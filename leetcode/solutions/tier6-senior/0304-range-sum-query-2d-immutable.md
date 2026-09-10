# 304. Range Sum Query 2D - Immutable

**Difficulty:** Medium · **Pattern:** 2D prefix sums / integral image · **Link:** [LeetCode 304](https://leetcode.com/problems/range-sum-query-2d-immutable/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Preprocess a fixed integer matrix so that any query "sum of the axis-aligned rectangle with corners `(r1, c1)` and
`(r2, c2)`, inclusive" answers in O(1). Many queries follow one construction.
Example: for `[[1,2],[3,4]]`, the rectangle `(0,0)-(1,1)` sums to 10 and `(1,0)-(1,1)` to 7.

## Key insight
- Build `P[i][j]` = sum of all cells above-left of `(i, j)`, exclusive: this is the **integral image** (summed-area
  table) used by Viola-Jones face detection and box filters.
- Pad to `(H+1) x (W+1)` with a zero row and column so the recurrence and the query have no `if` for borders:
  `P[i+1][j+1] = a[i][j] + P[i][j+1] + P[i+1][j] - P[i][j]`.
- Query by inclusion-exclusion over four corners:
  `S = P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]`.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class NumMatrix {
    size_t w1_ = 1;              // W + 1 (row stride of the padded table)
    std::vector<int64_t> p_;     // flat (H+1) x (W+1); 64-bit: an int32 table overflows on large inputs
public:
    explicit NumMatrix(std::vector<std::vector<int>>& m) {
        const size_t h = m.size(), w = h ? m[0].size() : 0;
        w1_ = w + 1;
        p_.assign((h + 1) * w1_, 0);
        for (size_t i = 0; i < h; ++i) {
            int64_t row = 0;  // running row sum: one add per cell instead of three
            for (size_t j = 0; j < w; ++j) {
                row += m[i][j];
                p_[(i + 1) * w1_ + (j + 1)] = p_[i * w1_ + (j + 1)] + row;
            }
        }
    }
    int sumRegion(int r1, int c1, int r2, int c2) {
        auto P = [&](int i, int j) { return p_[static_cast<size_t>(i) * w1_ + static_cast<size_t>(j)]; };
        return static_cast<int>(P(r2 + 1, c2 + 1) - P(r1, c2 + 1) - P(r2 + 1, c1) + P(r1, c1));
    }
};
```

## Embedded variant
Integral image of an 8-bit grayscale frame from a camera, flat buffers, caller-provided storage (no heap). Bit-width
budget: the largest entry is `255 * H * W`. For 640x480 that is 7.8e7 - fits `uint32_t` (max 4.29e9) up to about
16.8 M pixels, but **not** `int16` and a squared-image table (for variance) needs 64-bit. Unsigned wrap is also fine
for queries: if every *rectangle sum* fits in 32 bits, modular inclusion-exclusion gives the exact answer even when
the table entries themselves wrapped.
```cpp
// out must hold (h + 1) * (w + 1) entries. stride = bytes per image row (>= w, for padded camera lines).
inline void integral_u8(const uint8_t* img, size_t w, size_t h, size_t stride, uint32_t* out) {
    const size_t w1 = w + 1;
    for (size_t j = 0; j < w1; ++j) out[j] = 0;  // top padding row
    for (size_t i = 0; i < h; ++i) {
        const uint8_t* src = img + i * stride;
        uint32_t* prev = out + i * w1;
        uint32_t* cur = out + (i + 1) * w1;
        cur[0] = 0;  // left padding column
        uint32_t row = 0;
        for (size_t j = 0; j < w; ++j) {
            row += src[j];
            cur[j + 1] = prev[j + 1] + row;  // wraps mod 2^32 on huge images - still exact for queries
        }
    }
}

// Sum over [x0, x1) x [y0, y1) (half-open).
inline uint32_t box_sum(const uint32_t* ii, size_t w, size_t x0, size_t y0, size_t x1, size_t y1) {
    const size_t w1 = w + 1;
    return ii[y1 * w1 + x1] - ii[y0 * w1 + x1] - ii[y1 * w1 + x0] + ii[y0 * w1 + x0];
}
```

## Complexity
- Build: O(HW) time, one sequential pass reading the input once and the previous table row once.
- Query: O(1), four loads (two cache lines when the rectangle is tall: rows `r1` and `r2+1`).
- Memory: `(H+1)(W+1)` accumulators - 4x the size of a u8 image with `uint32_t`, 8x with `int64_t`. On an MCU with a
  QVGA frame (320x240) that is 309 KB in `uint32_t` - often more than all SRAM. Alternatives: compute only the rows
  you need in a rolling band, or use `uint16_t` tiles with a per-tile base.

## Pitfalls
- Off-by-one: with the padded table, the query uses `r2 + 1` / `c2 + 1` and `r1` / `c1` - no `-1` indices anywhere.
- Empty matrix (`m.size() == 0`) or empty rows: guard `m[0]` access.
- `int` table: LeetCode bounds (|v| <= 1e4, 200x200) peak at 4e8 and fit `int32` with only ~5x headroom; real
  images and tensors do not. Use 64-bit, or reason about modular unsigned as above.
- Signed values plus modular trick: works with `uint32_t` / `uint64_t` storage too, as long as you convert the final
  result back to signed, but signed `int` overflow in the table is UB.

## Interview angle (senior)
- Integral images make any box-filter or Haar-feature evaluation O(1) regardless of box size - the basis of
  Viola-Jones, fast local-mean thresholding, and box-blur approximations of Gaussian blur.
- Follow-up: *bit width?* Walk through `255 * W * H`, the wrap argument, and the squared table (`255^2 * W * H`
  needs 64-bit for any real frame) used for local variance / normalized cross-correlation.
- Follow-up: *mutable matrix (LeetCode 308)?* 2D Fenwick tree: O(log H log W) update and query.
- Follow-up: *precision if float?* Large prefix sums minus large prefix sums lose precision (catastrophic
  cancellation); integer tables are exact - another reason to keep this in fixed point.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    std::vector<std::vector<int>> m{
        {3, 0, 1, 4, 2}, {5, 6, 3, 2, 1}, {1, 2, 0, 1, 5}, {4, 1, 0, 1, 7}, {1, 0, 3, 0, 5}};
    NumMatrix nm(m);
    assert(nm.sumRegion(2, 1, 4, 3) == 8);
    assert(nm.sumRegion(1, 1, 2, 2) == 11);
    assert(nm.sumRegion(1, 2, 2, 4) == 12);
    assert(nm.sumRegion(0, 0, 0, 0) == 3 && nm.sumRegion(4, 4, 4, 4) == 5);
    std::vector<std::vector<int>> neg{{-100000, 100000}, {-5, 7}};
    NumMatrix nn(neg);
    assert(nn.sumRegion(0, 0, 1, 1) == 2 && nn.sumRegion(0, 0, 1, 0) == -100005);
    std::vector<std::vector<int>> empty;
    NumMatrix ne(empty);  // must not crash

    const size_t w = 7, h = 5, stride = 8;  // padded rows
    uint8_t img[h * stride];
    for (size_t i = 0; i < h; ++i)
        for (size_t j = 0; j < stride; ++j) img[i * stride + j] = static_cast<uint8_t>(j < w ? 200 + i + j : 0xEE);
    uint32_t ii[(h + 1) * (w + 1)];
    integral_u8(img, w, h, stride, ii);
    for (size_t y0 = 0; y0 <= h; ++y0)
        for (size_t y1 = y0; y1 <= h; ++y1)
            for (size_t x0 = 0; x0 <= w; ++x0)
                for (size_t x1 = x0; x1 <= w; ++x1) {
                    uint32_t ref = 0;
                    for (size_t y = y0; y < y1; ++y)
                        for (size_t x = x0; x < x1; ++x) ref += img[y * stride + x];
                    assert(box_sum(ii, w, x0, y0, x1, y1) == ref);
                }
    puts("ok");
}
```
