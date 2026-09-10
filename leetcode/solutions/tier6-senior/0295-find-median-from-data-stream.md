# 295. Find Median from Data Stream

**Difficulty:** Hard · **Pattern:** Two heaps (streaming order statistic) · **Link:** [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Build a structure that ingests integers one at a time and can report, at any moment, the median of all
values seen so far (mean of the two middle values when the count is even).
Example: add 1, add 2 -> median 1.5; add 3 -> median 2.

## Key insight
- Split the data into a lower half (max-heap) and an upper half (min-heap). The median lives at the heap
  tops, so a query is O(1) and an insert is O(log n).
- Maintain two invariants after every insert: sizes differ by at most one (lower half takes the extra),
  and every element of the lower half is <= every element of the upper half.
- **Embedded twist:** real devices want a *sliding-window* median over bounded-range data (uint8 pixels,
  ADC codes). Then a 256-bin histogram beats heaps: O(1) insert/evict, and the median pointer moves by a
  few bins per sample (Huang's median filter). No heap allocation, deterministic memory.

## Solution (C++, LeetCode signature)
```cpp
#include <functional>
#include <queue>
#include <vector>

class MedianFinder {
    // lo: max-heap with the smaller half; hi: min-heap with the larger half.
    // Invariant: lo.size() == hi.size() or lo.size() == hi.size() + 1, and max(lo) <= min(hi).
    std::priority_queue<int> lo;
    std::priority_queue<int, std::vector<int>, std::greater<int>> hi;

public:
    MedianFinder() = default;

    void addNum(int num) {
        if (lo.empty() || num <= lo.top()) lo.push(num);
        else                               hi.push(num);
        // Rebalance so lo holds the extra element when the count is odd.
        if (lo.size() > hi.size() + 1) { hi.push(lo.top()); lo.pop(); }
        else if (hi.size() > lo.size()) { lo.push(hi.top()); hi.pop(); }
    }

    double findMedian() const {
        if (lo.size() > hi.size()) return lo.top();
        // Promote before adding: lo.top() + hi.top() can overflow int.
        return (static_cast<double>(lo.top()) + hi.top()) / 2.0;
    }
};
```

## Embedded variant
Sliding-window median for `uint8` data: counting-sort median maintained incrementally. `below` counts
samples strictly less than `med`; the median is the unique value whose bin straddles rank `k`.
```cpp
#include <array>
#include <cstddef>
#include <cstdint>

// Embedded variant: sliding-window median of uint8 samples (pixels, quantized sensor
// codes). Huang-style histogram filter: 256 counters + a ring buffer, no heap, and the
// median pointer moves only a little per sample instead of re-sorting the window.
template <std::size_t W>
class HistMedianU8 {
    static_assert(W > 0 && W <= 65535, "counts are uint16");
    std::array<uint16_t, 256> cnt{};  // histogram of the current window
    std::array<uint8_t, W> ring{};    // last W samples, oldest at `head` when full
    std::size_t head = 0, n = 0;
    int med = 0;                      // current (lower) median value
    std::size_t below = 0;            // number of window samples < med

public:
    // Push a sample; returns the lower median of the (up to W) most recent samples.
    uint8_t push(uint8_t v) {
        if (n == W) {                 // evict the oldest sample
            const uint8_t old = ring[head];
            --cnt[old];
            if (old < med) --below;
        } else {
            ++n;
        }
        ring[head] = v;
        head = (head + 1 == W) ? 0 : head + 1;
        ++cnt[v];
        if (v < med) ++below;

        // Median = smallest m with below(m) <= k < below(m) + cnt[m], k = (n-1)/2.
        const std::size_t k = (n - 1) / 2;
        while (below > k)              { --med; below -= cnt[med]; }
        while (below + cnt[med] <= k)  { below += cnt[med]; ++med; }
        return static_cast<uint8_t>(med);
    }
};
```

## Complexity
- Two heaps: `addNum` O(log n), `findMedian` O(1), space O(n). `priority_queue` on `vector` is contiguous,
  but each push/pop touches log n cache lines at large n.
- Histogram filter: O(1) push/evict plus pointer walk; the walk is amortized small for natural signals and
  bounded by 256 steps worst case. Memory: 512 B histogram + W B ring, fixed at compile time.
- Naive sliding median (copy + `nth_element` per sample) is O(W) per sample; a sorted window with
  insertion/erase is O(W) memmove - fine for W <= 16, the histogram wins beyond that.

## Pitfalls
- `(lo.top() + hi.top()) / 2` overflows `int` for large values - promote to double (or int64) first.
- Integer division `/ 2` instead of `/ 2.0` silently truncates the even-count median.
- Rebalancing only one direction: the insert can unbalance either heap.
- Histogram filter: evict the old sample *before* recomputing the median, and adjust `below` for both the
  evicted and the inserted value relative to the current `med`.
- `uint16_t` counters limit W to 65535 - static_assert it.

## Interview angle (senior)
- **Why a median at the edge:** median filters remove salt-and-pepper noise from images and spike noise
  from IMU/ADC streams without smearing edges (unlike a mean). Also used for robust statistics in
  calibration: median of activations when picking quantization ranges is outlier-resistant.
- **2D median filter (3x3, 5x5):** per-pixel sorting networks for small kernels (3x3 median in 19
  compare-exchanges, branch-free, SIMD-friendly); for large kernels use column histograms and
  add/subtract whole columns when sliding (Perreault-Hebert: O(1) per pixel in kernel size).
- **Follow-up: 99% of values in [0,100]?** Histogram for the dense range + two overflow counters (or small
  heaps) for the tails; median almost always lands in the histogram.
- **Follow-up: sliding window with arbitrary ints (LC 480)?** Two multisets with lazy deletion, or an
  order-statistic tree; the histogram trick needs a bounded domain.
- **Follow-up: approximate quantiles in bounded memory?** P^2 algorithm (5 markers), t-digest, or a
  fixed-bin histogram over the known quantizer range - exactly what calibration tools do for int8 scales.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <climits>
#include <cstdio>
#include <deque>
#include <random>

int main() {
    MedianFinder m;
    m.addNum(1); m.addNum(2);
    assert(m.findMedian() == 1.5);
    m.addNum(3);
    assert(m.findMedian() == 2.0);

    MedianFinder big;                      // overflow guard
    big.addNum(INT_MAX); big.addNum(INT_MAX);
    assert(big.findMedian() == static_cast<double>(INT_MAX));
    big.addNum(INT_MIN); big.addNum(INT_MIN);
    assert(big.findMedian() == -0.5);

    std::mt19937 rng(7);
    MedianFinder r;
    std::vector<int> all;
    for (int i = 0; i < 200; ++i) {   // O(n^2 log n) brute check, keep n small
        const int x = static_cast<int>(rng() % 2001) - 1000;
        r.addNum(x); all.push_back(x);
        std::vector<int> s = all; std::sort(s.begin(), s.end());
        const size_t c = s.size();
        const double want = (c % 2) ? s[c / 2] : (s[c / 2 - 1] + static_cast<double>(s[c / 2])) / 2.0;
        assert(r.findMedian() == want);
    }

    // Sliding uint8 median vs. brute force, including a biased stream (many duplicates).
    HistMedianU8<7> f;
    std::deque<uint8_t> win;
    for (int i = 0; i < 5000; ++i) {
        const uint8_t v = (i % 3 == 0) ? static_cast<uint8_t>(rng()) : static_cast<uint8_t>(rng() % 4 + 100);
        win.push_back(v);
        if (win.size() > 7) win.pop_front();
        std::vector<uint8_t> s(win.begin(), win.end());
        std::sort(s.begin(), s.end());
        assert(f.push(v) == s[(s.size() - 1) / 2]);
    }
    HistMedianU8<1> one;
    assert(one.push(0) == 0 && one.push(255) == 255 && one.push(3) == 3);
    puts("ok");
}
```
