# 200. Number of Islands

**Difficulty:** Medium · **Pattern:** Graph traversal / connected components (BFS/DFS, union-find) · **Link:** [LeetCode 200](https://leetcode.com/problems/number-of-islands/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You get a 2D grid of `'1'` (land) and `'0'` (water). Count the groups of land cells that touch horizontally or
vertically (diagonals do not connect). Example: `["110","010","001"]` has 2 islands.

## Key insight
- This is connected-component counting on a binary image. Each unvisited `'1'` seeds a flood fill that erases its
  whole component; the number of seeds is the answer.
- Use an **explicit stack** (or queue), not recursion: a 1000x1000 all-land grid would recurse ~10^6 deep and blow
  a thread stack (and on an MCU a 4 KB stack dies at a few hundred frames).
- **Mark on push, not on pop.** Then every cell enters the stack at most once, so the stack is bounded by `R*C`
  and never holds duplicates.
- Vision pipelines usually want a *label image*, not just a count: the two-pass union-find labeler (variant B)
  scans in raster order, touches only the current and previous row, and never needs a flood-fill stack.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <utility>
#include <vector>

class Solution {
public:
    int numIslands(std::vector<std::vector<char>>& grid) {
        if (grid.empty() || grid[0].empty()) return 0;
        const int R = static_cast<int>(grid.size());
        const int C = static_cast<int>(grid[0].size());
        static constexpr int dy[4] = {-1, 1, 0, 0};
        static constexpr int dx[4] = {0, 0, -1, 1};
        std::vector<std::pair<int, int>> stk;  // explicit stack: no recursion depth risk
        int count = 0;
        for (int r = 0; r < R; ++r)
            for (int c = 0; c < C; ++c) {
                if (grid[r][c] != '1') continue;
                ++count;
                grid[r][c] = '0';              // mark on PUSH so each cell enters once
                stk.push_back({r, c});
                while (!stk.empty()) {
                    auto [y, x] = stk.back();
                    stk.pop_back();
                    for (int k = 0; k < 4; ++k) {
                        const int ny = y + dy[k], nx = x + dx[k];
                        if (ny < 0 || ny >= R || nx < 0 || nx >= C || grid[ny][nx] != '1') continue;
                        grid[ny][nx] = '0';
                        stk.push_back({ny, nx});
                    }
                }
            }
        return count;
    }
};
```

## Embedded variant
(A) in-place flood fill on a flat `uint8` mask with caller-owned scratch; (B) two-pass CCL with union-find.
```cpp
// (A) Flood fill on a flat row-major uint8 mask (nonzero = foreground), in place.
// `stack` is caller scratch with capacity >= w*h: mark-on-push means every pixel
// is pushed at most once, so the bound is exact and overflow is impossible.
int count_blobs(uint8_t* mask, int w, int h, uint32_t* stack) {
    int count = 0;
    const uint32_t W = static_cast<uint32_t>(w);
    const uint32_t n = W * static_cast<uint32_t>(h);
    auto visit = [&](uint32_t j, uint32_t& top) {
        if (mask[j]) { mask[j] = 0; stack[top++] = j; }
    };
    for (uint32_t s = 0; s < n; ++s) {
        if (!mask[s]) continue;
        ++count;
        uint32_t top = 0;
        visit(s, top);
        while (top) {
            const uint32_t i = stack[--top];
            const uint32_t x = i % W;
            if (x > 0)     visit(i - 1, top);
            if (x + 1 < W) visit(i + 1, top);
            if (i >= W)    visit(i - W, top);
            if (i + W < n) visit(i + W, top);
        }
    }
    return count;
}

// (B) Two-pass connected-component labeling (4-connectivity) with union-find --
// the classic vision-pipeline form: raster order, reads only the row above,
// produces a label image. labels: w*h output (0 = background, 1..n).
// parent: scratch of max_labels+1 entries. Returns n, or -1 if out of labels.
static uint16_t uf_find(uint16_t* p, uint16_t x) {
    while (p[x] != x) { p[x] = p[p[x]]; x = p[x]; }  // path halving
    return x;
}
int label_components(const uint8_t* mask, int w, int h, uint16_t* labels,
                     uint16_t* parent, int max_labels) {
    int next = 1;
    for (int y = 0; y < h; ++y)
        for (int x = 0; x < w; ++x) {
            const int i = y * w + x;
            if (!mask[i]) { labels[i] = 0; continue; }
            const uint16_t up = y ? labels[i - w] : 0;
            const uint16_t left = x ? labels[i - 1] : 0;
            if (!up && !left) {                      // new provisional label
                if (next > max_labels) return -1;
                parent[next] = static_cast<uint16_t>(next);
                labels[i] = static_cast<uint16_t>(next++);
            } else if (up && left) {                 // record equivalence
                uint16_t a = uf_find(parent, up), b = uf_find(parent, left);
                if (a > b) std::swap(a, b);
                parent[b] = a;                       // smaller root wins => parent[l] <= l
                labels[i] = a;
            } else {
                labels[i] = up ? up : left;
            }
        }
    // Resolve + compact in one ascending sweep: parent[l] < l for non-roots, so it
    // has already been rewritten to its final compact id.
    int n = 0;
    for (int l = 1; l < next; ++l)
        parent[l] = (parent[l] == l) ? static_cast<uint16_t>(++n) : parent[parent[l]];
    for (int i = 0; i < w * h; ++i) labels[i] = parent[labels[i]];
    return n;
}
```

## Complexity
- Flood fill: O(R*C) time, each cell pushed/popped at most once; O(R*C) worst-case stack (all land, snake shape).
  DFS order jumps around; BFS order is more cache-friendly on wide rows but its queue frontier is similar in size.
- Two-pass CCL: O(R*C * alpha) time, two sequential streaming passes (ideal for DMA/line buffers), label scratch is
  `ceil(R*C/2)` in the worst case (checkerboard) for 4-connectivity. Output label image = 2 bytes/pixel.

## Pitfalls
- Recursion depth on large or snake-shaped islands (stack overflow; on bare metal it silently corrupts memory).
- Marking on pop instead of push: cells get pushed several times, the stack bound becomes 4x and the time grows.
- `x - 1` on unsigned index at column 0 wraps; check the column (`i % W`), not just the flat index, or you
  connect the end of one row to the start of the next.
- CCL: after a union, a pixel's provisional label may not be a root; always resolve through `find` in pass 2.
  `uint16_t` labels cap you at 65535 provisional labels - check the budget and fail loudly.
- 4- vs 8-connectivity changes the answer; confirm which one the downstream (e.g. blob detector) expects.

## Interview angle (senior)
- **Where it shows up:** post-processing segmentation masks (blob counting, instance extraction, bounding boxes),
  occupancy grids, defect detection. Typical follow-up: "also return area and bbox per blob" - accumulate
  per-label stats in the flood fill, or in pass 2 of CCL indexed by the compact label.
- **Memory budget question:** "320x240 mask on a 64 KB SRAM MCU?" The mask is 76.8 KB as bytes - bit-pack it
  (9.6 KB) and use CCL with a run-length encoding of each row: store runs, union runs that overlap the previous
  row's runs. Memory becomes O(runs per row) instead of O(pixels).
- **Why union-find in vision:** raster order matches how the camera/ISP streams rows; a flood fill needs random
  access to the whole frame. Union-find with path halving is near-constant per op and has no recursion.
- **Parallel/streaming:** split the image into strips per core, label independently, then union labels along the
  strip seams - the same merge step as pass 2.
- **Mutating the input:** LeetCode allows it; in a pipeline the mask may be shared/const - use a visited bitset
  (1 bit/pixel) instead.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<std::vector<char>> g1 = {{'1','1','0','0','0'},{'1','1','0','0','0'},
                                         {'0','0','1','0','0'},{'0','0','0','1','1'}};
    assert(s.numIslands(g1) == 3);
    std::vector<std::vector<char>> g2 = {{'0'}};
    assert(s.numIslands(g2) == 0);
    std::vector<std::vector<char>> g3 = {{'1','0','1'},{'0','1','0'},{'1','0','1'}};  // diagonals don't connect
    assert(s.numIslands(g3) == 5);
    std::vector<std::vector<char>> empty;
    assert(s.numIslands(empty) == 0);

    // U-shape: needs a merge in pass 2 of the labeler.
    const int W = 5, H = 3;
    uint8_t u[W * H] = {1,0,1,0,1, 1,0,1,0,1, 1,1,1,1,1};
    uint16_t lab[W * H], par[W * H / 2 + 2];
    assert(label_components(u, W, H, lab, par, W * H / 2 + 1) == 1);
    for (int i = 0; i < W * H; ++i) assert((lab[i] != 0) == (u[i] != 0));
    assert(label_components(u, W, H, lab, par, 2) == -1);    // label budget respected

    // Randomized cross-check of all three implementations.
    std::mt19937 rng(42);
    for (int t = 0; t < 300; ++t) {
        const int w = 1 + static_cast<int>(rng() % 24), h = 1 + static_cast<int>(rng() % 24);
        std::vector<uint8_t> m(w * h), m2;
        std::vector<std::vector<char>> g(h, std::vector<char>(w));
        for (int i = 0; i < w * h; ++i) {
            m[i] = (rng() % 100) < 55;
            g[i / w][i % w] = m[i] ? '1' : '0';
        }
        m2 = m;
        std::vector<uint32_t> stk(w * h);
        std::vector<uint16_t> labels(w * h), parent(w * h / 2 + 2);
        const int a = s.numIslands(g);
        const int b = label_components(m.data(), w, h, labels.data(), parent.data(), w * h / 2 + 1);
        const int c = count_blobs(m2.data(), w, h, stk.data());
        assert(a == b && b == c);
        for (int i = 0; i < w * h; ++i) assert(labels[i] <= b && (labels[i] != 0) == (m[i] != 0));
    }
    puts("ok");
}
```
