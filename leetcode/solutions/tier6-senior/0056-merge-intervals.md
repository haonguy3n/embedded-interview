# 56. Merge Intervals

**Difficulty:** Medium · **Pattern:** Sort + sweep (intervals) · **Link:** [LeetCode 56](https://leetcode.com/problems/merge-intervals/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a list of closed intervals `[start, end]`, combine every group of overlapping (or touching)
intervals into one and return the resulting disjoint intervals.
Example: `[[1,3],[2,6],[8,10]]` -> `[[1,6],[8,10]]`.

## Key insight
- Sort by start. Then an interval overlaps the merged set only through the *last* merged interval, so one
  linear sweep suffices: extend the last one if `start <= last.end`, else start a new one.
- The extension must use `max(last.end, cur.end)` because a later-starting interval can be contained in an
  earlier one.
- Two closed intervals overlap iff `a.start <= b.end && b.start <= a.end` - the predicate every memory
  planner, lock-free scheduler, and DMA overlap check uses.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    std::vector<std::vector<int>> merge(std::vector<std::vector<int>>& intervals) {
        std::sort(intervals.begin(), intervals.end(),
                  [](const auto& a, const auto& b) { return a[0] < b[0]; });
        std::vector<std::vector<int>> out;
        for (const auto& iv : intervals) {
            // Closed intervals: [1,4] and [4,5] touch, so they merge (<=, not <).
            if (!out.empty() && iv[0] <= out.back()[1])
                out.back()[1] = std::max(out.back()[1], iv[1]);
            else
                out.push_back(iv);
        }
        return out;
    }
};
```

## Embedded variant
In an inference runtime each activation tensor has a lifetime `[producing op, last consuming op]` (from
the topological order, see [210](0210-course-schedule-ii.md)). Tensors whose intervals do not overlap can
share memory. Greedy-by-size first-fit packs them into one static arena:
```cpp
#include <cstddef>
#include <cstdint>

// Embedded variant: tensor lifetime intervals -> arena offsets (greedy-by-size planner, the
// scheme used by TFLite Micro's GreedyMemoryPlanner). Two tensors may share bytes only if
// their lifetimes [first, last] (execution steps, closed) do NOT overlap.
struct TensorLife {
    uint16_t first, last;   // producing step, last consuming step
    uint32_t bytes;
    uint32_t offset;        // output
};

constexpr std::size_t kMaxTensors = 64;

inline bool overlaps(const TensorLife& a, const TensorLife& b) {
    return a.first <= b.last && b.first <= a.last;
}

// Returns the arena size needed. O(n^2) with fixed stack scratch; n is small (tens of tensors).
inline uint32_t plan_arena(TensorLife* t, std::size_t n) {
    if (n > kMaxTensors) return 0;
    uint8_t order[kMaxTensors];
    for (std::size_t i = 0; i < n; ++i) order[i] = static_cast<uint8_t>(i);
    // Place big tensors first (insertion sort: n is tiny, no allocation, stable).
    for (std::size_t i = 1; i < n; ++i)
        for (std::size_t j = i; j > 0 && t[order[j]].bytes > t[order[j - 1]].bytes; --j)
            std::swap(order[j], order[j - 1]);

    uint32_t arena = 0;
    uint8_t live[kMaxTensors];                   // placed tensors that overlap in time, by offset
    for (std::size_t p = 0; p < n; ++p) {
        TensorLife& cur = t[order[p]];
        std::size_t k = 0;
        for (std::size_t q = 0; q < p; ++q) {    // insertion-sorted by offset
            const uint8_t o = order[q];
            if (!overlaps(cur, t[o])) continue;
            std::size_t j = k++;
            while (j > 0 && t[live[j - 1]].offset > t[o].offset) { live[j] = live[j - 1]; --j; }
            live[j] = o;
        }
        // First fit: lowest gap between time-conflicting blocks that holds cur.bytes.
        uint32_t off = 0;
        for (std::size_t j = 0; j < k; ++j) {
            const TensorLife& b = t[live[j]];
            if (b.offset >= off + cur.bytes) break;                 // gap before b is big enough
            if (b.offset + b.bytes > off) off = b.offset + b.bytes; // skip past b
        }
        cur.offset = off;
        if (off + cur.bytes > arena) arena = off + cur.bytes;
    }
    return arena;
}
```

## Complexity
- Merge: O(n log n) for the sort + O(n) sweep; O(n) output (O(log n) sort stack).
- Planner: O(n^2) (n tensors, each scanned against all placed ones) - irrelevant at n <= 64 and run once
  offline or at init; zero heap, ~130 bytes of stack scratch.
- The lower bound on any plan is the peak of live bytes over steps (a sweep over interval endpoints);
  greedy-by-size is typically within a few percent of it on CNNs.

## Pitfalls
- `<` instead of `<=` fails to merge touching intervals `[1,4],[4,5]` (the problem treats them as
  overlapping). For half-open lifetimes `[first, last)` the correct test flips to `<`. State your convention.
- Forgetting `max` on extension: `[[1,10],[2,3]]` must stay `[1,10]`.
- Sorting `vector<vector<int>>` by full lexicographic compare is fine but slower; compare only `[0]`.
- In planners: `offset + bytes` in `uint32_t` can wrap for bogus model sizes - validate against the arena cap.
- Alignment: real planners round `bytes` (and offsets) up to 16 or 64 bytes for SIMD/DMA.

## Interview angle (senior)
- **Memory planning is the #1 lever for RAM on MCUs:** a 250 KB-activation model can run in ~100 KB when
  tensors reuse space. Mention TFLite Micro's greedy planner, "offline planned" arenas, and that the order
  chosen in [210](0210-course-schedule-ii.md) changes the lifetimes and therefore the peak.
- **Why not optimal?** Packing variable-size rectangles (time x bytes) into minimal height is NP-hard
  (dynamic storage allocation); greedy-by-size or greedy-by-breadth are standard heuristics.
- **Follow-up: insert one interval into a sorted disjoint list (LC 57)** - binary search the position, merge
  neighbours, O(log n + k).
- **Follow-up: "how many rooms" (LC 253)** = max number of simultaneously live tensors; sweep sorted
  endpoints with a counter, or a min-heap of end times.
- **Other embedded uses:** merging dirty cache-line ranges before a flush/invalidate, coalescing DMA
  descriptors, merging free blocks in a first-fit allocator.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

using VV = std::vector<std::vector<int>>;

int main() {
    Solution s;
    VV a{{1, 3}, {2, 6}, {8, 10}, {15, 18}};
    assert((s.merge(a) == VV{{1, 6}, {8, 10}, {15, 18}}));
    VV b{{1, 4}, {4, 5}};
    assert((s.merge(b) == VV{{1, 5}}));
    VV c{{1, 10}, {2, 3}, {4, 5}};                // containment: end must use max
    assert((s.merge(c) == VV{{1, 10}}));
    VV d{{5, 6}, {1, 2}};                          // unsorted input
    assert((s.merge(d) == VV{{1, 2}, {5, 6}}));
    VV e{{0, 0}};
    assert((s.merge(e) == VV{{0, 0}}));

    // Chain conv0 -> conv1 -> conv2 with a skip from 0 to 2: t0 [0,2], t1 [1,2], t2 [2,3], t3 [3,3].
    TensorLife net[4] = {{0, 2, 1000, 0}, {1, 2, 4000, 0}, {2, 3, 2000, 0}, {3, 3, 3000, 0}};
    const uint32_t arena = plan_arena(net, 4);
    assert(arena == 7000);                          // t0+t1+t2 all live at step 2
    assert(net[3].offset + net[3].bytes <= arena);

    std::mt19937 rng(9);
    for (int it = 0; it < 500; ++it) {
        const std::size_t n = 1 + rng() % 40;
        std::vector<TensorLife> t(n);
        for (auto& x : t) {
            x.first = static_cast<uint16_t>(rng() % 30);
            x.last = static_cast<uint16_t>(x.first + rng() % 6);
            x.bytes = 16 * (1 + rng() % 64);
        }
        const uint32_t sz = plan_arena(t.data(), n);
        uint32_t peak = 0;                          // lower bound: max bytes live at one step
        for (uint16_t step = 0; step < 40; ++step) {
            uint32_t live = 0;
            for (auto& x : t) if (x.first <= step && step <= x.last) live += x.bytes;
            peak = std::max(peak, live);
        }
        assert(sz >= peak);
        for (std::size_t i = 0; i < n; ++i) {       // safety: no two live tensors share bytes
            assert(t[i].offset + t[i].bytes <= sz);
            for (std::size_t j = i + 1; j < n; ++j)
                if (overlaps(t[i], t[j]))
                    assert(t[i].offset + t[i].bytes <= t[j].offset ||
                           t[j].offset + t[j].bytes <= t[i].offset);
        }
    }
    puts("ok");
}
```
