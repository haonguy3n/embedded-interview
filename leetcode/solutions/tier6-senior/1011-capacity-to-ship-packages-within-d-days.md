# 1011. Capacity To Ship Packages Within D Days

**Difficulty:** Medium · **Pattern:** Binary search on the answer + greedy feasibility · **Link:** [LeetCode 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Packages with given weights must be shipped in their listed order, one consecutive group per day, within
`days` days. Find the smallest ship capacity that makes this possible.
Example: weights `1..10`, `days=5` -> `15` (`[1..5] [6,7] [8] [9] [10]`).

## Key insight
- For a fixed capacity, the greedy "load as much as fits, then start a new day" uses the fewest days
  (exchange argument: closing a day early never helps later days).
- Feasibility is **monotone**: if capacity `c` works, `c+1` works too. So binary search the smallest
  feasible capacity in `[max(w), sum(w)]`.
- This "minimize the maximum group sum over contiguous groups" is exactly **pipeline partitioning**:
  consecutive layers -> stages, and the slowest stage bounds throughput.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <numeric>
#include <vector>

class Solution {
    // Greedy check: fill each day up to `cap`, open a new day when the next package
    // does not fit. Needs cap >= max(weights).
    static int daysNeeded(const std::vector<int>& w, int cap) {
        int days = 1, load = 0;
        for (int x : w) {
            if (load + x > cap) { ++days; load = 0; }
            load += x;
        }
        return days;
    }

public:
    int shipWithinDays(std::vector<int>& weights, int days) {
        // Feasibility is monotone in cap, so binary search the smallest feasible cap.
        int lo = *std::max_element(weights.begin(), weights.end());          // must fit the heaviest
        int hi = std::accumulate(weights.begin(), weights.end(), 0);         // one day ships all
        while (lo < hi) {
            const int mid = lo + (hi - lo) / 2;
            if (daysNeeded(weights, mid) <= days) hi = mid;   // feasible: try smaller
            else                                  lo = mid + 1;
        }
        return lo;
    }
};
```

## Embedded variant
Pipeline-parallel layer placement: split layers into at most `stages` contiguous stages (one per core or
accelerator), minimize the bottleneck, and output the split points:
```cpp
#include <cstddef>
#include <cstdint>

// Embedded variant: split a model's consecutive layers into at most `stages` pipeline
// stages (cores / NPU slices / chips) minimizing the slowest stage = pipeline throughput
// bound. Costs are per-layer cycle estimates; sums in uint64 so large models cannot wrap.
// Writes the first layer index of each stage to stage_begin[] and returns the bottleneck.
inline uint64_t fits_stages(const uint32_t* cost, std::size_t n, uint64_t cap) {
    uint64_t used = 1, load = 0;
    for (std::size_t i = 0; i < n; ++i) {
        if (load + cost[i] > cap) { ++used; load = 0; }
        load += cost[i];
    }
    return used;
}

inline uint64_t partition_pipeline(const uint32_t* cost, std::size_t n, uint32_t stages,
                                   uint32_t* stage_begin, uint32_t* stage_count) {
    uint64_t lo = 0, hi = 0;
    for (std::size_t i = 0; i < n; ++i) { lo = cost[i] > lo ? cost[i] : lo; hi += cost[i]; }
    while (lo < hi) {
        const uint64_t mid = lo + (hi - lo) / 2;
        if (fits_stages(cost, n, mid) <= stages) hi = mid; else lo = mid + 1;
    }
    // Materialize the greedy split at the optimal cap.
    uint32_t s = 0;
    uint64_t load = 0;
    for (std::size_t i = 0; i < n; ++i) {
        if (i == 0 || load + cost[i] > lo) { stage_begin[s++] = static_cast<uint32_t>(i); load = 0; }
        load += cost[i];
    }
    *stage_count = s;   // may be < stages: extra units would only add transfer overhead
    return lo;
}
```

## Complexity
- O(n log(sum - max)) time, O(1) extra space: ~30 greedy passes for 32-bit sums, each a single
  streaming pass over the array.
- Compared with the DP (O(k n^2), see [410](0410-split-array-largest-sum.md)), this is dramatically
  cheaper, but it needs the cost to be additive and monotone.

## Pitfalls
- Lower bound must be `max(w)`, not 0 or 1: below it the greedy check puts a too-heavy item alone in a
  day and happily reports "feasible", returning a capacity that cannot carry that item.
- `lo + (hi - lo) / 2` avoids overflow; `sum` in `int` is fine for LeetCode limits (5e4 * 500) but a model's
  cycle counts need 64 bits (see the 2^32 test).
- Off-by-one in binary search: this is the "first true" pattern (`hi = mid` on success,
  `lo = mid + 1` on failure, loop `while (lo < hi)`).
- Feasibility is `used <= days`, not `== days`: using fewer days is allowed.

## Interview angle (senior)
- **Pipeline parallelism on edge SoCs:** e.g. a camera pipeline split across DSP + NPU + CPU, or a large
  model split across two MCUs over SPI. Throughput = 1 / (slowest stage); latency = sum of stages + link
  transfers. This problem optimizes throughput.
- **What the simple model ignores:** the activation transfer at each cut (its size depends on *where* you
  cut), heterogeneous devices (same layer costs different cycles on each), and memory limits per stage
  (weights must fit each device's SRAM/flash). Each breaks monotone greedy - the DP in
  [410](0410-split-array-largest-sum.md) handles them.
- **Follow-up: fractional / real-valued costs?** Binary search on doubles with a fixed iteration count, or
  better, search only over the O(n^2) candidate subarray sums.
- **Binary search on the answer pattern:** Koko eating bananas (LC 875), minimum speed to arrive on time
  (LC 1870), minimize max distance to gas station - recognize "monotone yes/no predicate over a numeric
  answer".

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
#include <cstdio>
#include <random>

// Reference: exhaustive DP over split points.
static long long brute(const std::vector<int>& w, int d) {
    const int n = static_cast<int>(w.size());
    std::vector<std::vector<long long>> f(d + 1, std::vector<long long>(n + 1, LLONG_MAX));
    f[0][0] = 0;
    for (int k = 1; k <= d; ++k)
        for (int i = 1; i <= n; ++i) {
            long long sum = 0;
            for (int j = i; j >= 1; --j) {
                sum += w[j - 1];
                if (f[k - 1][j - 1] != LLONG_MAX) f[k][i] = std::min(f[k][i], std::max(f[k - 1][j - 1], sum));
            }
        }
    long long best = LLONG_MAX;
    for (int k = 1; k <= d; ++k) best = std::min(best, f[k][n]);
    return best;
}

int main() {
    Solution s;
    std::vector<int> a{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    assert(s.shipWithinDays(a, 5) == 15);
    std::vector<int> b{3, 2, 2, 4, 1, 4};
    assert(s.shipWithinDays(b, 3) == 6);
    std::vector<int> c{1, 2, 3, 1, 1};
    assert(s.shipWithinDays(c, 4) == 3);
    std::vector<int> one{500};
    assert(s.shipWithinDays(one, 1) == 500);
    assert(s.shipWithinDays(a, 10) == 10);          // one per day -> max element
    assert(s.shipWithinDays(a, 1) == 55);           // single day -> sum

    std::mt19937 rng(17);
    for (int it = 0; it < 400; ++it) {
        const int n = 1 + static_cast<int>(rng() % 12), d = 1 + static_cast<int>(rng() % n);
        std::vector<int> w(n);
        std::vector<uint32_t> cst(n);
        for (int i = 0; i < n; ++i) { w[i] = 1 + static_cast<int>(rng() % 50); cst[i] = static_cast<uint32_t>(w[i]); }
        const long long want = brute(w, d);
        assert(s.shipWithinDays(w, d) == want);
        uint32_t begin[16], cnt = 0;
        assert(partition_pipeline(cst.data(), n, d, begin, &cnt) == static_cast<uint64_t>(want));
        assert(cnt >= 1 && cnt <= static_cast<uint32_t>(d) && begin[0] == 0);
        for (uint32_t k = 0; k < cnt; ++k) {        // every stage within the bottleneck
            const uint32_t e = (k + 1 < cnt) ? begin[k + 1] : static_cast<uint32_t>(n);
            uint64_t sum = 0;
            for (uint32_t i = begin[k]; i < e; ++i) sum += cst[i];
            assert(sum <= static_cast<uint64_t>(want));
        }
    }
    // Big per-layer costs: sum exceeds 2^32, must not wrap.
    const uint32_t big[4] = {4000000000u, 4000000000u, 4000000000u, 1u};
    uint32_t begin[4], cnt = 0;
    assert(partition_pipeline(big, 4, 2, begin, &cnt) == 8000000000ull);
    puts("ok");
}
```
