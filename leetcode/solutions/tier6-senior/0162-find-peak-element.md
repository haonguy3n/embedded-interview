# 162. Find Peak Element

**Difficulty:** Medium · **Pattern:** Binary search on slope · **Link:** [LeetCode 162](https://leetcode.com/problems/find-peak-element/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Return the index of any element strictly greater than its neighbors, treating positions outside the array as minus
infinity. Adjacent elements are never equal. Must run in O(log n).
Example: `[1, 2, 1, 3, 5, 6, 4]` -> `1` or `5` (both are peaks).

## Key insight
- Look at the slope at `mid`: if `a[mid] < a[mid+1]` the sequence is rising, and since the right boundary is minus
  infinity, some peak must exist in `(mid, hi]`. Otherwise it is falling (or `mid` is a peak), so a peak exists in
  `[lo, mid]`.
- The array is not sorted, but the *existence guarantee* on one side is enough for binary search. Invariant: the
  range `[lo, hi]` always contains a peak.
- Using `mid` and `mid + 1` (never `mid - 1`) with `lo < hi` means `mid + 1` is always in range.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    int findPeakElement(std::vector<int>& nums) {
        int lo = 0, hi = static_cast<int>(nums.size()) - 1;
        while (lo < hi) {
            const int mid = lo + (hi - lo) / 2;  // mid < hi, so mid + 1 is valid
            if (nums[mid] < nums[mid + 1]) lo = mid + 1;  // rising: peak to the right
            else hi = mid;                                 // falling: peak at mid or left
        }
        return lo;
    }
};
```

## Embedded variant
Real sensor peak detection (heartbeat in PPG, steps in an accelerometer magnitude, keyword-spotting score peaks)
is streaming and noisy: plateaus exist, many tiny local maxima exist, and you cannot binary search the future. A
causal detector: report a local maximum only if it exceeds a threshold and at least `refractory` samples have passed
since the previous reported peak. One-sample latency, O(1) state, int16 samples.
```cpp
class PeakDetector {
    int16_t prev2_ = INT16_MIN, prev1_ = INT16_MIN;
    uint32_t t_ = 0;               // index of the next incoming sample
    uint32_t last_peak_ = 0;
    bool have_peak_ = false;
    const int16_t threshold_;
    const uint32_t refractory_;
public:
    PeakDetector(int16_t threshold, uint32_t refractory) : threshold_(threshold), refractory_(refractory) {}

    // Feed one sample. If the PREVIOUS sample was an accepted peak, writes its index and returns true.
    bool push(int16_t x, uint32_t* peak_idx) {
        bool hit = false;
        const uint32_t cand = t_ - 1;  // index of prev1_ (only meaningful when t_ >= 1)
        // Rising edge strict, falling edge non-strict: a flat top reports once, at its first sample.
        if (t_ >= 1 && prev1_ > prev2_ && prev1_ >= x && prev1_ >= threshold_ &&
            (!have_peak_ || cand - last_peak_ >= refractory_)) {
            last_peak_ = cand;
            have_peak_ = true;
            *peak_idx = cand;
            hit = true;
        }
        prev2_ = prev1_;
        prev1_ = x;
        ++t_;
        return hit;
    }
};
```

## Complexity
- Binary search: O(log n) time, O(1) space; about log2(n) cache misses on a large array.
- Streaming detector: O(1) per sample, a handful of bytes of state - fits in an ISR or a DMA callback.

## Pitfalls
- `while (lo <= hi)` with `hi = mid` loops forever; this template needs `lo < hi`.
- Comparing with `nums[mid - 1]` needs extra bounds checks; `mid + 1` is always valid because `mid < hi`.
- The problem guarantees no equal neighbors. With plateaus the slope test is ambiguous and the O(log n) guarantee
  is lost (a flat array hides a peak anywhere) - say this when asked about real data.
- `lo + (hi - lo) / 2` instead of `(lo + hi) / 2` - habit that matters when indices are near INT_MAX.

## Interview angle (senior)
- The lesson is "binary search needs a monotone *predicate*, not a sorted array". Same template: first bad firmware
  build (`git bisect`), minimum feasible buffer size, largest batch that fits in SRAM.
- Follow-up: *2D peak (LeetCode 1901)?* Binary search on columns: find the max of the middle column, move toward the
  larger horizontal neighbor. O(m log n).
- Follow-up: *real signals?* Filter first (moving average / band-pass), then detect with threshold + refractory
  period + hysteresis; binary search on raw noisy data finds a meaningless local bump.
- Follow-up: *argmax over logits?* That is a global max, needs O(n) - peak finding is only for *a* local maximum.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
static bool is_peak(const std::vector<int>& a, int i) {
    const int n = static_cast<int>(a.size());
    return (i == 0 || a[i] > a[i - 1]) && (i == n - 1 || a[i] > a[i + 1]);
}

int main() {
    Solution s;
    std::vector<std::vector<int>> cases = {
        {1}, {1, 2}, {2, 1}, {1, 2, 3, 1}, {1, 2, 1, 3, 5, 6, 4}, {5, 4, 3, 2, 1}, {1, 2, 3, 4, 5},
        {-2147483647 - 1, 2147483647}, {3, 1, 2},
    };
    for (auto& v : cases) assert(is_peak(v, s.findPeakElement(v)));

    PeakDetector pd(/*threshold=*/100, /*refractory=*/3);
    const int16_t sig[] = {0, 50, 200, 80, 150, 90, 0, 300, 310, 310, 50, 20, 99, 10, 0};
    // idx:                0   1   2   3    4   5  6    7    8    9  10  11  12  13  14
    // 2: accepted. 4: local max but only 2 samples after 2 (refractory). 8: flat top, reported once at its
    // first sample. 12: below threshold.
    uint32_t peaks[8];
    size_t np = 0;
    uint32_t p;
    for (int16_t x : sig)
        if (pd.push(x, &p)) peaks[np++] = p;
    assert(np == 2 && peaks[0] == 2 && peaks[1] == 8);
    puts("ok");
}
```
