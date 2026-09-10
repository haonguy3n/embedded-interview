# 973. K Closest Points to Origin

**Difficulty:** Medium · **Pattern:** Selection (quickselect / nth_element), squared distances · **Link:** [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given integer 2D points and `k`, return the `k` points nearest to (0,0) by Euclidean distance, in any
order (the answer is unique).
Example: `[[1,3],[-2,2]], k=1` -> `[[-2,2]]` (distance^2 8 vs 10).

## Key insight
- Ordering by distance equals ordering by **squared** distance (sqrt is monotonic), so compare
  `x*x + y*y` exactly in integers - no sqrt, no floating point, no rounding ties.
- Coordinates up to 1e4 fit in int32 here, but squares of full-range ints do not; compute in `int64_t`.
- You need the k smallest, not a sorted list: `std::nth_element` (introselect) partitions in O(n) average.
  A size-k max-heap is the streaming alternative, O(n log k).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstdint>
#include <vector>

class Solution {
    static int64_t d2(const std::vector<int>& p) {
        // Squared distance in 64 bits: no sqrt, no float rounding, no int overflow.
        return int64_t{p[0]} * p[0] + int64_t{p[1]} * p[1];
    }

public:
    std::vector<std::vector<int>> kClosest(std::vector<std::vector<int>>& points, int k) {
        // Quickselect: afterwards the first k entries are the k smallest (in any order).
        std::nth_element(points.begin(), points.begin() + (k - 1), points.end(),
                         [](const auto& a, const auto& b) { return d2(a) < d2(b); });
        return {points.begin(), points.begin() + k};
    }
};
```

## Embedded variant
The same problem is brute-force k-nearest-neighbour search over quantized embeddings - the core of
on-device enrollment/verification (speaker ID, face ID, few-shot keyword spotting):
```cpp
#include <cstddef>

// Embedded variant: brute-force kNN over int8 embeddings (e.g. a keyword-spotting or
// face-ID gallery in flash). Squared L2 with an int32 accumulator: each term is at most
// 255^2 = 65025, so dim <= 33025 cannot overflow. Keeps the best K in a small sorted
// array (insertion) - for K <= ~16 this beats a heap and needs no allocation.
template <std::size_t K>
std::size_t knn_int8(const int8_t* gallery, std::size_t count, std::size_t dim,
                     const int8_t* query, std::size_t (&idx)[K], int32_t (&dist)[K]) {
    std::size_t sz = 0;
    for (std::size_t g = 0; g < count; ++g) {
        const int8_t* row = gallery + g * dim;
        int32_t acc = 0;
        for (std::size_t j = 0; j < dim; ++j) {
            const int32_t d = int32_t{row[j]} - query[j];   // widen before subtracting
            acc += d * d;
        }
        if (sz == K && acc >= dist[K - 1]) continue;       // not better than the worst kept
        std::size_t pos = (sz < K) ? sz++ : K - 1;         // slot to fill, then bubble down
        while (pos > 0 && dist[pos - 1] > acc) {           // stable: earlier index wins ties
            dist[pos] = dist[pos - 1];
            idx[pos] = idx[pos - 1];
            --pos;
        }
        dist[pos] = acc;
        idx[pos] = g;
    }
    return sz;
}
```

## Complexity
- `nth_element`: O(n) average, O(n log n) worst (introselect fallback); in place, O(1) extra.
  The comparator recomputes `d2` per comparison; for heavy metrics precompute keys into an array of
  (key, index) pairs first, then select on those - better cache behaviour too.
- Size-k heap: O(n log k), O(k) memory, single streaming pass - good when points come from a sensor.
- kNN variant: O(count * dim) MACs + O(count * K) worst-case insertion; the MAC loop dominates and
  vectorizes (e.g. `SMLAD` on Cortex-M4/M7, `vmlal` on NEON). Memory is O(K).

## Pitfalls
- `p[0]*p[0] + p[1]*p[1]` in `int` is signed-overflow UB once the sum exceeds INT_MAX: already at
  x = y = 32768, or a single coordinate of 46341.
- `int8 - int8` is computed in `int` in C++ (integer promotion), but on hand-written SIMD it is not:
  widen to int16 before subtracting or -128 - 127 wraps.
- Off-by-one on the pivot: `nth_element(first, first + (k-1), last)` and `first + k` both leave the k
  smallest in front (with `first + k == last` the call is a no-op, which is still correct). Know why.
- Using `sqrt` / `hypot` in floats: slower, and float rounding can reorder near-ties.

## Interview angle (senior)
- **No sqrt, stay in integers:** the same argument drives int8 inference - compare in the quantized
  domain whenever the mapping is monotonic (argmax on int8 logits, threshold on squared distance vs.
  `thr*thr` precomputed offline).
- **Cosine vs. L2 for embeddings:** if gallery vectors are L2-normalized, `||a-b||^2 = 2 - 2 a.b`, so kNN
  reduces to max dot product - a plain int8 GEMV the NPU already accelerates.
- **Follow-up: 1M points, 1000 queries?** Brute force is a matrix multiply (batch queries, use the
  `||a||^2 + ||b||^2 - 2ab` expansion); beyond that, k-d trees for low dim, IVF/PQ or HNSW for high dim.
- **Follow-up: why not a full sort?** O(n log n) and moves every element; selection touches each element
  ~2-3 times on average. With k tiny, a register-resident sorted array wins over both.
- **Determinism:** `nth_element` is not stable; if golden tests require stable tie order, key on
  (distance, index).

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<std::vector<int>> p{{1, 3}, {-2, 2}};
    assert((s.kClosest(p, 1) == std::vector<std::vector<int>>{{-2, 2}}));

    std::vector<std::vector<int>> q{{3, 3}, {5, -1}, {-2, 4}};
    auto r = s.kClosest(q, 2);
    std::sort(r.begin(), r.end());
    assert((r == std::vector<std::vector<int>>{{-2, 4}, {3, 3}}));

    std::vector<std::vector<int>> big{{46340, 46340}, {-46341, 0}, {0, 1}};  // int32 would overflow
    auto b = s.kClosest(big, 2);
    std::sort(b.begin(), b.end());
    assert((b == std::vector<std::vector<int>>{{-46341, 0}, {0, 1}}));

    std::vector<std::vector<int>> all{{0, 0}};
    assert(s.kClosest(all, 1).size() == 1);

    // kNN: gallery of 5 vectors, dim 4; includes extreme -128/127 values.
    const int8_t gal[5 * 4] = {0, 0, 0, 0,   10, 10, 10, 10,   -128, -128, -128, -128,
                               1, 0, 0, 0,   127, 127, 127, 127};
    const int8_t qry[4] = {1, 1, 0, 0};
    std::size_t idx[3]; int32_t dist[3];
    assert(knn_int8(gal, 5, 4, qry, idx, dist) == 3);
    assert(idx[0] == 3 && dist[0] == 1);
    assert(idx[1] == 0 && dist[1] == 2);
    assert(idx[2] == 1 && dist[2] == 81 + 81 + 100 + 100);

    std::mt19937 rng(11);
    for (int t = 0; t < 200; ++t) {
        const std::size_t n = 1 + rng() % 30, dim = 1 + rng() % 8;
        std::vector<int8_t> g(n * dim), qq(dim);
        for (auto& x : g) x = static_cast<int8_t>(rng());
        for (auto& x : qq) x = static_cast<int8_t>(rng());
        std::vector<std::pair<int32_t, std::size_t>> ref;
        for (std::size_t i = 0; i < n; ++i) {
            int32_t a = 0;
            for (std::size_t j = 0; j < dim; ++j) { int32_t d = g[i * dim + j] - qq[j]; a += d * d; }
            ref.push_back({a, i});
        }
        std::sort(ref.begin(), ref.end());
        std::size_t ki[4]; int32_t kd[4];
        const std::size_t got = knn_int8(g.data(), n, dim, qq.data(), ki, kd);
        assert(got == std::min<std::size_t>(4, n));
        for (std::size_t i = 0; i < got; ++i) assert(ki[i] == ref[i].second && kd[i] == ref[i].first);
    }
    puts("ok");
}
```
