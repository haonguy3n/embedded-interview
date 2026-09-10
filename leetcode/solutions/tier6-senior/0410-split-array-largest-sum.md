# 410. Split Array Largest Sum

**Difficulty:** Hard · **Pattern:** Binary search on the answer + greedy (DP alternative) · **Link:** [LeetCode 410](https://leetcode.com/problems/split-array-largest-sum/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Cut a non-negative integer array into `k` non-empty contiguous pieces so that the largest piece sum is as
small as possible; return that smallest possible largest sum.
Example: `[7,2,5,10,8], k=2` -> `18` (`[7,2,5] [10,8]`).

## Key insight
- Same structure as [1011](1011-capacity-to-ship-packages-within-d-days.md): for a candidate cap, greedy
  packing gives the minimum number of pieces; that count is monotone in the cap, so binary search the cap
  in `[max, sum]`.
- "At most k pieces" is equivalent to "exactly k": with fewer pieces, split any multi-element piece; the
  max does not grow (values are >= 0, and n >= k guarantees enough elements).
- **DP alternative:** `f[k][i] = min_j max(f[k-1][j], sum(j..i))`, O(k n^2). Slower, but it works for any
  stage cost function - which matters once cuts have a cost.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstdint>
#include <vector>

class Solution {
    // Minimum number of contiguous pieces with every piece sum <= cap (cap >= max element).
    static int piecesNeeded(const std::vector<int>& a, int64_t cap) {
        int pieces = 1;
        int64_t sum = 0;
        for (int x : a) {
            if (sum + x > cap) { ++pieces; sum = 0; }
            sum += x;
        }
        return pieces;
    }

public:
    int splitArray(std::vector<int>& nums, int k) {
        int64_t lo = 0, hi = 0;
        for (int x : nums) { lo = std::max<int64_t>(lo, x); hi += x; }
        // Smallest cap for which at most k pieces suffice. "At most" is enough: while
        // pieces < k you can split any piece with >= 2 elements without raising the max.
        while (lo < hi) {
            const int64_t mid = lo + (hi - lo) / 2;
            if (piecesNeeded(nums, mid) <= k) hi = mid;
            else                              lo = mid + 1;
        }
        return static_cast<int>(lo);
    }
};
```

## Embedded variant
Model partitioning across devices, where a cut costs the transfer of the boundary activation. Greedy
feasibility breaks (extending a stage can make it cheaper), so use the DP:
```cpp
#include <cstddef>

// Embedded variant: place a model's layers on K devices (NPUs / MCUs) in order. A stage
// costs its compute PLUS sending its output activation to the next device over the link
// (none for the last stage). The cut cost depends on WHERE you cut, so the stage cost is
// no longer monotone in the stage length and the greedy check is invalid - use DP.
//   f[k][i] = min over j < i of max(f[k-1][j], cost(j, i)),  cost(j,i) = sum(c[j..i)) + xfer[i-1]
// O(K n^2) time, O(n) memory with two rolling rows. Fixed capacity, no heap.
constexpr std::size_t kMaxLayers = 128;

inline uint64_t partition_devices(const uint32_t* compute, const uint32_t* xfer_out,
                                  std::size_t n, std::size_t K) {
    if (n == 0 || n > kMaxLayers || K == 0) return 0;
    uint64_t pre[kMaxLayers + 1];                       // prefix sums of compute
    pre[0] = 0;
    for (std::size_t i = 0; i < n; ++i) pre[i + 1] = pre[i] + compute[i];
    const uint64_t INF = ~uint64_t{0};
    uint64_t prev[kMaxLayers + 1], cur[kMaxLayers + 1];
    for (std::size_t i = 0; i <= n; ++i) prev[i] = INF;
    prev[0] = 0;
    uint64_t best = INF;
    for (std::size_t k = 1; k <= K && k <= n; ++k) {
        cur[0] = INF;
        for (std::size_t i = 1; i <= n; ++i) {
            // A stage ending at the final layer sends nothing onward.
            const uint64_t out = (i == n) ? 0 : xfer_out[i - 1];
            uint64_t v = INF;
            for (std::size_t j = k - 1; j < i; ++j) {     // stage covers layers [j, i)
                if (prev[j] == INF) continue;
                const uint64_t stage = pre[i] - pre[j] + out;
                const uint64_t cand = prev[j] > stage ? prev[j] : stage;
                if (cand < v) v = cand;
            }
            cur[i] = v;
        }
        if (cur[n] < best) best = cur[n];               // using fewer devices is allowed
        for (std::size_t i = 0; i <= n; ++i) prev[i] = cur[i];
    }
    return best;
}
```

## Complexity
- Binary search: O(n log(sum)) time, O(1) space.
- DP: O(K n^2) time, O(n) space (rolling rows). With n = 128 layers and K = 4 devices that is ~65k inner
  iterations - negligible for an offline/at-init placement decision.
- Known speedups for the plain version: Knuth/monotone-split optimization since the optimal split point is
  monotone in `i` for additive costs, bringing the DP down to roughly O(K n).

## Pitfalls
- Sums up to `1000 * 1e6 = 1e9` fit in int32, but `sum + x` inside the check can exceed INT_MAX near the
  top of the range - use int64.
- Zero elements: `lo` can be 0 (all-zero input); the check must handle cap 0 (it returns 1 piece).
- DP initialization: `f[0][0] = 0`, everything else `INF`; guard `INF` before taking `max` so it never
  combines with real values.
- In the variant, the last stage has no outgoing transfer - charging one adds a spurious cost to the last
  stage and can move the optimal cut.

## Interview angle (senior)
- **Model partitioning across NPUs/MCUs:** each device holds a contiguous block of layers (weights must
  fit its flash/SRAM), activations stream over SPI/PCIe/NoC at the cuts. Good cuts are *after* bottleneck
  layers (small activations), which the DP finds automatically and the greedy cannot see.
- **Throughput vs latency:** minimizing the max stage optimizes steady-state pipelined throughput; single
  inference latency is the sum of all stages + transfers, which is minimized by fewer cuts. Ask which one
  the product needs (streaming video vs. wake-word latency).
- **Heterogeneous devices:** make compute per (layer, device) and extend the DP state with the device
  index; ordering of devices becomes part of the search.
- **Memory constraint per stage:** add `weights(j..i) <= flash_cap` as a feasibility filter inside the DP
  loop - trivial in DP, awkward in the binary search.
- **Follow-up: why is binary search valid here?** The predicate "k pieces suffice with max <= cap" is
  monotone in cap, and the answer is an integer in a bounded range - both needed.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<int> a{7, 2, 5, 10, 8};
    assert(s.splitArray(a, 2) == 18);
    std::vector<int> b{1, 2, 3, 4, 5};
    assert(s.splitArray(b, 2) == 9);
    std::vector<int> z{0, 0, 0};
    assert(s.splitArray(z, 3) == 0);
    std::vector<int> one{1000000};
    assert(s.splitArray(one, 1) == 1000000);
    assert(s.splitArray(b, 5) == 5);

    // With zero transfer cost the DP must match the binary search.
    std::mt19937 rng(23);
    for (int it = 0; it < 400; ++it) {
        const std::size_t n = 1 + rng() % 30, k = 1 + rng() % n;
        std::vector<int> v(n);
        std::vector<uint32_t> c(n), x0(n, 0);
        for (std::size_t i = 0; i < n; ++i) { v[i] = static_cast<int>(rng() % 100); c[i] = static_cast<uint32_t>(v[i]); }
        assert(partition_devices(c.data(), x0.data(), n, k) ==
               static_cast<uint64_t>(s.splitArray(v, static_cast<int>(k))));
    }

    // Transfer cost changes the optimal cut. Layers: compute {4,4,4,4};
    // outputs after layer 0 and 2 are huge (early feature maps), after layer 1 is tiny.
    const uint32_t comp[4] = {4, 4, 4, 4};
    const uint32_t xfer[4] = {100, 1, 100, 0};
    // Without transfer: best 2-way split is [4,4 | 4,4] = 8. With it: cut after layer 1
    // costs 1 -> max(8 + 1, 8) = 9; cut after layer 0 or 2 costs 100+.
    assert(partition_devices(comp, xfer, 4, 2) == 9);
    // Three devices cannot help: every 3-way split crosses a 100-cost boundary.
    assert(partition_devices(comp, xfer, 4, 3) == 9);
    assert(partition_devices(comp, xfer, 4, 1) == 16);
    // Large costs do not overflow 32-bit.
    const uint32_t bigc[2] = {4000000000u, 4000000000u}, bx[2] = {0, 0};
    assert(partition_devices(bigc, bx, 2, 1) == 8000000000ull);
    puts("ok");
}
```
