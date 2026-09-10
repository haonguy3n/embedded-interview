# 289. Game of Life

**Difficulty:** Medium · **Pattern:** 3x3 stencil, in-place with bit-packed state · **Link:** [LeetCode 289](https://leetcode.com/problems/game-of-life/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
A grid of cells is each alive (1) or dead (0). Compute the next generation in place using Conway's rules applied
to the 8 neighbours simultaneously: a live cell survives with 2 or 3 live neighbours, a dead cell becomes alive with
exactly 3, everything else is dead. Example: `[[0,1,0],[0,1,0],[0,1,0]]` (vertical blinker) becomes
`[[0,0,0],[1,1,1],[0,0,0]]`.

## Key insight
- The update must read only the **old** state, but we overwrite in place. Each cell uses 1 bit of an int, so store
  the next state in **bit 1** while bit 0 keeps the current state. Neighbour counts read `cell & 1`.
- Second pass: `cell >>= 1` commits the new generation. Zero extra memory.
- Rule collapses to one expression: `next = (n == 3) || (alive && n == 2)`.
- Cells outside the grid count as dead (zero padding): clamp the neighbour loops to the grid.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <vector>
using namespace std;

class Solution {
public:
    void gameOfLife(vector<vector<int>>& b) {
        const int H = static_cast<int>(b.size());
        if (H == 0) return;
        const int W = static_cast<int>(b[0].size());
        for (int y = 0; y < H; ++y) {
            for (int x = 0; x < W; ++x) {
                int n = 0;
                for (int yy = max(0, y - 1); yy <= min(H - 1, y + 1); ++yy)
                    for (int xx = max(0, x - 1); xx <= min(W - 1, x + 1); ++xx)
                        n += b[yy][xx] & 1;                // bit0 = current state
                const int alive = b[y][x] & 1;
                n -= alive;                                // don't count self
                if (n == 3 || (alive && n == 2)) b[y][x] |= 2;   // bit1 = next state
            }
        }
        for (auto& row : b)
            for (int& c : row) c >>= 1;                    // commit
    }
};
```

## Embedded variant
Flat `uint8_t` grid, `idx = y*W + x`. Same bit-packing, but the interior uses a branch-free fixed 3x3 window and only
the 1-pixel border takes the clamped (slow) path - exactly how a conv kernel splits interior and halo.

```cpp
namespace emb {
inline uint8_t count_clamped(const uint8_t* g, int H, int W, int y, int x) {
    uint8_t n = 0;
    for (int yy = std::max(0, y - 1); yy <= std::min(H - 1, y + 1); ++yy)
        for (int xx = std::max(0, x - 1); xx <= std::min(W - 1, x + 1); ++xx)
            n = static_cast<uint8_t>(n + (g[yy * W + xx] & 1u));
    return static_cast<uint8_t>(n - (g[y * W + x] & 1u));
}

inline void step(uint8_t& c, uint8_t n) {
    const uint8_t alive = c & 1u;
    const uint8_t next = static_cast<uint8_t>((n == 3) | (alive & (n == 2)));  // branch-free rule
    c = static_cast<uint8_t>(c | (next << 1));
}

// In-place: bit0 = current, bit1 = next. No second buffer.
void life_step(uint8_t* g, int H, int W) {
    if (H <= 0 || W <= 0) return;
    for (int y = 0; y < H; ++y) {
        const bool edge_row = (y == 0 || y == H - 1);
        for (int x = 0; x < W; ++x) {
            uint8_t n;
            if (edge_row || x == 0 || x == W - 1) {
                n = count_clamped(g, H, W, y, x);                  // halo: zero padding
            } else {
                const uint8_t* up = g + (y - 1) * W + x;           // interior: fixed 3x3 window
                const uint8_t* md = up + W;
                const uint8_t* dn = md + W;
                n = static_cast<uint8_t>((up[-1] & 1) + (up[0] & 1) + (up[1] & 1) +
                                         (md[-1] & 1) +               (md[1] & 1) +
                                         (dn[-1] & 1) + (dn[0] & 1) + (dn[1] & 1));
            }
            step(g[y * W + x], n);
        }
    }
    for (int i = 0; i < H * W; ++i) g[i] = static_cast<uint8_t>(g[i] >> 1);
}
}  // namespace emb
```

## Complexity
- Time O(H*W) (9 reads per cell), extra space O(1).
- Memory traffic: two full passes (stencil pass + commit pass). Each input row is read 3 times; they stay hot in
  cache/SRAM because only 3 rows are live at once. The commit pass can be fused: row `y-1` has no readers left once
  row `y` is computed, so shift row `y-1` right then (one pass over memory instead of two).

## Pitfalls
- Counting `b[yy][xx]` instead of `b[yy][xx] & 1` - after cells get bit1 set, a raw sum counts them as 2 or 3.
- Counting the cell itself (subtract it, or skip `dy == dx == 0`).
- Out-of-bounds neighbour access at borders; padding semantics must be decided (zero pad here, wrap = torus variant).
- `vector<vector<int>>` rows can have different lengths in principle; LeetCode guarantees a rectangle.

## Interview angle (senior)
- **Best proxy for a conv kernel in the list.** A 3x3 neighbourhood reduction over a 2D grid is a 3x3 conv with an
  all-ones kernel (and a non-linearity instead of ReLU). Discuss: halo/border handling (zero pad, replicate,
  valid-only), interior/border loop splitting so the hot loop has no bounds checks, and data reuse across windows.
- *"Double buffer instead?"* Two buffers + pointer swap is simpler, trivially parallel (SIMD/multi-core, no RAW
  hazards) and is what you'd do for int8 activations that use all 8 bits. Cost: 2x memory. A middle ground is a
  **line buffer**: keep only the previous 2 original rows (2*W bytes), which is exactly how streaming ISPs and
  line-buffered conv accelerators work.
- *"Bit packing further?"* Store 8 or 32 cells per word and do the neighbour count with SWAR bit-sliced adders -
  a 32x throughput win; same trick as binary neural networks (XNOR + popcount).
- *"Infinite board?"* Store live cells in a hash set of coordinates; iterate only live cells and their neighbours.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>
int main() {
    Solution s;
    vector<vector<int>> blinker{{0, 1, 0}, {0, 1, 0}, {0, 1, 0}};
    s.gameOfLife(blinker);
    assert((blinker == vector<vector<int>>{{0, 0, 0}, {1, 1, 1}, {0, 0, 0}}));
    vector<vector<int>> lc{{0, 1, 0}, {0, 0, 1}, {1, 1, 1}, {0, 0, 0}};
    s.gameOfLife(lc);
    assert((lc == vector<vector<int>>{{0, 0, 0}, {1, 0, 1}, {0, 1, 1}, {0, 1, 0}}));
    vector<vector<int>> block{{1, 1}, {1, 1}};   // still life
    s.gameOfLife(block);
    assert((block == vector<vector<int>>{{1, 1}, {1, 1}}));
    vector<vector<int>> single{{1}};
    s.gameOfLife(single);
    assert(single[0][0] == 0);

    // flat variant matches LeetCode version on random boards (incl. 1xN / Nx1)
    std::mt19937 rng(7);
    for (int H = 1; H <= 7; ++H)
        for (int W = 1; W <= 7; ++W)
            for (int t = 0; t < 5; ++t) {
                vector<vector<int>> ref(H, vector<int>(W));
                vector<uint8_t> flat(H * W);
                for (int y = 0; y < H; ++y)
                    for (int x = 0; x < W; ++x) ref[y][x] = flat[y * W + x] = rng() & 1;
                for (int gen = 0; gen < 3; ++gen) {
                    s.gameOfLife(ref);
                    emb::life_step(flat.data(), H, W);
                    for (int y = 0; y < H; ++y)
                        for (int x = 0; x < W; ++x) assert(flat[y * W + x] == ref[y][x]);
                }
            }
    puts("ok");
}
```
