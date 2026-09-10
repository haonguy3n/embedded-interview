# 733. Flood Fill

**Difficulty:** Easy · **Pattern:** Grid DFS/BFS with an explicit stack · **Link:** [LeetCode 733](https://leetcode.com/problems/flood-fill/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Starting from pixel `(sr, sc)`, repaint the whole 4-connected region of pixels that share the start pixel's
original colour with a new colour, and return the image. Example: `[[1,1,1],[1,1,0],[1,0,1]]` from `(1,1)` with
colour 2 gives `[[2,2,2],[2,2,0],[2,0,1]]` (the bottom-right 1 is not connected).

## Key insight
- Classic connected-component traversal. The recursive DFS is 6 lines but recursion depth equals the region size
  in the worst case (a snake-shaped region): 4096x4096 image -> millions of frames. On an MCU with a 2-8 KB stack,
  even a 64x64 region overflows. Use an **explicit stack**.
- **Recolour when pushing**, not when popping: each pixel then enters the stack at most once, which bounds the stack
  at H*W entries and doubles as the visited set (no extra bitmap).
- Early exit when the new colour equals the old one - otherwise "recolour = visited" never terminates.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <utility>
#include <vector>
using namespace std;

class Solution {
public:
    vector<vector<int>> floodFill(vector<vector<int>>& img, int sr, int sc, int color) {
        const int old = img[sr][sc];
        if (old == color) return img;                    // nothing to do; also prevents infinite loop
        const int H = static_cast<int>(img.size()), W = static_cast<int>(img[0].size());
        vector<pair<int, int>> st;
        st.reserve(64);
        img[sr][sc] = color;                             // mark on push
        st.emplace_back(sr, sc);
        constexpr int dy[4] = {-1, 1, 0, 0}, dx[4] = {0, 0, -1, 1};
        while (!st.empty()) {
            auto [y, x] = st.back();
            st.pop_back();
            for (int d = 0; d < 4; ++d) {
                const int ny = y + dy[d], nx = x + dx[d];
                if (ny >= 0 && ny < H && nx >= 0 && nx < W && img[ny][nx] == old) {
                    img[ny][nx] = color;
                    st.emplace_back(ny, nx);
                }
            }
        }
        return img;
    }
};
```

## Embedded variant
Flat `uint8_t` label/mask image, caller-owned stack of `uint32_t` pixel indices with fixed capacity (from a static
arena), no heap, no recursion. Reports overflow instead of crashing.

```cpp
namespace emb {
// Fills the 4-connected region containing (sy, sx). stack: caller buffer of `cap` entries.
// cap >= H*W is always sufficient (each pixel pushed at most once). Returns false on bad args or overflow
// (image is then partially filled - caller decides: bigger arena, or fall back to a scanline fill).
bool flood_fill(uint8_t* img, int H, int W, int sy, int sx, uint8_t color,
                uint32_t* stack, std::size_t cap) {
    if (H <= 0 || W <= 0 || sy < 0 || sy >= H || sx < 0 || sx >= W || cap == 0) return false;
    const uint8_t old = img[sy * W + sx];
    if (old == color) return true;
    std::size_t sp = 0;
    img[sy * W + sx] = color;
    stack[sp++] = static_cast<uint32_t>(sy * W + sx);
    while (sp > 0) {
        const uint32_t i = stack[--sp];
        const int y = static_cast<int>(i) / W, x = static_cast<int>(i) % W;
        const uint32_t nb[4] = {i - W, i + W, i - 1, i + 1};
        const bool ok[4] = {y > 0, y < H - 1, x > 0, x < W - 1};
        for (int d = 0; d < 4; ++d) {
            if (!ok[d] || img[nb[d]] != old) continue;
            if (sp == cap) return false;
            img[nb[d]] = color;
            stack[sp++] = nb[d];
        }
    }
    return true;
}
}  // namespace emb
```

## Complexity
- Time O(H*W): each pixel is recoloured once and examined from at most 4 neighbours.
- Space O(H*W) worst case for the stack (4 bytes per entry in the embedded variant), O(1) otherwise.
- DFS order jumps around memory; BFS (queue) gives a wavefront that is somewhat more local. **Scanline fill**
  (fill a whole horizontal run, push only one seed per run above/below) is both cache-friendly (sequential row
  access) and shrinks the stack to O(number of runs), typically O(H) - the embedded answer for large images.

## Pitfalls
- `old == color` early return: without it the region is never "visited" and the loop runs forever.
- Marking on pop instead of push: pixels get pushed multiple times (stack up to ~4*H*W) and the bound is gone.
- Recursion on a microcontroller: stack overflow is silent memory corruption without an MPU guard region.
- `i - W` on `uint32_t` wraps when `y == 0`; it is only safe because `ok[d]` is checked before use.
- Index type: `y * W + x` in `uint16_t` overflows at 256x256; use 32-bit indices.

## Interview angle (senior)
- **Why explicit stack?** Recursion depth = region size, unbounded by input; MCU stacks are tiny and fixed at link
  time; RTOS task stacks are even smaller. An explicit stack moves the worst case into a sized, measurable buffer
  where overflow is a return code, not a HardFault.
- Where it shows up in edge AI: connected-component labelling on segmentation masks (post-processing a U-Net output),
  blob extraction for simple detectors, region growing, and "island" counting (LC 200) - same kernel.
- *"Bound the memory tighter?"* Scanline fill (stack O(H)), or a two-pass union-find CCL (O(labels) memory,
  fully sequential raster scans - preferred on DSPs/streaming hardware).
- *"8-connectivity?"* Add the 4 diagonals; the visited-on-push invariant still holds.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
int main() {
    Solution s;
    vector<vector<int>> a{{1, 1, 1}, {1, 1, 0}, {1, 0, 1}};
    assert((s.floodFill(a, 1, 1, 2) == vector<vector<int>>{{2, 2, 2}, {2, 2, 0}, {2, 0, 1}}));
    vector<vector<int>> same{{0, 0, 0}, {0, 0, 0}};
    assert((s.floodFill(same, 0, 0, 0) == vector<vector<int>>{{0, 0, 0}, {0, 0, 0}}));
    vector<vector<int>> one{{5}};
    assert(s.floodFill(one, 0, 0, 7)[0][0] == 7);

    // snake region that would recurse ~H*W/2 deep; embedded variant with H*W stack
    constexpr int H = 64, W = 64;
    static uint8_t img[H * W];
    static uint32_t stack[H * W];
    vector<vector<int>> ref(H, vector<int>(W));
    for (int y = 0; y < H; ++y)
        for (int x = 0; x < W; ++x) {
            // walls on odd rows except one gap alternating at left/right end -> single long snake
            const bool wall = (y % 2 == 1) && !((y % 4 == 1) ? x == W - 1 : x == 0);
            img[y * W + x] = wall ? 9 : 0;
            ref[y][x] = img[y * W + x];
        }
    assert(emb::flood_fill(img, H, W, 0, 0, 3, stack, H * W));
    s.floodFill(ref, 0, 0, 3);
    for (int y = 0; y < H; ++y)
        for (int x = 0; x < W; ++x) assert(img[y * W + x] == ref[y][x]);
    assert(img[(H - 2) * W + W - 1] == 3);               // reached the far end (last open row)

    // tiny stack -> overflow reported, no crash
    uint8_t blob[16] = {};
    uint32_t tiny[1];
    assert(!emb::flood_fill(blob, 4, 4, 1, 1, 1, tiny, 1));
    uint8_t c2[4] = {1, 1, 1, 1};
    assert(emb::flood_fill(c2, 2, 2, 0, 0, 1, tiny, 1));  // old == color: no-op success
    assert(!emb::flood_fill(c2, 2, 2, 2, 0, 1, tiny, 1)); // out of bounds seed
    puts("ok");
}
```
