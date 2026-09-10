# 53. Maximum Subarray

**Difficulty:** Medium · **Pattern:** Kadane / streaming reduction · **Link:** [LeetCode 53](https://leetcode.com/problems/maximum-subarray/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a non-empty integer array, find the largest possible sum of a contiguous, non-empty run of elements.
Example: `[-2, 1, -3, 4, -1, 2, 1, -5, 4]` -> `6` from `[4, -1, 2, 1]`.

## Key insight
- Let `cur` be the best sum of a run that **ends at** the current element. Either extend the previous run or
  start fresh: `cur = max(x, cur + x)`. The answer is the max `cur` seen.
- Equivalent view: once the running sum goes non-positive, it can only drag future runs down - drop it.
- One pass, O(1) state: a pure streaming reduction (DP whose table collapses to one scalar).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cassert>
#include <climits>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <vector>

class Solution {
public:
    int maxSubArray(std::vector<int>& nums) {  // nums non-empty
        int cur = nums[0], best = nums[0];
        for (size_t i = 1; i < nums.size(); ++i) {
            cur = std::max(nums[i], cur + nums[i]);  // extend the best run ending at i-1, or restart at i
            best = std::max(best, cur);
        }
        return best;
    }
};
```

## Embedded variant
Samples are pushed one at a time and never buffered; the struct also tracks the segment boundaries, which is
what a detector actually needs ("where was the burst?").

```cpp
// Streaming reduction: samples arrive one at a time (sensor/audio frame energy, detector scores) and are
// never stored. State is 6 words (24 B). Also reports where the best segment is: [best_begin, best_end).
struct KadaneStream {
    int32_t cur = 0, best = INT32_MIN;
    uint32_t cur_begin = 0, best_begin = 0, best_end = 0, i = 0;

    // Precondition for no overflow: |x| <= 32767 and fewer than 65536 samples per segment,
    // or widen cur/best to int64_t.
    void push(int16_t x) {
        if (cur <= 0) {  // a non-positive prefix can only hurt: restart here
            cur = x;
            cur_begin = i;
        } else {
            cur += x;
        }
        if (cur > best) {
            best = cur;
            best_begin = cur_begin;
            best_end = i + 1;
        }
        ++i;
    }
};
```

## Complexity
- O(n) time, O(1) space, one sequential read of the input (ideal for DMA'd buffers or flash).
- The loop-carried dependency on `cur` (max + add per element) limits ILP; a SIMD version needs a parallel-scan
  formulation (combine segments via (sum, best prefix, best suffix, best) tuples), which is also how you split it
  across cores or tiles.

## Pitfalls
- Initializing `best = 0` is wrong for all-negative inputs; start from the first element (or INT_MIN with care).
- Overflow: LeetCode bounds keep sums in int. With int16 samples and int32 state, a run of more than 65536
  full-scale samples can overflow - bound the segment or widen to int64.
- Empty-subarray variants (answer >= 0) are a different problem; clarify with the interviewer.
- Ties: `cur <= 0` restart vs `cur < 0` changes which equally-good segment is reported, not the sum.

## Interview angle (senior)
- **Why it matters:** this is the template for single-pass reductions on streaming sensor data: running max
  energy, CFAR-like detection, anomaly segments - O(1) memory, no frame buffer.
- **"Divide and conquer version?"** Each block returns (total, best prefix, best suffix, best). Combining two blocks
  is O(1), so the reduction parallelizes across SIMD lanes / cores / tiles - same associative-combine trick as a
  parallel prefix sum or a split softmax (running max + rescaled sum).
- **"2D version (max-sum rectangle)?"** Fix a pair of rows, collapse columns with prefix sums, run Kadane: O(R^2 C).
- **"Circular array?"** max(normal Kadane, total - min subarray), except when all elements are negative.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{-2, 1, -3, 4, -1, 2, 1, -5, 4};
    assert(s.maxSubArray(a) == 6);  // [4, -1, 2, 1]
    std::vector<int> one{-7};
    assert(s.maxSubArray(one) == -7);
    std::vector<int> neg{-3, -1, -2};
    assert(s.maxSubArray(neg) == -1);  // all negative: best single element, not 0
    std::vector<int> pos{5, 4, -1, 7, 8};
    assert(s.maxSubArray(pos) == 23);

    KadaneStream k;
    for (int x : a) k.push(static_cast<int16_t>(x));
    assert(k.best == 6 && k.best_begin == 3 && k.best_end == 7);

    std::mt19937 rng(5);
    for (int t = 0; t < 500; ++t) {
        const size_t n = 1 + rng() % 60;
        std::vector<int> v(n);
        for (int& x : v) x = static_cast<int>(rng() % 201) - 100;
        int ref = INT_MIN;
        for (size_t i = 0; i < n; ++i) {
            int sum = 0;
            for (size_t j = i; j < n; ++j) ref = std::max(ref, sum += v[j]);
        }
        assert(s.maxSubArray(v) == ref);
        KadaneStream ks;
        for (int x : v) ks.push(static_cast<int16_t>(x));
        int seg = 0;
        for (uint32_t i = ks.best_begin; i < ks.best_end; ++i) seg += v[i];
        assert(ks.best == ref && seg == ref);  // reported segment really achieves the max
    }
    puts("ok");
}
```
