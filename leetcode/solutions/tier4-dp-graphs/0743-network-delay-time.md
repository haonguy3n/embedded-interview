# 743. Network Delay Time

**Difficulty:** Medium · **Pattern:** Single-source shortest path (Dijkstra, binary heap) · **Link:** [LeetCode 743](https://leetcode.com/problems/network-delay-time/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
There are `n` nodes (1..n) and directed edges `(u, v, w)` meaning a signal from `u` reaches `v` after `w` time units
(w >= 0). A signal starts at node `k`. Return the time when every node has received it, or -1 if some node never does.
Example: edges `2->1 (1), 2->3 (1), 3->4 (1)`, n = 4, k = 2 -> 2.

## Key insight
- Each node receives the signal at its shortest-path distance from `k`; the answer is the **maximum** of those
  distances (the last node to hear it). Non-negative weights -> Dijkstra.
- Use `std::priority_queue` with `std::greater` (min-heap) and **lazy deletion**: push a new entry on every
  improvement and skip popped entries whose distance is stale. No decrease-key needed.
- For tiny dense graphs, the O(V^2) array version (variant) is simpler and often faster than the heap.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <climits>
#include <cstdint>
#include <functional>
#include <queue>
#include <utility>
#include <vector>

class Solution {
public:
    int networkDelayTime(std::vector<std::vector<int>>& times, int n, int k) {
        std::vector<std::vector<std::pair<int, int>>> adj(n + 1);   // 1-indexed: (to, w)
        for (const auto& e : times) adj[e[0]].push_back({e[1], e[2]});

        std::vector<int> dist(n + 1, INT_MAX);
        using Item = std::pair<int, int>;                               // (dist, node)
        std::priority_queue<Item, std::vector<Item>, std::greater<Item>> pq;
        dist[k] = 0;
        pq.push({0, k});
        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            if (d > dist[u]) continue;            // stale entry (lazy deletion)
            for (auto [v, w] : adj[u])
                if (d + w < dist[v]) {            // w >= 0, d <= ~6e6: no overflow
                    dist[v] = d + w;
                    pq.push({dist[v], v});
                }
        }
        const int worst = *std::max_element(dist.begin() + 1, dist.end());
        return worst == INT_MAX ? -1 : worst;
    }
};
```

## Embedded variant
```cpp
// Dense O(V^2) Dijkstra: no heap, no allocation, fixed-size tables. For small
// graphs (task graphs, core/bus topologies, V <= ~100) this beats the heap
// version: a linear scan over a contiguous array is branch-predictable and
// cache-resident. w[u][v] < 0 means "no edge". Node ids 0..n-1.
template <int MaxN>
int32_t dense_dijkstra(const int32_t (&w)[MaxN][MaxN], int n, int src, int32_t (&dist)[MaxN]) {
    constexpr int32_t kInf = INT32_MAX;
    bool done[MaxN] = {};
    for (int i = 0; i < n; ++i) dist[i] = kInf;
    dist[src] = 0;
    for (int iter = 0; iter < n; ++iter) {
        int u = -1;
        for (int i = 0; i < n; ++i)                   // extract-min by linear scan
            if (!done[i] && dist[i] != kInf && (u < 0 || dist[i] < dist[u])) u = i;
        if (u < 0) break;                             // remaining nodes unreachable
        done[u] = true;
        for (int v = 0; v < n; ++v)
            if (w[u][v] >= 0 && !done[v] && dist[u] + w[u][v] < dist[v]) dist[v] = dist[u] + w[u][v];
    }
    int32_t worst = 0;
    for (int i = 0; i < n; ++i) worst = std::max(worst, dist[i]);
    return worst == kInf ? -1 : worst;
}
```

## Complexity
- Heap version: O((V + E) log E) time, O(V + E) space. The heap can hold up to E entries due to lazy deletion.
- Dense version: O(V^2) time, O(V) extra; the matrix is V^2 * 4 bytes (100 nodes = 40 KB - use int16 weights or
  a CSR edge list if SRAM is tight). O(V^2) is optimal when E ~ V^2.
- `vector<vector<pair>>` adjacency is one heap allocation per node; a CSR layout (offsets + packed edges) is two
  allocations and streams edges contiguously - prefer it for anything performance-critical.

## Pitfalls
- Returning max over `dist` including index 0 when nodes are 1-indexed (the sentinel INT_MAX makes it -1 always).
- `dist[u] + w` overflow when `dist[u]` is INT_MAX - only relax from settled/finite nodes (the heap version never
  pops an INF node; the dense version guards `dist[i] != kInf`).
- Forgetting `if (d > dist[u]) continue;` - still correct, but re-expands nodes and degrades to O(E * deg).
- Negative weights break Dijkstra's invariant; use Bellman-Ford (see 787) or SPFA.
- `std::priority_queue` defaults to a **max**-heap. Using `-dist` as a trick works but hides intent.

## Interview angle (senior)
- **Task graph across cores:** a model's operator DAG with per-op latencies is the same data structure, but
  scheduling asks the dual question. A node can start only after **all** its predecessors finish, so its earliest
  start time is the *longest* path from the source (critical path), computed in O(V + E) with a topological
  order, with no Dijkstra and no heap. Network delay (first arrival = min over incoming) is Dijkstra; operator readiness
  (last arrival = max over incoming) is DAG longest path. Being crisp about min-vs-max is what the interviewer
  is checking.
- **Follow-up: multicore list scheduling.** Priority = critical-path length to the sink ("bottom level"); on
  each core-free event pick the ready op with the largest bottom level. Add transfer cost on edges when producer
  and consumer land on different cores / NPU vs CPU (like edge weights here).
- **Follow-up: all-pairs latency between V cores?** Floyd-Warshall O(V^3) on a small matrix, or V Dijkstras.
- **Heap choice:** binary heap is fine; d-ary (4-ary) heaps are more cache-friendly; with small integer weights a
  bucket queue (Dial's algorithm) is O(E + V*W) and allocation-free.
- **Real-time angle:** the heap version's memory is data-dependent (up to E entries); the dense version has a
  fixed, compile-time footprint - that is often the deciding factor on an MCU.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<std::vector<int>> t1 = {{2,1,1},{2,3,1},{3,4,1}};
    assert(s.networkDelayTime(t1, 4, 2) == 2);
    std::vector<std::vector<int>> t2 = {{1,2,1}};
    assert(s.networkDelayTime(t2, 2, 1) == 1);
    assert(s.networkDelayTime(t2, 2, 2) == -1);          // edges are directed
    std::vector<std::vector<int>> t3;
    assert(s.networkDelayTime(t3, 1, 1) == 0);           // single node
    std::vector<std::vector<int>> t4 = {{1,2,10},{1,3,1},{3,2,1}};
    assert(s.networkDelayTime(t4, 3, 1) == 2);           // indirect path is cheaper

    // Cross-check heap Dijkstra vs dense Dijkstra on random digraphs.
    constexpr int N = 12;
    std::mt19937 rng(3);
    for (int t = 0; t < 500; ++t) {
        const int n = 1 + static_cast<int>(rng() % N);
        int32_t w[N][N];
        std::vector<std::vector<int>> times;
        for (int u = 0; u < N; ++u)
            for (int v = 0; v < N; ++v) {
                w[u][v] = -1;
                if (u < n && v < n && u != v && rng() % 100 < 25) {
                    w[u][v] = static_cast<int32_t>(rng() % 101);   // 0..100, zero weights allowed
                    times.push_back({u + 1, v + 1, w[u][v]});
                }
            }
        const int src = static_cast<int>(rng() % n);
        int32_t dist[N];
        assert(dense_dijkstra<N>(w, n, src, dist) == s.networkDelayTime(times, n, src + 1));
    }
    puts("ok");
}
```
