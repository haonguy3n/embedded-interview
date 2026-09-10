# 787. Cheapest Flights Within K Stops

**Difficulty:** Medium · **Pattern:** Hop-bounded shortest path (Bellman-Ford limited to k+1 rounds) · **Link:** [LeetCode 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given `n` cities and directed priced flights `(from, to, price)`, find the cheapest price from `src` to `dst` using
at most `k` intermediate stops (so at most `k+1` flights). Return -1 if no such route exists.
Example: flights `0->1 (100), 1->2 (100), 0->2 (500)`, k = 1 -> 200; with k = 0 -> 500.

## Key insight
- Bellman-Ford's invariant: after `r` rounds of relaxing every edge, `dist[v]` is the cheapest path using **at most
  r edges** - but only if each round reads the *previous* round's values. So run exactly `k+1` rounds and relax
  from a **snapshot** (`prev`) into `dist`.
- Without the snapshot, one round can chain `a->b->c` and silently use more edges than allowed.
- **Why plain Dijkstra fails:** Dijkstra settles each node once, at its cheapest cost. But the cheapest way to reach
  an intermediate node may burn too many stops, while a pricier way with fewer stops is the one that can still
  reach `dst`. Settling the node throws that alternative away. Fix = make the state `(node, stops)` - Dijkstra on
  the expanded graph works, as does BFS by level; Bellman-Ford with k+1 rounds is the simplest correct choice.

## Solution (C++, LeetCode signature)
```cpp
#include <climits>
#include <cstdint>
#include <cstring>
#include <utility>
#include <vector>

class Solution {
public:
    int findCheapestPrice(int n, std::vector<std::vector<int>>& flights, int src, int dst, int k) {
        std::vector<int> dist(n, INT_MAX);
        dist[src] = 0;
        // Round r relaxes every edge once using ONLY costs from round r-1, so after
        // round r, dist[v] = cheapest price using at most r edges. k stops = k+1 edges.
        for (int round = 0; round <= k; ++round) {
            std::vector<int> prev = dist;          // snapshot: stops chaining within a round
            bool changed = false;
            for (const auto& f : flights) {
                const int u = f[0], v = f[1], w = f[2];
                if (prev[u] != INT_MAX && prev[u] + w < dist[v]) {
                    dist[v] = prev[u] + w;
                    changed = true;
                }
            }
            if (!changed) break;                   // converged early
        }
        return dist[dst] == INT_MAX ? -1 : dist[dst];
    }
};
```

## Embedded variant
```cpp
// Fixed-capacity version: packed edge list (SoA-friendly 8-byte edges), two
// caller-owned int32 buffers used ping-pong. The O(n) memcpy per round replaces
// the vector copy; no heap allocation. Returns -1 if unreachable within k stops.
struct Edge { uint16_t u, v; int32_t w; };

int32_t cheapest_bounded(const Edge* edges, int m, int n, int src, int dst, int k,
                         int32_t* bufA, int32_t* bufB) {
    constexpr int32_t kInf = INT32_MAX;
    int32_t* prev = bufA;
    int32_t* cur = bufB;
    for (int i = 0; i < n; ++i) cur[i] = kInf;
    cur[src] = 0;
    for (int round = 0; round <= k; ++round) {
        std::swap(prev, cur);
        std::memcpy(cur, prev, sizeof(int32_t) * static_cast<size_t>(n));
        bool changed = false;
        for (int e = 0; e < m; ++e) {
            const int32_t pu = prev[edges[e].u];
            if (pu != kInf && pu + edges[e].w < cur[edges[e].v]) {
                cur[edges[e].v] = pu + edges[e].w;
                changed = true;
            }
        }
        if (!changed) break;
    }
    return cur[dst] == kInf ? -1 : cur[dst];
}
```

## Complexity
- O((k+1) * (E + V)) time, O(V) space (two distance arrays). E <= n^2 here, so worst case ~ 100 * 10^4 = 10^6
  relaxations - trivial.
- Each round is one sequential pass over a packed edge array: 8 bytes per edge, perfectly prefetchable, no
  pointer chasing. That streaming property is why Bellman-Ford maps well to SIMD/GPU even though its big-O is worse.

## Pitfalls
- Relaxing in place without the snapshot: answer can be cheaper than the true k-limited optimum (uses extra hops).
- Round count off by one: k stops = **k+1** edges = k+1 rounds.
- `INT_MAX + w` overflow: skip relaxation when `prev[u]` is infinite.
- Early exit is safe only when a full round changes nothing (nothing can change in later rounds either).
- Visited-set Dijkstra with a stop check (see test) returns -1 on the trap graph even though 6 is achievable.

## Interview angle (senior)
- **The general lesson:** when a constraint (stops, energy, memory budget) is part of feasibility, it must be part
  of the **state**. Shortest path over `(node, resource_used)` is the standard answer; here `(node, hops)`.
- **Follow-up: Dijkstra variant that is correct?** Push `(cost, node, stops)`, keep `best_stops[node]`, and only
  expand a popped entry if it uses fewer stops than any previously expanded entry of that node. Complexity
  O(E*k log(E*k)); faster in practice on sparse graphs.
- **Embedded-AI mapping:** "cheapest execution of a model pipeline with at most k device hand-offs (CPU <-> NPU <->
  DSP)" - each hand-off costs a copy/sync, cost = latency or energy; bounded-hop shortest path is the exact model.
  Same for routing a packet in a mesh network with a TTL.
- **Negative weights:** Bellman-Ford handles them (Dijkstra does not); a still-improving round n signals a negative
  cycle - with the hop bound the answer is still well defined.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

// Textbook Dijkstra on cost with a visited set, pruning paths over k stops.
// Kept only to demonstrate that it is WRONG for this problem.
int naive_dijkstra(int n, const std::vector<std::vector<int>>& fl, int src, int dst, int k) {
    std::vector<int> dist(n, INT_MAX), stops(n, 0);
    std::vector<bool> done(n, false);
    dist[src] = 0;
    for (int it = 0; it < n; ++it) {
        int u = -1;
        for (int i = 0; i < n; ++i)
            if (!done[i] && dist[i] != INT_MAX && (u < 0 || dist[i] < dist[u])) u = i;
        if (u < 0) break;
        done[u] = true;
        for (const auto& f : fl) {
            const int s = (u == src) ? 0 : stops[u] + 1;     // stops on the path to f[1]
            if (f[0] == u && !done[f[1]] && s <= k && dist[u] + f[2] < dist[f[1]]) {
                dist[f[1]] = dist[u] + f[2];
                stops[f[1]] = s;
            }
        }
    }
    return dist[dst] == INT_MAX ? -1 : dist[dst];
}

int main() {
    Solution s;
    std::vector<std::vector<int>> f1 = {{0,1,100},{1,2,100},{2,0,100},{1,3,600},{2,3,200}};
    assert(s.findCheapestPrice(4, f1, 0, 3, 1) == 700);
    std::vector<std::vector<int>> f2 = {{0,1,100},{1,2,100},{0,2,500}};
    assert(s.findCheapestPrice(3, f2, 0, 2, 1) == 200);
    assert(s.findCheapestPrice(3, f2, 0, 2, 0) == 500);
    std::vector<std::vector<int>> f3 = {{0,1,5}};
    assert(s.findCheapestPrice(3, f3, 0, 2, 5) == -1);

    // Why plain Dijkstra fails: the cheap route to node 2 uses up the stop budget,
    // and marking 2 "done" discards the pricier-but-shorter route 0->2->3.
    std::vector<std::vector<int>> trap = {{0,1,1},{1,2,1},{0,2,5},{2,3,1}};
    assert(s.findCheapestPrice(4, trap, 0, 3, 1) == 6);
    assert(naive_dijkstra(4, trap, 0, 3, 1) == -1);          // wrong answer

    // Cross-check the fixed-buffer version against the LeetCode one.
    std::mt19937 rng(11);
    for (int t = 0; t < 500; ++t) {
        const int n = 2 + static_cast<int>(rng() % 10);
        std::vector<std::vector<int>> fl;
        std::vector<Edge> edges;
        for (int u = 0; u < n; ++u)
            for (int v = 0; v < n; ++v)
                if (u != v && rng() % 100 < 30) {
                    const int w = 1 + static_cast<int>(rng() % 50);
                    fl.push_back({u, v, w});
                    edges.push_back({static_cast<uint16_t>(u), static_cast<uint16_t>(v), w});
                }
        const int src = static_cast<int>(rng() % n), dst = static_cast<int>(rng() % n);
        const int k = static_cast<int>(rng() % n);
        std::vector<int32_t> a(n), b(n);
        assert(cheapest_bounded(edges.data(), static_cast<int>(edges.size()), n, src, dst, k,
                                a.data(), b.data()) == s.findCheapestPrice(n, fl, src, dst, k));
    }
    puts("ok");
}
```
