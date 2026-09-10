# 209. Minimum Size Subarray Sum

**Difficulty:** Medium · **Pattern:** Sliding window (variable size) · **Link:** [LeetCode 209](https://leetcode.com/problems/minimum-size-subarray-sum/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an array of positive integers and a positive target, return the length of the shortest contiguous run
whose sum is at least the target, or 0 if no run qualifies. Example: `target = 7, [2, 3, 1, 2, 4, 3]` -> `2`.

## Key insight
- Because every value is **positive**, the window sum is monotone in both ends: growing the right end increases
  it, shrinking the left end decreases it.
- Extend `r`; while the sum meets the target, record the length and shrink from `l`. Each index enters and leaves
  the window once -> O(n).
- Positivity is what makes this work; with negatives the shrink step is no longer justified (see 560).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <vector>

class Solution {
public:
    int minSubArrayLen(int target, std::vector<int>& nums) {  // all nums[i] >= 1
        size_t best = SIZE_MAX, l = 0;
        long long sum = 0;
        for (size_t r = 0; r < nums.size(); ++r) {
            sum += nums[r];
            while (sum >= target) {  // positive values: shrinking from the left strictly decreases sum
                best = std::min(best, r - l + 1);
                sum -= nums[l++];
            }
        }
        return best == SIZE_MAX ? 0 : static_cast<int>(best);
    }
};
```

## Embedded variant
```cpp
// Streaming thresholded accumulation: the shortest burst of at most W consecutive samples whose sum
// reaches a threshold (e.g. "enough signal energy arrived quickly enough" to wake a bigger model).
// Only the live window is buffered - a fixed ring of W samples, uint32 sum, no heap.
template <size_t W>
class ShortestBurst {
    static_assert(W >= 1 && W <= 65536, "uint32 sum of W uint16 samples must not overflow");
    uint16_t ring_[W];
    size_t head_ = 0, len_ = 0;  // oldest live sample is ring_[head_]
    uint32_t sum_ = 0;
    size_t best_ = 0;            // 0 = no qualifying window yet
    const uint32_t target_;      // >= 1

    void pop() {
        sum_ -= ring_[head_];
        head_ = (head_ + 1) % W;
        --len_;
    }

public:
    explicit ShortestBurst(uint32_t target) : target_(target) { assert(target >= 1); }

    void push(uint16_t x) {
        if (len_ == W) pop();  // windows longer than W are out of scope: drop the oldest first
        ring_[(head_ + len_) % W] = x;
        ++len_;
        sum_ += x;
        while (sum_ >= target_) {  // same two-pointer shrink as the LeetCode version
            if (best_ == 0 || len_ < best_) best_ = len_;
            pop();
        }
    }
    size_t best() const { return best_; }  // shortest qualifying length so far, 0 if none
};
```

## Complexity
- O(n) time (each element added once, removed at most once), O(1) extra space for the array version.
- Streaming variant: O(1) amortized per sample, W samples of buffer (2W bytes). The ring index uses `% W`; make
  W a power of two so it compiles to a mask.

## Pitfalls
- Not positive? Zeros are fine (sum is non-decreasing), negatives break the algorithm silently.
- Sum overflow: n * max value can exceed int; LeetCode's 10^5 * 10^4 fits, but size accumulators from bounds.
- Returning `INT_MAX`/sentinel instead of 0 when nothing qualifies.
- Ring buffer: when full, remove the oldest **before** writing the new sample, or you overwrite it before
  subtracting it from the sum.
- The per-push shortest window is not always "the shortest ending here"; only the running minimum is exact.
  Do not build a detector on the per-sample value without re-deriving the invariant.

## Interview angle (senior)
- **Why it matters:** thresholded accumulation is the heart of energy-based voice activity detection, wake gating
  (run the expensive NN only when a cheap detector fires), and event debouncing - all on streams with a fixed
  buffer.
- **LeetCode follow-up, O(n log n):** prefix sums are strictly increasing (positive values), so for each `i` binary
  search the first `j` with `P[j] >= P[i] + target`. Useful when you get many different targets over the same data.
- **"Samples are signed audio?"** Threshold on energy (`x^2`, non-negative) or absolute value, which restores
  monotonicity; each `int16^2` term can be 2^30, so a uint32 holds only 3 full-scale terms - use uint64 or pre-shift
  the samples (the classic headroom question).
- **"Fixed window instead of variable?"** A running sum with add-new/subtract-old - the boxcar filter; exact in
  integers (no drift), unlike a float running sum.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{2, 3, 1, 2, 4, 3};
    assert(s.minSubArrayLen(7, a) == 2);  // [4, 3]
    std::vector<int> b{1, 4, 4};
    assert(s.minSubArrayLen(4, b) == 1);
    std::vector<int> c{1, 1, 1, 1, 1, 1, 1, 1};
    assert(s.minSubArrayLen(11, c) == 0);  // impossible
    assert(s.minSubArrayLen(8, c) == 8);   // whole array

    std::mt19937 rng(6);
    for (int t = 0; t < 2000; ++t) {
        const size_t n = 1 + rng() % 60;
        std::vector<int> v(n);
        for (int& x : v) x = 1 + static_cast<int>(rng() % 20);
        const int target = 1 + static_cast<int>(rng() % 200);
        constexpr size_t kW = 8;
        size_t ref = 0, refW = 0;  // brute force: shortest overall, and shortest with length <= kW
        for (size_t i = 0; i < n; ++i) {
            long long sum = 0;
            for (size_t j = i; j < n; ++j)
                if ((sum += v[j]) >= target) {
                    const size_t len = j - i + 1;
                    if (ref == 0 || len < ref) ref = len;
                    if (len <= kW && (refW == 0 || len < refW)) refW = len;
                    break;
                }
        }
        assert(static_cast<size_t>(s.minSubArrayLen(target, v)) == ref);
        ShortestBurst<kW> sb(static_cast<uint32_t>(target));
        ShortestBurst<64> full(static_cast<uint32_t>(target));  // W >= n: same answer as LeetCode
        for (int x : v) {
            sb.push(static_cast<uint16_t>(x));
            full.push(static_cast<uint16_t>(x));
        }
        assert(sb.best() == refW && full.best() == ref);
    }
    puts("ok");
}
```
