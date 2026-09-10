# 84. Largest Rectangle in Histogram

**Difficulty:** Hard · **Pattern:** Monotonic stack (sentinel trick) · **Link:** [LeetCode 84](https://leetcode.com/problems/largest-rectangle-in-histogram/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You get a row of adjacent bars of width 1 and non-negative heights. Find the area of the biggest
axis-aligned rectangle that fits entirely under the bars.
Example: `[2,1,5,6,2,3]` -> `10` (bars 5 and 6, height 5, width 2).

## Key insight
- For each bar, the best rectangle using that bar as the *shortest* one spans from the first shorter bar on
  the left to the first shorter bar on the right. Area = `h[i] * (right - left - 1)`.
- Keep a stack of indices with increasing heights. When a bar at `i` is not taller than the stack top, the
  top has just found its right boundary (`i`), and the element beneath it on the stack is its left boundary.
- **Sentinel trick:** run the loop to `i == n` with a virtual bar of height 0. It pops everything left on the
  stack, so there is no separate "drain the stack" loop and no duplicated area code.
- Each index is pushed and popped once -> O(n).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    int largestRectangleArea(std::vector<int>& heights) {
        const int n = static_cast<int>(heights.size());
        std::vector<int> st;              // indices, heights strictly increasing
        st.reserve(n + 1);
        long long best = 0;
        // i == n acts as a sentinel bar of height 0: it flushes the whole stack.
        for (int i = 0; i <= n; ++i) {
            const int h = (i == n) ? 0 : heights[i];
            while (!st.empty() && heights[st.back()] >= h) {
                const long long top = heights[st.back()];
                st.pop_back();
                // Bar `top` extends from (new stack top + 1) to (i - 1).
                const int left = st.empty() ? -1 : st.back();
                best = std::max(best, top * (i - left - 1));
            }
            st.push_back(i);
        }
        return static_cast<int>(best);   // LeetCode guarantees it fits in int
    }
};
```

## Embedded variant
No allocation: caller owns the stack scratch (worst case `n` entries for a monotonically increasing
profile). Width-bounded types make overflow reasoning explicit.
```cpp
#include <cstddef>
#include <cstdint>

// Embedded variant: caller supplies scratch for the stack (no heap), uint16 heights
// (e.g. a column-occupancy profile of a binary mask), uint32 result cannot overflow
// for n <= 65535: 65535 * 65535 < 2^32.
inline uint32_t largest_rect_u16(const uint16_t* h, uint16_t n, uint16_t* stack_scratch) {
    uint32_t best = 0;
    uint32_t sp = 0;                        // stack pointer into stack_scratch
    for (uint32_t i = 0; i <= n; ++i) {
        const uint16_t cur = (i == n) ? 0 : h[i];
        while (sp > 0 && h[stack_scratch[sp - 1]] >= cur) {
            const uint32_t top = h[stack_scratch[--sp]];
            const uint32_t left_plus_1 = (sp == 0) ? 0 : stack_scratch[sp - 1] + 1u;
            const uint32_t area = top * (i - left_plus_1);
            if (area > best) best = area;
        }
        if (i < n) stack_scratch[sp++] = static_cast<uint16_t>(i);
    }
    return best;
}
```

## Complexity
- Time O(n): every index is pushed once and popped once (amortized argument - the inner `while` is not
  O(n) per iteration in total).
- Space O(n) for the stack worst case (increasing heights). Access pattern is a linear scan plus a LIFO
  that stays hot in L1/TCM.

## Pitfalls
- `height * width` can exceed `int` in general (`1e5 * 1e5`); do the product in 64 bits. LeetCode bounds
  the answer to int, but say it out loud.
- Using `>` vs `>=` in the pop condition: both are correct. With `>=`, equal bars pop early with an
  under-estimated width, but the last equal bar still gets the full width - be ready to argue why.
- Forgetting the left boundary when the stack becomes empty: width is then `i` (left = -1).
- Without the sentinel, forgetting to drain the stack at the end misses increasing tails like `[1,2,3]`.

## Interview angle (senior)
- **Where it shows up:** largest free rectangle in an occupancy grid / binary mask (LeetCode 85 runs this
  per row on a running column-height profile, O(rows*cols)), largest contiguous free region in a 2D
  scratch buffer, max-area box in a segmentation mask for a crop before a second-stage model.
- **Monotonic stack family:** next-smaller / next-greater element, stock span, sliding window max
  (deque version). Interviewers often chain: "now do it for a 2D binary matrix" (LC 85).
- **Follow-up: streaming?** Heights arrive one per sample: the stack is exactly the online state; areas
  for popped bars are final when popped. Memory is bounded by the longest increasing run.
- **Follow-up: fixed memory?** With the `>=` pop the stack holds strictly increasing heights, so its depth
  is bounded by the number of distinct heights: for `uint8` heights, at most 256 entries regardless of n.
- **Divide and conquer** (split at the minimum) is O(n log n) average but O(n^2) on sorted input - a good
  contrast to show why the stack is preferred.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

static int brute(const std::vector<int>& h) {
    long long best = 0;
    for (size_t i = 0; i < h.size(); ++i) {
        long long mn = h[i];
        for (size_t j = i; j < h.size(); ++j) {
            mn = std::min<long long>(mn, h[j]);
            best = std::max(best, mn * static_cast<long long>(j - i + 1));
        }
    }
    return static_cast<int>(best);
}

int main() {
    Solution s;
    std::vector<int> a{2, 1, 5, 6, 2, 3};
    assert(s.largestRectangleArea(a) == 10);
    std::vector<int> b{2, 4};
    assert(s.largestRectangleArea(b) == 4);
    std::vector<int> one{7};
    assert(s.largestRectangleArea(one) == 7);
    std::vector<int> zeros{0, 0, 0};
    assert(s.largestRectangleArea(zeros) == 0);
    std::vector<int> flat(5, 3);                 // equal heights: 15
    assert(s.largestRectangleArea(flat) == 15);
    std::vector<int> inc{1, 2, 3, 4, 5};         // 3*3 = 9
    assert(s.largestRectangleArea(inc) == 9);

    std::mt19937 rng(42);
    uint16_t scratch[64];
    for (int t = 0; t < 2000; ++t) {
        std::vector<int> v(rng() % 40);
        std::vector<uint16_t> v16(v.size());
        for (size_t i = 0; i < v.size(); ++i) { v[i] = rng() % 10; v16[i] = static_cast<uint16_t>(v[i]); }
        const int want = brute(v);
        assert(s.largestRectangleArea(v) == want);
        assert(largest_rect_u16(v16.data(), static_cast<uint16_t>(v16.size()), scratch) ==
               static_cast<uint32_t>(want));
    }
    puts("ok");
}
```
