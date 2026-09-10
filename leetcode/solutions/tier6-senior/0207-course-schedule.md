# 207. Course Schedule

**Difficulty:** Medium · **Pattern:** Topological sort (Kahn) / cycle detection · **Link:** [LeetCode 207](https://leetcode.com/problems/course-schedule/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
There are `n` courses and a list of pairs `[a, b]` meaning course `b` must be taken before course `a`.
Decide whether every course can be completed, i.e. whether the dependency graph has no cycle.
Example: `n=2, [[1,0],[0,1]]` -> `false` (each requires the other).

## Key insight
- A directed graph can be fully ordered iff it is acyclic (a DAG).
- **Kahn's algorithm:** start from all nodes with indegree 0, pop one, "remove" its outgoing edges, and
  enqueue any node whose indegree drops to 0. If the number of processed nodes is less than `n`, the
  leftover nodes sit on (or behind) a cycle.
- Iterative, no recursion - important on an MCU with a 2-8 KB stack. The DFS alternative (white/gray/
  black coloring, a gray->gray edge is a back edge = cycle) recurses to depth n.

## Solution (C++, LeetCode signature)
```cpp
#include <vector>

class Solution {
public:
    bool canFinish(int numCourses, std::vector<std::vector<int>>& prerequisites) {
        // Edge b -> a for pair [a, b]: b must be finished before a.
        std::vector<std::vector<int>> adj(numCourses);
        std::vector<int> indeg(numCourses, 0);
        for (const auto& p : prerequisites) {
            adj[p[1]].push_back(p[0]);
            ++indeg[p[0]];
        }
        // Kahn: repeatedly take a node with no remaining prerequisites.
        std::vector<int> queue;
        queue.reserve(numCourses);
        for (int v = 0; v < numCourses; ++v)
            if (indeg[v] == 0) queue.push_back(v);
        for (std::size_t head = 0; head < queue.size(); ++head)   // vector used as a FIFO
            for (int w : adj[queue[head]])
                if (--indeg[w] == 0) queue.push_back(w);
        // Nodes on a cycle (or downstream of one) never reach indegree 0.
        return static_cast<int>(queue.size()) == numCourses;
    }
};
```

## Embedded variant
A runtime loading a model graph from flash should validate it before execution: out-of-range indices and
cycles would otherwise hang or corrupt the scheduler. CSR build + Kahn, all in caller-owned scratch:
```cpp
#include <cstdint>

// Embedded variant: validate an operator graph loaded from a model file before running it.
// No heap: the caller provides scratch arrays; adjacency is built as CSR (offsets + targets)
// with a counting pass, so the graph is two flat arrays instead of n small vectors.
struct Edge { uint16_t src, dst; };           // tensor produced by src is consumed by dst

struct DagScratch {                            // sized by the caller (static pool, arena, ...)
    uint16_t* indeg;    // n
    uint16_t* offs;     // n + 1
    uint16_t* targets;  // m
    uint16_t* queue;    // n
};

inline bool is_dag(uint16_t n, const Edge* e, uint16_t m, const DagScratch& s) {
    for (uint32_t v = 0; v <= n; ++v) s.offs[v] = 0;
    for (uint32_t v = 0; v < n; ++v) s.indeg[v] = 0;
    for (uint32_t i = 0; i < m; ++i) {
        if (e[i].src >= n || e[i].dst >= n) return false;   // reject corrupt model files
        ++s.offs[e[i].src + 1];
        ++s.indeg[e[i].dst];
    }
    for (uint32_t v = 0; v < n; ++v) s.offs[v + 1] += s.offs[v];   // prefix sum
    // Scatter: use queue[] temporarily as per-node write cursors.
    for (uint32_t v = 0; v < n; ++v) s.queue[v] = s.offs[v];
    for (uint32_t i = 0; i < m; ++i) s.targets[s.queue[e[i].src]++] = e[i].dst;

    uint32_t tail = 0;
    for (uint32_t v = 0; v < n; ++v)
        if (s.indeg[v] == 0) s.queue[tail++] = static_cast<uint16_t>(v);
    for (uint32_t head = 0; head < tail; ++head) {
        const uint16_t u = s.queue[head];
        for (uint32_t j = s.offs[u]; j < s.offs[u + 1]; ++j)
            if (--s.indeg[s.targets[j]] == 0) s.queue[tail++] = s.targets[j];
    }
    return tail == n;
}
```

## Complexity
- O(V + E) time, O(V + E) space.
- CSR layout: 2 bytes per edge + 2 bytes per node for offsets, contiguous, vs. `vector<vector<int>>` with
  a heap block (and 24-byte header) per node. For a 300-op model that is ~1 KB vs. ~10 KB + fragmentation.

## Pitfalls
- Edge direction: `[a, b]` means `b -> a`. Reversing it still gives the right cycle answer here, but it
  gives a reversed order in [210](0210-course-schedule-ii.md).
- Self-loops (`[0,0]`) and duplicate edges must be handled; Kahn does both naturally because duplicates
  increment and decrement the indegree the same number of times.
- Recursive DFS on a long chain (n = 1e5) needs 1e5 stack frames: risky on a desktop, fatal on an MCU.
- Using `std::queue<int>` (deque) allocates in chunks; a vector with a head index is simpler and flat.
- In the variant, `uint16_t` counts limit `n` and `m` to 65535 - validate the header of the model file.

## Interview angle (senior)
- **Graph validation in an inference runtime:** TFLite Micro and similar runtimes assume the flatbuffer's
  operator list is already topologically ordered; a robust loader verifies it (and rejects cycles) in
  O(V + E) once at init, never per inference.
- **Where cycles legitimately appear:** RNN/LSTM loops and control flow (`While`) - these are represented
  as subgraphs, so each subgraph is still a DAG; the cycle check runs per subgraph.
- **Follow-up: report the cycle** (for a useful error message): nodes with nonzero indegree after Kahn
  are the "stuck" set; walk predecessor links inside it (or run a DFS restricted to it) to print one cycle.
- **Follow-up: incremental?** Adding one edge `u -> v` creates a cycle iff `u` is reachable from `v`;
  one BFS, O(V + E) worst case, no full recompute.
- **Follow-up: parallel scheduling:** Kahn's "level by level" order gives ops that can run concurrently
  (same level, e.g. two branches of an Inception block on a CPU + NPU).

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>

int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 0}};
    assert(s.canFinish(2, a));
    std::vector<std::vector<int>> b{{1, 0}, {0, 1}};
    assert(!s.canFinish(2, b));
    std::vector<std::vector<int>> none;
    assert(s.canFinish(1, none));
    std::vector<std::vector<int>> self{{0, 0}};                 // self-loop is a cycle
    assert(!s.canFinish(1, self));
    std::vector<std::vector<int>> dup{{1, 0}, {1, 0}, {2, 1}};  // duplicate edges are fine
    assert(s.canFinish(3, dup));
    std::vector<std::vector<int>> tail{{1, 0}, {2, 1}, {3, 2}, {1, 3}, {5, 4}};  // cycle 1-2-3
    assert(!s.canFinish(6, tail));

    uint16_t indeg[8], offs[9], targets[16], queue[8];
    DagScratch sc{indeg, offs, targets, queue};
    // conv0 -> relu1 -> {conv2, conv3} -> add4 -> softmax5  (residual-style diamond)
    const Edge g[] = {{0, 1}, {1, 2}, {1, 3}, {2, 4}, {3, 4}, {4, 5}};
    assert(is_dag(6, g, 6, sc));
    const Edge cyc[] = {{0, 1}, {1, 2}, {2, 0}};
    assert(!is_dag(3, cyc, 3, sc));
    const Edge bad[] = {{0, 9}};
    assert(!is_dag(2, bad, 1, sc));
    assert(is_dag(0, nullptr, 0, sc));
    puts("ok");
}
```
