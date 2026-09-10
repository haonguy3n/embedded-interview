# 661. Image Smoother

**Difficulty:** Easy · **Pattern:** 3x3 box filter / stencil, in place via bit packing · **Link:** [LeetCode 661](https://leetcode.com/problems/image-smoother/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a grayscale image of values 0..255, replace each pixel by the floor of the average of itself and its
in-bounds neighbours (up to 9 pixels; fewer at edges and corners). All averages use the original values.
Example: `[[100,200],[100,200]]` becomes `[[150,150],[150,150]]` (every pixel sees all 4).

## Key insight
- It is a 3x3 box filter with "valid-count" normalisation at the borders (divide by 4 in corners, 6 on edges, 9 inside).
- **No second buffer:** pixels are <= 255 (8 bits) but stored in `int`. Keep the original in bits 0..7 and write the
  result into bits 8..15; neighbours always read `v & 0xFF`. A final pass does `v >>= 8`.
- The average of 8-bit values is itself <= 255, so it never spills past bit 15.
- Separable form: box3x3 = (1x3 horizontal sum) then (3x1 vertical sum) - 6 adds per pixel instead of 8, and the
  basis for integral-image / running-sum filters of any size.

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
    // In place: bits 0..7 = original pixel, bits 8..15 = smoothed pixel. No extra image buffer.
    vector<vector<int>> imageSmoother(vector<vector<int>>& img) {
        const int H = static_cast<int>(img.size());
        if (H == 0) return {};
        const int W = static_cast<int>(img[0].size());
        for (int y = 0; y < H; ++y) {
            for (int x = 0; x < W; ++x) {
                int sum = 0, cnt = 0;
                for (int yy = max(0, y - 1); yy <= min(H - 1, y + 1); ++yy)
                    for (int xx = max(0, x - 1); xx <= min(W - 1, x + 1); ++xx) {
                        sum += img[yy][xx] & 0xFF;          // original value only
                        ++cnt;
                    }
                img[y][x] |= (sum / cnt) << 8;
            }
        }
        for (auto& row : img)
            for (int& v : row) v >>= 8;
        return std::move(img);   // hand the same buffer back (img left empty) - no copy
    }
};
```

## Embedded variant
A real image is `uint8_t` - no spare upper bits. Use the separable filter with a **3-row ring of horizontal sums**
(3*W `uint16_t` of scratch), and replace the division with a multiply-shift reciprocal (same idea as int8
requantisation: `(acc * M) >> shift`). Because row `y+1`'s horizontal sums are captured before row `y` is written,
`dst` may equal `src`: in-place smoothing of a uint8 frame with O(W) scratch.

```cpp
namespace emb {
// floor(x / c) == (x * kRecip[c]) >> 16 for x <= 255 * c, c in {1..9} (checked exhaustively in the test)
constexpr uint32_t kRecip[10] = {0, 65536, 32768, 21846, 16384, 13108, 10923, 9363, 8192, 7282};

inline void hsum_row(const uint8_t* row, int W, uint16_t* out) {
    for (int x = 0; x < W; ++x) {
        uint16_t s = row[x];
        if (x > 0) s = static_cast<uint16_t>(s + row[x - 1]);
        if (x < W - 1) s = static_cast<uint16_t>(s + row[x + 1]);
        out[x] = s;
    }
}

// src, dst: H*W row-major (may alias). scratch: 3*W uint16_t.
void box3x3(const uint8_t* src, uint8_t* dst, int H, int W, uint16_t* scratch) {
    if (H <= 0 || W <= 0) return;
    auto slot = [&](int r) { return scratch + (r % 3) * W; };
    hsum_row(src, W, slot(0));
    if (H > 1) hsum_row(src + W, W, slot(1));
    for (int y = 0; y < H; ++y) {
        if (y + 1 < H && y >= 1) hsum_row(src + (y + 1) * W, W, slot(y + 1));  // overwrites row y-2
        const int ny = 1 + (y > 0) + (y < H - 1);
        const uint16_t* up = y > 0 ? slot(y - 1) : nullptr;
        const uint16_t* md = slot(y);
        const uint16_t* dn = y < H - 1 ? slot(y + 1) : nullptr;
        for (int x = 0; x < W; ++x) {
            uint32_t s = md[x];
            if (up) s += up[x];
            if (dn) s += dn[x];
            const int nx = 1 + (x > 0) + (x < W - 1);
            dst[y * W + x] = static_cast<uint8_t>((s * kRecip[ny * nx]) >> 16);
        }
    }
}
}  // namespace emb
```

## Complexity
- LeetCode version: O(H*W*9) time, O(1) extra space (bit-packed in place).
- Separable version: ~6 adds + 1 multiply per pixel, O(W) scratch, each source row read once from memory.
- **Integral image** (summed-area table): `S[y][x] = sum of all pixels above-left`; any box sum is 4 lookups, so a
  KxK filter is O(1) per pixel regardless of K. Cost: (H+1)(W+1) `uint32_t` - often too much SRAM on an MCU; the
  streaming alternative is running column sums over a K-row window (O(W) memory, O(1) per pixel).

## Pitfalls
- Reading `img[yy][xx]` without `& 0xFF` after neighbours have been packed - you'd average in the new value * 256.
- The trick relies on values fitting in 8 bits and the cell type having >= 16 bits; state it as a precondition.
- Border count is not always 9: corners 4, edges 6, 1xN rows 2 or 3, a 1x1 image 1.
- Reciprocal multiply is exact only in a proven range (here x <= 255*c); a larger kernel needs a new constant/shift.
- In-place with a ring buffer: computing the next row's sums before writing the current row is what makes aliasing
  safe - swap the order and you read already-smoothed pixels.

## Interview angle (senior)
- This is a depthwise 3x3 conv with all-ones weights and a border-dependent scale. Talking points: padding mode
  (valid-count normalisation vs zero pad vs replicate - models trained with zero-pad expect that exactly), separability,
  and how an int8 kernel ends with `(acc * multiplier) >> shift` instead of a divide (MCUs without a fast divider,
  or where `sdiv` is 2-12 cycles).
- *"No second buffer?"* Two answers: bit-pack when there is headroom in the storage type (LeetCode), or a line
  buffer (O(W)) when there isn't (uint8 frames). Full double-buffering costs a whole frame of SRAM.
- *"Larger blur, e.g. 15x15?"* Separable running sums or integral image: O(1) per pixel; watch accumulator width
  (15x15: 225 * 255 = 57375 still fits uint16; 17x17 = 73695 does not - use uint32).
- *"SIMD?"* Horizontal sums vectorise with shifted loads (`vext` on NEON); vertical sums are pure lane-wise adds.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>
static vector<vector<int>> ref_smooth(const vector<vector<int>>& a) {   // straightforward 2-buffer reference
    const int H = static_cast<int>(a.size()), W = static_cast<int>(a[0].size());
    vector<vector<int>> r(H, vector<int>(W));
    for (int y = 0; y < H; ++y)
        for (int x = 0; x < W; ++x) {
            int s = 0, c = 0;
            for (int dy = -1; dy <= 1; ++dy)
                for (int dx = -1; dx <= 1; ++dx)
                    if (y + dy >= 0 && y + dy < H && x + dx >= 0 && x + dx < W) { s += a[y + dy][x + dx]; ++c; }
            r[y][x] = s / c;
        }
    return r;
}
int main() {
    Solution s;
    vector<vector<int>> a{{1, 1, 1}, {1, 0, 1}, {1, 1, 1}};
    assert((s.imageSmoother(a) == vector<vector<int>>{{0, 0, 0}, {0, 0, 0}, {0, 0, 0}}));
    vector<vector<int>> b{{100, 200, 100}, {200, 50, 200}, {100, 200, 100}};
    assert((s.imageSmoother(b) == vector<vector<int>>{{137, 141, 137}, {141, 138, 141}, {137, 141, 137}}));
    vector<vector<int>> one{{255}};
    assert(s.imageSmoother(one)[0][0] == 255);

    for (uint32_t c = 1; c <= 9; ++c)                        // reciprocal table is exact in range
        for (uint32_t x = 0; x <= 255 * c; ++x) assert(((x * emb::kRecip[c]) >> 16) == x / c);

    std::mt19937 rng(1);
    for (int H = 1; H <= 6; ++H)
        for (int W = 1; W <= 6; ++W) {
            vector<vector<int>> m(H, vector<int>(W));
            vector<uint8_t> flat(H * W), out(H * W);
            for (int y = 0; y < H; ++y)
                for (int x = 0; x < W; ++x) m[y][x] = flat[y * W + x] = static_cast<uint8_t>(rng());
            const auto want = ref_smooth(m);
            vector<vector<int>> m2 = m;
            assert(s.imageSmoother(m2) == want);
            vector<uint16_t> scratch(3 * W);
            emb::box3x3(flat.data(), out.data(), H, W, scratch.data());      // out of place
            emb::box3x3(flat.data(), flat.data(), H, W, scratch.data());     // in place (aliased)
            for (int y = 0; y < H; ++y)
                for (int x = 0; x < W; ++x) {
                    assert(out[y * W + x] == want[y][x]);
                    assert(flat[y * W + x] == want[y][x]);
                }
        }
    puts("ok");
}
```
