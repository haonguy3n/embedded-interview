# 347. Top K Frequent Elements

**Difficulty:** Medium · **Pattern:** Counting + bucket sort (vs. size-k heap) · **Link:** [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an integer array and `k`, return the `k` values that occur most often, in any order. The input
guarantees the answer is unique (no tie at the cut).
Example: `[1,1,1,2,2,3], k=2` -> `[1,2]`.

## Key insight
- Count with a hash map, then select the k largest counts.
- A frequency is an integer in `[1, n]`, so you can **bucket by count** (counting sort on the frequencies)
  and walk buckets from high to low: O(n) total, beating the O(n log n) comparison bound.
- **Heap alternative:** keep a min-heap of size k over (count, value); O(u log k) for u distinct values. It
  wins when k is tiny and memory must be O(k), or when data streams in.
- `nth_element` on the (value, count) pairs is O(u) average and in-place - also fine.

## Solution (C++, LeetCode signature)
```cpp
#include <unordered_map>
#include <vector>

class Solution {
public:
    std::vector<int> topKFrequent(std::vector<int>& nums, int k) {
        std::unordered_map<int, int> freq;
        freq.reserve(nums.size());
        for (int x : nums) ++freq[x];

        // Bucket by frequency: a count is in [1, n], so n+1 buckets cover everything.
        const std::size_t n = nums.size();
        std::vector<std::vector<int>> bucket(n + 1);
        for (const auto& [val, c] : freq) bucket[c].push_back(val);

        std::vector<int> out;
        out.reserve(k);
        for (std::size_t c = n; c > 0 && static_cast<int>(out.size()) < k; --c)
            for (int v : bucket[c]) {
                out.push_back(v);
                if (static_cast<int>(out.size()) == k) break;
            }
        return out;
    }
};
```

## Embedded variant
On a device the keys are usually dense (class ids, histogram bins), so counting is an array index, and
the selection is a size-K heap living in a caller-provided `std::array`:
```cpp
#include <algorithm>
#include <array>
#include <cstddef>
#include <cstdint>

// Embedded variant: top-k classes from a vote histogram (e.g. per-class counts of argmax
// over the last N frames). Keys are dense [0, C), so the "hash map" is just the counts
// array. A size-K min-heap in a std::array keeps the k best seen: O(C log K), no heap
// allocation. Ties go to the lower class id so the result is deterministic.
template <std::size_t K>
std::size_t topk_classes(const uint16_t* counts, uint16_t C, std::size_t k,
                         std::array<uint16_t, K>& out) {
    if (k > K) k = K;
    if (k > C) k = C;
    // "a is better than b": higher count, then lower id. Heap front = worst kept item.
    auto better = [counts](uint16_t a, uint16_t b) {
        return counts[a] != counts[b] ? counts[a] > counts[b] : a < b;
    };
    std::size_t sz = 0;
    for (uint16_t c = 0; c < C && k > 0; ++c) {
        if (sz < k) {
            out[sz++] = c;
            std::push_heap(out.begin(), out.begin() + sz, better);
        } else if (better(c, out[0])) {       // beats the worst kept item
            std::pop_heap(out.begin(), out.begin() + sz, better);
            out[sz - 1] = c;
            std::push_heap(out.begin(), out.begin() + sz, better);
        }
    }
    std::sort_heap(out.begin(), out.begin() + sz, better);  // best first
    return sz;
}
```

## Complexity
- Bucket sort: O(n) time, O(n) extra space (map + buckets). The bucket vector-of-vectors is allocation
  heavy; a flat CSR-style layout (counts-of-counts prefix sum, then scatter) removes the inner vectors.
- Heap: O(n + u log k) time, O(u + k) space.
- Embedded variant: O(C log K) time, zero dynamic memory; for K <= 8 a sorted insertion array is as fast
  and simpler - the constant factor, not the asymptotics, decides.

## Pitfalls
- `unordered_map` has poor locality and allocates per node; `reserve` helps, but on-device prefer dense
  arrays or open addressing (see [706](0706-design-hashmap.md)).
- Heap comparator direction: a *min*-heap of size k keeps the k *largest*. Getting this backwards is the
  classic bug.
- Without a tie rule the output is non-deterministic across platforms - fatal for golden-output tests.
  The embedded variant breaks ties by lower id.
- Bucket index is the count, not the value; values may be negative.

## Interview angle (senior)
- **Top-k is everywhere in inference post-processing:** top-5 classification output, beam search, top-k /
  top-p sampling in LLM decoding, NMS pre-filtering (keep the k highest-scoring boxes before the O(k^2)
  suppression).
- **On int8 logits:** scores are 256-valued, so a 256-bin histogram of logits gives the k-th threshold in
  one pass, then one more pass collects items above it - O(n) with no comparisons, exactly the bucket idea.
  Because int8 dequantization is monotonic (positive scale), top-k on raw int8 equals top-k on floats.
- **Follow-up: streaming, unbounded keys, bounded memory?** Space-Saving / Misra-Gries heavy hitters
  (k counters, error bounded by n/k), or Count-Min Sketch + small heap.
- **Follow-up: which is faster for k=5 over 1000 classes?** A single pass with a 5-entry sorted array
  (branch predicts well, all in registers/L1) beats both heap and bucket sort.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <functional>
#include <random>

// Returned set is valid iff its frequencies equal the k largest frequencies.
static bool valid(const std::vector<int>& nums, const std::vector<int>& got, int k) {
    std::unordered_map<int, int> f;
    for (int x : nums) ++f[x];
    std::vector<int> all, mine;
    for (auto& [v, c] : f) all.push_back(c);
    for (int v : got) mine.push_back(f[v]);
    std::sort(all.rbegin(), all.rend());
    std::sort(mine.rbegin(), mine.rend());
    all.resize(k);
    return static_cast<int>(got.size()) == k && all == mine;
}

int main() {
    Solution s;
    std::vector<int> a{1, 1, 1, 2, 2, 3};
    auto r = s.topKFrequent(a, 2);
    std::sort(r.begin(), r.end());
    assert((r == std::vector<int>{1, 2}));
    std::vector<int> one{-7};
    assert((s.topKFrequent(one, 1) == std::vector<int>{-7}));
    std::vector<int> neg{-1, -1, 5, 5, 5, 0};
    assert((s.topKFrequent(neg, 1) == std::vector<int>{5}));

    std::mt19937 rng(3);
    for (int t = 0; t < 300; ++t) {
        std::vector<int> v(1 + rng() % 60);
        for (int& x : v) x = static_cast<int>(rng() % 15) - 7;
        std::unordered_map<int, int> f;
        for (int x : v) ++f[x];
        const int k = 1 + static_cast<int>(rng() % f.size());
        assert(valid(v, s.topKFrequent(v, k), k));
    }

    const uint16_t votes[6] = {3, 9, 0, 9, 1, 4};
    std::array<uint16_t, 4> out{};
    assert(topk_classes(votes, 6, 3, out) == 3);
    assert(out[0] == 1 && out[1] == 3 && out[2] == 5);  // tie 9/9 -> lower id first
    assert(topk_classes(votes, 6, 10, out) == 4);       // clamped to capacity K
    assert(out[3] == 0);
    assert(topk_classes(votes, 2, 4, out) == 2 && out[0] == 1 && out[1] == 0);
    assert(topk_classes(votes, 6, 0, out) == 0);
    puts("ok");
}
```
