# 42. Trapping Rain Water

**Difficulty:** Hard · **Pattern:** Prefix max / two pointers · **Link:** [LeetCode 42](https://leetcode.com/problems/trapping-rain-water/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
An elevation profile of unit-width bars is given as non-negative heights. After rain, water collects in the dips;
return the total amount held. Example: `[4, 2, 0, 3, 2, 5]` -> `9`.

## Key insight
- Water above column i = `min(max height to its left, max height to its right) - h[i]` (both maxima inclusive).
- **Two-pass:** precompute the right-max (suffix) array, then sweep left-to-right with a running left max.
- **One-pass two pointers:** whichever side currently has the lower wall is the bottleneck; its level equals its
  own running max because the other side is known to be at least as tall. Advance that side.
- **Peak split (variant):** the global max bounds both sides, so each half needs only one running max.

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
    // One pass, O(1) extra space: two pointers.
    int trap(std::vector<int>& height) {
        if (height.size() < 3) return 0;
        size_t l = 0, r = height.size() - 1;
        int lmax = 0, rmax = 0, water = 0;
        while (l < r) {
            // The lower side is the bottleneck: its water level is fully determined by its own running max,
            // because the opposite side is already known to have a wall at least that tall.
            if (height[l] < height[r]) {
                lmax = std::max(lmax, height[l]);
                water += lmax - height[l++];
            } else {
                rmax = std::max(rmax, height[r]);
                water += rmax - height[r--];
            }
        }
        return water;
    }

    // Two passes with a suffix-max array: easiest to reason about, but n extra ints of memory traffic.
    static int trapPrefixMax(const std::vector<int>& h) {
        const size_t n = h.size();
        if (n < 3) return 0;
        std::vector<int> rmax(n);
        rmax[n - 1] = h[n - 1];
        for (size_t i = n - 1; i-- > 0;) rmax[i] = std::max(rmax[i + 1], h[i]);  // backward pass
        int lmax = 0, water = 0;
        for (size_t i = 0; i < n; ++i) {  // forward pass
            lmax = std::max(lmax, h[i]);
            water += std::min(lmax, rmax[i]) - h[i];
        }
        return water;
    }
};
```

## Embedded variant
```cpp
// Peak split: the global maximum is a wall for both sides, so left of it the level is just the running
// max from the left, and right of it the running max from the right. O(1) space like two pointers, but
// every loop is a plain forward/backward stream with a predictable branch structure (vectorizable as a
// max-scan), instead of a data-dependent choice of side on each step.
uint64_t trap_peak_split(const uint16_t* h, size_t n) {
    if (n < 3) return 0;
    size_t peak = 0;
    for (size_t i = 1; i < n; ++i)
        if (h[i] > h[peak]) peak = i;
    uint64_t water = 0;
    uint16_t level = 0;
    for (size_t i = 0; i < peak; ++i) {
        level = std::max(level, h[i]);
        water += static_cast<uint32_t>(level - h[i]);
    }
    level = 0;
    for (size_t i = n - 1; i > peak; --i) {
        level = std::max(level, h[i]);
        water += static_cast<uint32_t>(level - h[i]);
    }
    return water;
}
```

## Complexity
| Version | Time | Extra space | Memory traffic (reads/writes of n-sized arrays) |
|---|---|---|---|
| Left-max + right-max arrays | O(n) | 2n | read h 3x, write 2 arrays, read 2 arrays |
| Suffix-max + running left max | O(n) | n | read h 2x, write 1 array, read it once |
| Two pointers | O(n) | O(1) | read h once (two converging streams) |
| Peak split | O(n) | O(1) | read h twice (one full scan for the peak, then one split sweep) |

On an MCU the extra array is the real cost: n ints of SRAM you may not have. On a cached core, two pointers
is minimal traffic but has an unpredictable branch per element; peak split reads twice but each loop is a
predictable stream, and the running max is a scan that SIMD handles well. Measure; do not assume.

## Pitfalls
- Using exclusive maxima and forgetting to clamp negatives - with inclusive maxima `level - h[i] >= 0` always.
- Two pointers: advance the side whose current wall is lower (`height[l] < height[r]`). Any other rule can break
  the invariant "the far side has a wall at least this tall", and the running max of the wrong side is then used.
- `size() - 1` on an empty vector wraps; guard `n < 3` (nothing can be trapped with fewer than 3 bars).
- Total water can reach `n * max_h` - 2 * 10^9 at LeetCode bounds, just under INT_MAX; use 64-bit elsewhere.
- Reverse loop over `size_t`: write `for (i = n - 1; i-- > 0;)` or loop down to `> peak`; `i >= 0` never ends.

## Interview angle (senior)
- **Why it matters:** this is a prefix-scan (running max) problem - the same primitive as cumulative sums in
  integral images, running max in pooling, and the max-subtraction pass of softmax. The senior discussion is
  about **memory passes and footprint**, not asymptotics: all four versions are O(n).
- **"Streaming input that you cannot rewind?"** You must buffer until a wall at least as tall as the current left
  max arrives (or use a monotonic stack); worst case O(n) memory for a descending profile.
- **"2D version (LeetCode 407)?"** Heap-based flood from the boundary inward (Dijkstra-like), O(RC log RC).
- **"Parallelize?"** Split the array into chunks, compute per-chunk max, then a prefix/suffix max over chunk maxima
  gives every chunk its boundary levels - classic two-level scan.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1};
    assert(s.trap(a) == 6 && Solution::trapPrefixMax(a) == 6);
    std::vector<int> b{4, 2, 0, 3, 2, 5};
    assert(s.trap(b) == 9 && Solution::trapPrefixMax(b) == 9);
    std::vector<int> c{5, 4, 3};  // monotone: holds nothing
    assert(s.trap(c) == 0);
    std::vector<int> e;
    assert(s.trap(e) == 0 && Solution::trapPrefixMax(e) == 0 && trap_peak_split(nullptr, 0) == 0);

    std::mt19937 rng(4);
    for (int t = 0; t < 2000; ++t) {
        const size_t n = rng() % 60;
        std::vector<int> v(n);
        std::vector<uint16_t> v16(n);
        for (size_t i = 0; i < n; ++i) v16[i] = static_cast<uint16_t>(v[i] = static_cast<int>(rng() % 12));
        long long ref = 0;  // brute force: level at i = min(max left incl i, max right incl i)
        for (size_t i = 0; i < n; ++i) {
            const int L = *std::max_element(v.begin(), v.begin() + static_cast<long>(i) + 1);
            const int R = *std::max_element(v.begin() + static_cast<long>(i), v.end());
            ref += std::min(L, R) - v[i];
        }
        assert(s.trap(v) == ref && Solution::trapPrefixMax(v) == ref);
        assert(trap_peak_split(v16.data(), n) == static_cast<uint64_t>(ref));
    }
    puts("ok");
}
```
