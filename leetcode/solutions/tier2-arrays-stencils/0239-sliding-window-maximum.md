# 239. Sliding Window Maximum

**Difficulty:** Hard · **Pattern:** Monotonic deque · **Link:** [LeetCode 239](https://leetcode.com/problems/sliding-window-maximum/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Slide a window of width `k` across an integer array one position at a time and output the maximum inside the window
at each position. Example: `[1, 3, -1, -3, 5, 3, 6, 7], k = 3` -> `[3, 3, 5, 5, 6, 7]`.

## Key insight
- Keep a deque of candidate indices whose values are **strictly decreasing**. A new element evicts every
  smaller-or-equal element from the back: those can never be a window max again (the new one is larger and lives
  longer).
- The front is the current max; pop it when its index leaves the window.
- Each index is pushed and popped at most once -> amortized O(1) per element. This is 1D max-pooling with
  stride 1 in O(n) instead of O(nk).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <deque>
#include <random>
#include <vector>

class Solution {
public:
    std::vector<int> maxSlidingWindow(std::vector<int>& nums, int k) {  // 1 <= k <= size
        std::deque<int> dq;  // indices; their values strictly decrease front -> back
        std::vector<int> out;
        out.reserve(nums.size() - static_cast<size_t>(k) + 1);
        for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
            if (!dq.empty() && dq.front() <= i - k) dq.pop_front();          // expire: left the window
            while (!dq.empty() && nums[dq.back()] <= nums[i]) dq.pop_back();  // dominated: never a max again
            dq.push_back(i);
            if (i >= k - 1) out.push_back(nums[dq.front()]);
        }
        return out;
    }
};
```

## Embedded variant
```cpp
// Streaming 1D max-pool (stride 1) over int8 activations. Expiring before pushing means the deque never
// holds more than k entries, so a fixed ring of Cap >= k slots replaces std::deque: no heap, no
// allocator jitter, 5*Cap bytes. Values are stored alongside indices because a stream is not retained.
template <uint32_t Cap>
class WindowMax {
    static_assert(Cap != 0 && (Cap & (Cap - 1)) == 0, "Cap must be a power of two");
    static constexpr uint32_t kMask = Cap - 1;
    uint32_t idx_[Cap];
    int8_t val_[Cap];
    uint32_t head_ = 0, tail_ = 0;  // free-running counters: size = tail - head, slot = counter & kMask
    uint32_t i_ = 0, warm_ = 0, k_;

public:
    explicit WindowMax(uint32_t k) : k_(k) { assert(k >= 1 && k <= Cap); }

    // Push one sample. Returns true (and writes *out) once a full window of k samples is available.
    bool push(int8_t x, int8_t* out) {
        if (head_ != tail_ && i_ - idx_[head_ & kMask] >= k_) ++head_;  // modular diff: wrap-safe
        while (head_ != tail_ && val_[(tail_ - 1) & kMask] <= x) --tail_;
        idx_[tail_ & kMask] = i_;
        val_[tail_ & kMask] = x;
        ++tail_;
        ++i_;
        if (warm_ < k_ && ++warm_ < k_) return false;
        *out = val_[head_ & kMask];
        return true;
    }
};
```

## Complexity
- O(n) time amortized (a single push can pop up to k entries, but total pops <= n), O(k) space.
- `std::deque` allocates in chunks (512 B blocks in libstdc++) - heap traffic and non-deterministic latency; the ring
  version is a fixed 5*Cap bytes with mask arithmetic only.
- Worst-case per-sample latency is O(k) (a big value clears the queue). For hard real-time, bound k or use the
  van Herk / Gil-Werman block algorithm: ~3 comparisons per sample regardless of k, fixed cost.

## Pitfalls
- Pop with `<=` (not `<`) so equal values do not pile up; with `<` the logic stays correct but the queue grows.
- Expire before pushing to cap the queue at k entries; pushing first needs k + 1 slots.
- Store indices, not values, in the LeetCode version - you need them for expiry. In a stream you need both.
- Index counters wrap after 2^32 samples on a long-running device; compare with modular difference
  `i - idx >= k`, never `idx <= i - k` (which breaks at wrap and underflows for i < k).
- `nums.size() - k + 1` with `k > size` underflows; LeetCode guarantees `k <= size`, production code must check.

## Interview angle (senior)
- **Why it matters:** this is max-pooling over a time series (keyword-spotting features, 1D CNN on IMU data) and
  also the core of morphological dilation in image pipelines. The ring buffer + monotonic queue is how you do it
  on a stream with no heap.
- **"2D max-pool k x k, stride 1?"** Separable: max over rows, then over columns of the row-max result -
  O(HW) independent of k, with one row-sized intermediate buffer.
- **"Typical CNN pooling is 2x2 or 3x3 with stride 2."** Then just compute it directly with SIMD `vmax` - the deque's
  bookkeeping costs more than k-1 comparisons. The deque wins for large k (long windows, envelope detectors).
- **"Min too?"** Two queues (one increasing). **Sliding median?** Two heaps or an order-statistic structure;
  for int8, a 256-bin histogram with a moving pointer is O(1) amortized and tiny.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{1, 3, -1, -3, 5, 3, 6, 7};
    assert((s.maxSlidingWindow(a, 3) == std::vector<int>{3, 3, 5, 5, 6, 7}));
    std::vector<int> one{1};
    assert((s.maxSlidingWindow(one, 1) == std::vector<int>{1}));
    std::vector<int> dec{9, 8, 7, 6, 5};  // worst case for queue length: all k entries kept
    assert((s.maxSlidingWindow(dec, 5) == std::vector<int>{9}));
    assert((s.maxSlidingWindow(dec, 2) == std::vector<int>{9, 8, 7, 6}));

    std::mt19937 rng(8);
    for (int t = 0; t < 1000; ++t) {
        const size_t n = 1 + rng() % 80;
        const uint32_t k = 1 + static_cast<uint32_t>(rng() % std::min<size_t>(n, 16));  // k <= Cap = 16
        std::vector<int> v(n);
        for (int& x : v) x = static_cast<int>(rng() % (t % 2 ? 5 : 256)) - (t % 2 ? 2 : 128);  // ties + full range
        std::vector<int> ref;
        for (size_t i = 0; i + k <= n; ++i) ref.push_back(*std::max_element(v.begin() + static_cast<long>(i),
                                                                            v.begin() + static_cast<long>(i + k)));
        assert(s.maxSlidingWindow(v, static_cast<int>(k)) == ref);

        WindowMax<16> wm(k);
        std::vector<int> got;
        int8_t m;
        for (int x : v)
            if (wm.push(static_cast<int8_t>(x), &m)) got.push_back(m);
        assert(got == ref);
    }
    puts("ok");
}
```
