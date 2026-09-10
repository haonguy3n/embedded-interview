# 994. Rotting Oranges

**Difficulty:** Medium · **Pattern:** Multi-source BFS (level-synchronous) / distance transform · **Link:** [LeetCode 994](https://leetcode.com/problems/rotting-oranges/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
A grid holds empty cells (0), fresh fruit (1) and rotten fruit (2). Every minute, rot spreads from each rotten cell
to its 4 neighbours that hold fresh fruit. Return the minutes until nothing fresh remains, or -1 if some fresh cell
can never be reached. Example: `[[2,1,1],[1,1,0],[0,1,1]]` -> 4.

## Key insight
- Put **all** rotten cells in the queue at time 0 (a virtual super-source connected to each of them). BFS then
  computes, for every cell, the distance to the *nearest* source - that is exactly a distance transform.
- Answer = max distance over fresh cells; -1 if any fresh cell is never reached.
- Processing whole levels (frontier/next swap) makes "one level = one minute" explicit and avoids storing a time
  per cell. Counting `fresh` down lets you stop early and detect unreachable cells without a final scan.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstdint>
#include <utility>
#include <vector>

class Solution {
public:
    int orangesRotting(std::vector<std::vector<int>>& grid) {
        const int R = static_cast<int>(grid.size());
        const int C = static_cast<int>(grid[0].size());
        std::vector<std::pair<int, int>> frontier, next;
        int fresh = 0;
        for (int r = 0; r < R; ++r)
            for (int c = 0; c < C; ++c) {
                if (grid[r][c] == 2) frontier.push_back({r, c});   // ALL sources at t = 0
                else if (grid[r][c] == 1) ++fresh;
            }
        static constexpr int dy[4] = {-1, 1, 0, 0};
        static constexpr int dx[4] = {0, 0, -1, 1};
        int minutes = 0;
        while (fresh > 0 && !frontier.empty()) {       // one iteration = one BFS level = one minute
            next.clear();
            for (auto [y, x] : frontier)
                for (int k = 0; k < 4; ++k) {
                    const int ny = y + dy[k], nx = x + dx[k];
                    if (ny < 0 || ny >= R || nx < 0 || nx >= C || grid[ny][nx] != 1) continue;
                    grid[ny][nx] = 2;                  // mark when enqueued
                    --fresh;
                    next.push_back({ny, nx});
                }
            frontier.swap(next);
            ++minutes;
        }
        return fresh == 0 ? minutes : -1;
    }
};
```

## Embedded variant
The same algorithm as a reusable image op: flat mask, caller scratch, no allocation, produces the full distance map.
```cpp
// Multi-source BFS distance transform on a flat mask (4-connected, city-block
// metric through passable cells). cells: 0 = blocked, 1 = passable, 2 = source.
// dist: w*h output, -1 = unreachable/blocked. queue: scratch, capacity w*h --
// every cell is enqueued at most once, so a linear array suffices (no ring).
// Returns the max distance over passable cells, or -1 if any is unreachable.
int bfs_distance(const uint8_t* cells, int w, int h, int16_t* dist, uint32_t* queue) {
    const uint32_t W = static_cast<uint32_t>(w);
    const uint32_t n = W * static_cast<uint32_t>(h);
    uint32_t head = 0, tail = 0;
    for (uint32_t i = 0; i < n; ++i) {
        dist[i] = -1;
        if (cells[i] == 2) { dist[i] = 0; queue[tail++] = i; }
    }
    while (head < tail) {                   // FIFO order => distances pop in nondecreasing order
        const uint32_t i = queue[head++];
        const int16_t d = static_cast<int16_t>(dist[i] + 1);
        const uint32_t x = i % W;
        auto relax = [&](uint32_t j) {
            if (cells[j] == 1 && dist[j] < 0) { dist[j] = d; queue[tail++] = j; }
        };
        if (x > 0)     relax(i - 1);
        if (x + 1 < W) relax(i + 1);
        if (i >= W)    relax(i - W);
        if (i + W < n) relax(i + W);
    }
    int worst = 0;
    for (uint32_t i = 0; i < n; ++i) {
        if (cells[i] == 1 && dist[i] < 0) return -1;
        worst = std::max<int>(worst, dist[i]);
    }
    return worst;
}
```

## Complexity
- O(R*C) time, O(R*C) worst-case queue. Each cell is enqueued at most once because it is marked on enqueue.
- Memory traffic: the flat FIFO is a sequential write stream and a sequential read stream; neighbour lookups hit
  the current row and +/-1 row, so three rows in cache keep it fast. int16 distances = 2 bytes/pixel.

## Pitfalls
- Running a separate BFS from each rotten cell: O((R*C)^2) and gives wrong "time" semantics unless you take mins.
- Off-by-one on minutes: incrementing after the last level that produced nothing returns one too many - loop only
  while `fresh > 0` (or subtract one at the end).
- No fresh fruit at start -> 0, even if there are no rotten cells. Fresh fruit with no source -> -1.
- Marking on dequeue instead of enqueue lets a cell be queued by several neighbours (queue overflows its bound).
- `int16_t` distances overflow past 32767 steps - fine for images up to 32k in the long dimension, check otherwise.

## Interview angle (senior)
- **Distance transform:** the same code gives distance-to-nearest-obstacle maps (robot navigation cost maps),
  "grow/shrink the mask by k pixels" (morphological dilation = threshold dist <= k), and seeds for watershed.
- **Follow-up: Euclidean instead of city-block?** BFS gives L1 (4-conn) or chessboard (8-conn). For true EDT use
  the two-pass separable algorithm (Felzenszwalb/Huttenlocher, O(N) with lower envelopes), or the classic
  two-pass chamfer 3-4 approximation - both are raster-order and streamable, unlike BFS.
- **Follow-up: two-pass chamfer vs BFS on an MCU?** Chamfer needs no queue at all (forward pass then backward
  pass, each reading already-computed neighbours) - O(1) extra memory, perfectly sequential. BFS needs an O(N)
  queue but handles obstacles/geodesic distance naturally.
- **Weighted costs (terrain)?** BFS no longer works - use Dijkstra, or 0-1 BFS with a deque when weights are 0/1.
- **Parallel:** level-synchronous BFS parallelizes per frontier (one level per barrier); the frontier-swap form in
  the solution is the one that maps onto GPU/NPU-style bulk steps.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<std::vector<int>> a = {{2,1,1},{1,1,0},{0,1,1}};
    assert(s.orangesRotting(a) == 4);
    std::vector<std::vector<int>> b = {{2,1,1},{0,1,1},{1,0,1}};
    assert(s.orangesRotting(b) == -1);                 // bottom-left is isolated
    std::vector<std::vector<int>> c = {{0,2}};
    assert(s.orangesRotting(c) == 0);                  // no fresh fruit at all
    std::vector<std::vector<int>> d = {{1}};
    assert(s.orangesRotting(d) == -1);                 // fresh but no source
    std::vector<std::vector<int>> e = {{2,1,1,1,2}};
    assert(s.orangesRotting(e) == 2);                  // two sources meet in the middle

    // Distance transform agrees with the LeetCode answer on random grids.
    std::mt19937 rng(7);
    for (int t = 0; t < 300; ++t) {
        const int w = 1 + static_cast<int>(rng() % 20), h = 1 + static_cast<int>(rng() % 20);
        std::vector<uint8_t> cells(w * h);
        std::vector<std::vector<int>> g(h, std::vector<int>(w));
        for (int i = 0; i < w * h; ++i) {
            const unsigned r = rng() % 100;
            cells[i] = r < 20 ? 0 : (r < 25 ? 2 : 1);
            g[i / w][i % w] = cells[i];
        }
        std::vector<int16_t> dist(w * h);
        std::vector<uint32_t> q(w * h);
        assert(bfs_distance(cells.data(), w, h, dist.data(), q.data()) == s.orangesRotting(g));
    }
    // Single source in a corner of an open 4x3 field: city-block distance.
    std::vector<uint8_t> f(12, 1);
    f[0] = 2;
    std::vector<int16_t> dist(12);
    std::vector<uint32_t> q(12);
    assert(bfs_distance(f.data(), 4, 3, dist.data(), q.data()) == 5);
    assert(dist[11] == 5 && dist[5] == 2);
    puts("ok");
}
```
