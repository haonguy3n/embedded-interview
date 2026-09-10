# 73. Set Matrix Zeroes

**Difficulty:** Medium · **Pattern:** In-place markers (reuse first row/column as flag storage) · **Link:** [LeetCode 73](https://leetcode.com/problems/set-matrix-zeroes/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Whenever a cell of an m x n matrix is 0, its entire row and entire column must become 0. Do it in place, ideally
with constant extra memory. Example: `[[1,1,1],[1,0,1],[1,1,1]]` becomes `[[1,0,1],[0,0,0],[1,0,1]]`.

## Key insight
- Naive: two flag arrays `rowZero[m]`, `colZero[n]` - O(m+n) extra.
- O(1): **store those flags in the matrix itself** - row 0 holds the column flags, column 0 holds the row flags.
  Cell `(0,0)` would be shared by both, so keep one extra boolean for "column 0 must be zeroed" (or for row 0).
- Order matters: (1) record whether col 0 had a zero, (2) scan and write markers, (3) zero the interior from the
  markers, (4) finally zero row 0 and col 0 themselves - they were read in step 3, so they go last.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <vector>
using namespace std;

class Solution {
public:
    void setZeroes(vector<vector<int>>& a) {
        const int m = static_cast<int>(a.size());
        if (m == 0) return;
        const int n = static_cast<int>(a[0].size());
        bool col0 = false;                                // does column 0 need zeroing?
        for (int i = 0; i < m; ++i) {
            if (a[i][0] == 0) col0 = true;
            for (int j = 1; j < n; ++j)
                if (a[i][j] == 0) a[i][0] = a[0][j] = 0;  // row flag, column flag
        }
        for (int i = m - 1; i >= 0; --i) {                // bottom-up: row 0 (the column flags) is consumed last
            for (int j = n - 1; j >= 1; --j)
                if (a[i][0] == 0 || a[0][j] == 0) a[i][j] = 0;
            if (col0) a[i][0] = 0;
        }
    }
};
```

## Embedded variant
Flat row-major buffer. Here the flags are packed into a **bitmap on the stack** instead: `(H + W) / 8` bytes is
tiny, it keeps the data pass branch-light and read-only until the write pass, and it does not depend on the
element type being able to represent a sentinel. For a 256x256 int8 tensor that is 64 bytes.

```cpp
#include <array>
// Up to 1024 rows/cols. Two passes: detect (read-only, sequential), then zero (write, sequential).
template <typename T>
bool set_zeroes_flat(T* a, std::size_t H, std::size_t W) {
    constexpr std::size_t kMax = 1024;
    if (H > kMax || W > kMax) return false;                  // caller must tile
    std::array<uint32_t, kMax / 32> row{}, col{};            // 256 bytes total
    for (std::size_t y = 0; y < H; ++y)
        for (std::size_t x = 0; x < W; ++x)
            if (a[y * W + x] == T{0}) {
                row[y >> 5] |= 1u << (y & 31);
                col[x >> 5] |= 1u << (x & 31);
            }
    for (std::size_t y = 0; y < H; ++y) {
        T* r = a + y * W;
        if (row[y >> 5] >> (y & 31) & 1u) {                  // whole row: a memset-style fill
            for (std::size_t x = 0; x < W; ++x) r[x] = T{0};
            continue;
        }
        for (std::size_t x = 0; x < W; ++x)
            if (col[x >> 5] >> (x & 31) & 1u) r[x] = T{0};
    }
    return true;
}
```

## Complexity
- Time O(m*n): two full passes. Extra space O(1) (in-matrix flags) or O((m+n)/8) bytes (bitmap).
- Both passes are row-major sequential - good cache/DMA behaviour. Avoid the tempting "on zero, immediately walk
  its column" approach: that is O(mn(m+n)) and every column walk is a strided access.

## Pitfalls
- Zeroing eagerly while scanning: newly written zeros get treated as original zeros and wipe the matrix.
- Cell `(0,0)` is shared by row-flag and column-flag storage - needs the extra `col0` boolean.
- Processing row 0 / column 0 before the interior destroys the flags you still need; hence bottom-up / flags last.
- Floating point: `-0.0 == 0.0` is true and NaN compares unequal to everything; define "zero" explicitly.

## Interview angle (senior)
- **Reusing the data as its own scratch space** is the core embedded move: when you have no heap and SRAM is
  budgeted to the byte, ask "which part of the input is redundant once I've read it?" (same idea as LC 41 / in-place
  bit packing in Game of Life).
- The honest senior answer is that the O(1) trick is not always better: it mutates the input mid-algorithm (not
  restartable, not safe if another core/DMA reads the buffer), while a 64-256 byte bitmap is often free.
- *"Where does this pattern appear?"* Structured pruning - zeroing whole rows/columns of a weight matrix
  (channel/filter pruning) from a mask; masking attention rows/columns; invalidating tensor tiles.
- *"Parallelize?"* Detection pass is a reduction (OR of per-thread bitmaps), write pass is embarrassingly parallel.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>
static void ref_zero(vector<vector<int>>& a) {
    const size_t m = a.size(), n = a[0].size();
    vector<bool> r(m), c(n);
    for (size_t i = 0; i < m; ++i)
        for (size_t j = 0; j < n; ++j)
            if (a[i][j] == 0) r[i] = c[j] = true;
    for (size_t i = 0; i < m; ++i)
        for (size_t j = 0; j < n; ++j)
            if (r[i] || c[j]) a[i][j] = 0;
}
int main() {
    Solution s;
    vector<vector<int>> a{{1, 1, 1}, {1, 0, 1}, {1, 1, 1}};
    s.setZeroes(a);
    assert((a == vector<vector<int>>{{1, 0, 1}, {0, 0, 0}, {1, 0, 1}}));
    vector<vector<int>> b{{0, 1, 2, 0}, {3, 4, 5, 2}, {1, 3, 1, 5}};
    s.setZeroes(b);
    assert((b == vector<vector<int>>{{0, 0, 0, 0}, {0, 4, 5, 0}, {0, 3, 1, 0}}));
    vector<vector<int>> one{{0}};
    s.setZeroes(one);
    assert(one[0][0] == 0);

    std::mt19937 rng(3);
    for (int m = 1; m <= 7; ++m)
        for (int n = 1; n <= 7; ++n)
            for (int t = 0; t < 10; ++t) {
                vector<vector<int>> x(m, vector<int>(n));
                vector<int8_t> flat(m * n);
                for (int i = 0; i < m; ++i)
                    for (int j = 0; j < n; ++j) x[i][j] = flat[i * n + j] = static_cast<int8_t>(rng() % 5);
                vector<vector<int>> want = x;
                ref_zero(want);
                s.setZeroes(x);
                assert(x == want);
                assert(set_zeroes_flat(flat.data(), m, n));
                for (int i = 0; i < m; ++i)
                    for (int j = 0; j < n; ++j) assert(flat[i * n + j] == want[i][j]);
            }
    assert(!set_zeroes_flat(static_cast<int*>(nullptr), 2000, 1));
    puts("ok");
}
```
