# 210. Course Schedule II

**Difficulty:** Medium · **Pattern:** Topological sort (Kahn) · **Link:** [LeetCode 210](https://leetcode.com/problems/course-schedule-ii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Same setup as [207](0207-course-schedule.md): `n` courses and pairs `[a, b]` meaning `b` before `a`.
Return any order in which all courses can be taken, or an empty list if a cycle makes it impossible.
Example: `n=4, [[1,0],[2,0],[3,1],[3,2]]` -> `[0,1,2,3]` (or `[0,2,1,3]`).

## Key insight
- Kahn's algorithm emits nodes exactly in a valid topological order; the dequeue sequence *is* the answer.
- If fewer than `n` nodes are emitted, there is a cycle -> return `[]`.
- The FIFO vector doubles as the output: no extra array.
- **Inference runtime view:** operators are nodes, tensors are edges; a topological order is a legal
  execution plan. The *choice* among legal orders matters: it decides which tensors are alive at the same
  time, i.e. the peak activation memory.

## Solution (C++, LeetCode signature)
```cpp
#include <vector>

class Solution {
public:
    std::vector<int> findOrder(int numCourses, std::vector<std::vector<int>>& prerequisites) {
        std::vector<std::vector<int>> adj(numCourses);
        std::vector<int> indeg(numCourses, 0);
        for (const auto& p : prerequisites) {       // [a, b]: b before a  =>  edge b -> a
            adj[p[1]].push_back(p[0]);
            ++indeg[p[0]];
        }
        std::vector<int> order;                     // doubles as the Kahn FIFO
        order.reserve(numCourses);
        for (int v = 0; v < numCourses; ++v)
            if (indeg[v] == 0) order.push_back(v);
        for (std::size_t head = 0; head < order.size(); ++head)
            for (int w : adj[order[head]])
                if (--indeg[w] == 0) order.push_back(w);
        if (static_cast<int>(order.size()) != numCourses) order.clear();   // cycle
        return order;
    }
};
```

## Embedded variant
Tiny graphs (keyword spotting, anomaly detection: 10-60 ops) fit predecessor sets in one `uint64_t`
per op. Deterministic plan + tensor lifetimes for the memory planner:
```cpp
#include <bit>
#include <cstdint>

// Embedded variant: an MCU runtime with <= 64 ops stores the graph as predecessor
// bitmasks (preds[v] has bit u set if op v consumes op u's output): 8 bytes per op.
// Kahn on bitmasks, always picking the lowest ready index, gives a deterministic
// execution plan. O(n^2) word ops, run once at init.
inline int topo_order_mask(const uint64_t* preds, int n, uint8_t* order) {
    uint64_t done = 0;
    for (int step = 0; step < n; ++step) {
        uint64_t ready = 0;
        for (int v = 0; v < n; ++v)
            if (!((done >> v) & 1u) && (preds[v] & ~done) == 0) ready |= uint64_t{1} << v;
        if (ready == 0) return step;               // remaining ops are blocked by a cycle
        const int v = std::countr_zero(ready);
        order[step] = static_cast<uint8_t>(v);
        done |= uint64_t{1} << v;
    }
    return n;
}

// Given the plan, the output tensor of op u is live during steps [pos[u], last[u]]:
// produced at its own step, freed after its last consumer. These intervals are the input
// to the memory planner (see 56. Merge Intervals).
inline void tensor_lifetimes(const uint64_t* preds, int n, const uint8_t* order,
                             uint8_t* pos, uint8_t* last) {
    for (int s = 0; s < n; ++s) pos[order[s]] = static_cast<uint8_t>(s);
    for (int u = 0; u < n; ++u) last[u] = pos[u];   // graph outputs: live only at their step
    for (int v = 0; v < n; ++v)
        for (uint64_t m = preds[v]; m; m &= m - 1) {   // iterate set bits
            const int u = std::countr_zero(m);
            if (pos[v] > last[u]) last[u] = pos[v];
        }
}
```

## Complexity
- Kahn: O(V + E) time and space.
- Bitmask variant: O(n^2) word operations (n <= 64 -> at most 4096 cheap iterations, once at init),
  memory 8 bytes per op for the graph + 3 bytes per op for plan and lifetimes.

## Pitfalls
- Returning a partial order on a cycle instead of `[]`.
- Reversed edge direction produces a reversed (invalid) order - test with an asymmetric example.
- DFS post-order must be **reversed** to get a topological order; forgetting the reversal is the #1 bug of
  the DFS approach.
- Non-determinism: with a hash-based or pointer-ordered ready set, the plan changes between builds, which
  changes memory offsets and makes bugs irreproducible. Pick a fixed tie rule (lowest index, or the
  model file order).
- `1 << v` for v >= 31 is UB on `int`; use `uint64_t{1} << v`.

## Interview angle (senior)
- **Execution order = memory footprint.** For a residual block, running the long branch first keeps the
  skip tensor alive longer. Peak memory = max over steps of the sum of sizes of live tensors; minimizing it
  over all topological orders is NP-hard in general, so runtimes use greedy heuristics (e.g. prefer the op
  that frees the most bytes) or keep the converter's order.
- **Lifetimes -> planner:** the `[pos, last]` intervals feed an offset planner (greedy by size, or interval
  coloring) that packs all activations into one arena - see [56](0056-merge-intervals.md).
- **Follow-up: in-place ops.** ReLU/Add can write into an input buffer if that input's lifetime ends at this
  op - a check that needs exactly `last[u] == pos[v]`.
- **Follow-up: multiple accelerators.** Kahn level-sets give ops that can run concurrently; combine with
  per-device queues and a dependency counter per op (the runtime version of indegree), decremented on
  completion interrupts.
- **Follow-up: lexicographically smallest order?** Replace the FIFO by a min-heap (O(E + V log V)); the
  bitmask variant already does this via `countr_zero`.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cstdio>
#include <random>

static bool valid_order(int n, const std::vector<std::vector<int>>& pre, const std::vector<int>& ord) {
    if (static_cast<int>(ord.size()) != n) return false;
    std::vector<int> pos(n, -1);
    for (int i = 0; i < n; ++i) { if (pos[ord[i]] != -1) return false; pos[ord[i]] = i; }
    for (const auto& p : pre) if (pos[p[1]] > pos[p[0]]) return false;
    return true;
}

int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 0}, {2, 0}, {3, 1}, {3, 2}};
    assert(valid_order(4, a, s.findOrder(4, a)));
    std::vector<std::vector<int>> cyc{{1, 0}, {0, 1}};
    assert(s.findOrder(2, cyc).empty());
    std::vector<std::vector<int>> none;
    assert((s.findOrder(1, none) == std::vector<int>{0}));

    std::mt19937 rng(5);
    for (int t = 0; t < 300; ++t) {               // random DAGs: edges only from lower to higher rank
        const int n = 1 + static_cast<int>(rng() % 20);
        std::vector<int> perm(n);
        for (int i = 0; i < n; ++i) perm[i] = i;
        std::shuffle(perm.begin(), perm.end(), rng);
        std::vector<std::vector<int>> pre;
        for (int k = 0; k < 2 * n; ++k) {
            int i = static_cast<int>(rng() % n), j = static_cast<int>(rng() % n);
            if (i < j) pre.push_back({perm[j], perm[i]});
        }
        assert(valid_order(n, pre, s.findOrder(n, pre)));
        if (n >= 2) {                              // add a back edge -> must detect the cycle
            pre.push_back({perm[0], perm[n - 1]});
            pre.push_back({perm[n - 1], perm[0]});
            assert(s.findOrder(n, pre).empty());
        }
    }

    // 0 input-conv, 1 dw-conv, 2 pw-conv, 3 add(0-out, 2-out) residual, 4 fc
    uint64_t preds[5] = {0, 1u << 0, 1u << 1, (1u << 0) | (1u << 2), 1u << 3};
    uint8_t order[64], pos[5], last[5];
    assert(topo_order_mask(preds, 5, order) == 5);
    for (int i = 0; i < 5; ++i) assert(order[i] == i);
    tensor_lifetimes(preds, 5, order, pos, last);
    assert(last[0] == 3);                          // skip connection keeps op0's output alive to step 3
    assert(last[1] == 2 && last[2] == 3 && last[3] == 4 && last[4] == 4);

    uint64_t cyc2[3] = {1u << 2, 1u << 0, 1u << 1};
    assert(topo_order_mask(cyc2, 3, order) == 0);
    uint64_t wide[64] = {};
    wide[63] = 1;                                  // op 63 depends on op 0; bit 63 path exercised
    assert(topo_order_mask(wide, 64, order) == 64 && order[63] == 63);
    puts("ok");
}
```
