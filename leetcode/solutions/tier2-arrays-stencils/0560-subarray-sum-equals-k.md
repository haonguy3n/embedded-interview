# 560. Subarray Sum Equals K

**Difficulty:** Medium · **Pattern:** Prefix sum + hash map · **Link:** [LeetCode 560](https://leetcode.com/problems/subarray-sum-equals-k/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an integer array (values may be negative) and an integer `k`, count the contiguous non-empty runs whose
elements add up to exactly `k`. Example: `[1, 2, 3], k = 3` -> `2` (`[1, 2]` and `[3]`).

## Key insight
- With prefix sums `P`, the run `i..j` sums to `P[j+1] - P[i]`. So at each position, the number of runs ending
  here equals the number of **earlier prefixes equal to `P - k`**.
- Keep a hash map prefix -> occurrences, seeded with `{0: 1}` for the empty prefix. One pass, O(n).
- **Why not a sliding window (209)?** Negatives (and zeros) break monotonicity: shrinking the window can
  increase the sum, so there is no rule for when to move the left pointer.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <unordered_map>
#include <vector>

class Solution {
public:
    int subarraySum(std::vector<int>& nums, int k) {
        // sum(i..j) = P[j+1] - P[i]; count earlier prefixes equal to (current prefix - k).
        std::unordered_map<int, int> seen;
        seen.reserve(nums.size() + 1);
        seen[0] = 1;  // empty prefix: lets subarrays starting at index 0 count
        int prefix = 0, count = 0;  // |prefix| <= 2e4 * 1000 at LeetCode bounds
        for (int x : nums) {
            prefix += x;
            if (const auto it = seen.find(prefix - k); it != seen.end()) count += it->second;
            ++seen[prefix];  // insert after the lookup, so k == 0 does not match the empty subarray
        }
        return count;
    }
};
```

## Embedded variant
```cpp
// No heap: fixed-capacity open-addressing table (linear probing) in caller-provided storage.
// Worst-case memory is known at compile/link time; probes are short at load factor <= 0.5.
// Preconditions: cap is a power of two >= 2 * (n + 1); counts[] zeroed; n < 32768 and |k| < 2^30
// (so every prefix of int16 values and prefix - k fit in int32).
uint32_t count_subarrays_sum_k(const int16_t* v, size_t n, int32_t k,
                               int32_t* keys, uint32_t* counts, uint32_t cap) {
    const uint32_t mask = cap - 1;
    const auto find = [&](int32_t key) {  // slot holding key, or the empty slot where it would go
        uint32_t h = static_cast<uint32_t>(key) * 0x9E3779B1u;  // multiplicative (Fibonacci) hash
        uint32_t s = (h ^ (h >> 16)) & mask;
        while (counts[s] != 0 && keys[s] != key) s = (s + 1) & mask;
        return s;
    };
    const auto add = [&](int32_t key) {
        const uint32_t s = find(key);
        keys[s] = key;
        ++counts[s];
    };
    add(0);
    int32_t prefix = 0;
    uint32_t total = 0;  // <= n(n+1)/2 < 2^29
    for (size_t i = 0; i < n; ++i) {
        prefix += v[i];
        total += counts[find(prefix - k)];  // an empty slot has count 0
        add(prefix);
    }
    return total;
}
```

## Complexity
- O(n) expected time, O(n) space. The O(n^2) brute force uses O(1) space - the classic time/space trade.
- `unordered_map`: one node allocation per distinct prefix (~32+ B each), pointer-chasing lookups.
  The open-addressing table: 8 B per slot, contiguous, 16 B per element at load 0.5, zero allocations.

## Pitfalls
- Forgetting the `{0: 1}` seed misses every run that starts at index 0.
- Updating the map **before** the lookup counts the empty run when `k == 0`.
- Overflow: prefix sums grow with n; `prefix - k` can overflow int32 even if each alone fits. The variant states
  bounds that make it impossible; otherwise compute in int64.
- The answer can be O(n^2) (all-zero array, k = 0): 2e8 at LeetCode's n = 2e4 still fits in int, larger n does not.
- Open addressing: the "empty" marker here is `count == 0`, so keys can be any int32 - no sentinel key value needed.
  Deletion would need tombstones (not needed here).

## Interview angle (senior)
- **Why it matters:** prefix sums turn range queries into O(1) differences - integral images (box filters, Haar
  features), cumulative histograms, and fast windowed statistics on sensor data. The hash map turns "find a
  matching difference" into a lookup.
- **"No heap allowed."** Open addressing in a static buffer sized from the worst-case n, as above; or if values are
  small and bounded, the prefix range is `[-128 n, 127 n]` and a direct-indexed count array may be cheaper.
- **"All values non-negative?"** Then a sliding window works, but you must count **all** windows with the exact sum
  (zeros create runs of equal prefixes - count with a second pointer or use the prefix counts anyway).
- **"Longest run with sum k?"** Store the first index of each prefix instead of the count (LeetCode 325).
- **"Float data?"** Exact-equality on prefix sums of floats is meaningless (rounding); switch to tolerance-based
  queries over a sorted structure, or quantize.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{1, 1, 1};
    assert(s.subarraySum(a, 2) == 2);
    std::vector<int> b{1, 2, 3};
    assert(s.subarraySum(b, 3) == 2);  // [1,2] and [3]
    std::vector<int> c{1, -1, 0};
    assert(s.subarraySum(c, 0) == 3);  // [1,-1], [0], [1,-1,0]
    std::vector<int> d{0, 0, 0};
    assert(s.subarraySum(d, 0) == 6);  // every non-empty subarray
    std::vector<int> e{-5};
    assert(s.subarraySum(e, -5) == 1);

    static int32_t keys[256];
    static uint32_t counts[256];
    std::mt19937 rng(10);
    for (int t = 0; t < 2000; ++t) {
        const size_t n = rng() % 100;  // cap 256 >= 2 * (n + 1)
        std::vector<int> v(n);
        std::vector<int16_t> v16(n);
        for (size_t i = 0; i < n; ++i) v16[i] = static_cast<int16_t>(v[i] = static_cast<int>(rng() % 11) - 5);
        const int k = static_cast<int>(rng() % 21) - 10;
        int ref = 0;
        for (size_t i = 0; i < n; ++i) {
            int sum = 0;
            for (size_t j = i; j < n; ++j) ref += (sum += v[j]) == k;
        }
        assert(s.subarraySum(v, k) == ref);
        for (uint32_t& x : counts) x = 0;
        assert(count_subarrays_sum_k(v16.data(), n, k, keys, counts, 256) == static_cast<uint32_t>(ref));
    }
    puts("ok");
}
```
