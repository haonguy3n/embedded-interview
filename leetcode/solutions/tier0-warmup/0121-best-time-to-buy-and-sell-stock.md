# 121. Best Time to Buy and Sell Stock

**Difficulty:** Easy · **Pattern:** Single pass / running minimum · **Link:** [LeetCode 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You get a sequence of daily prices. Choose one day to buy and a strictly later day to sell so that the gain is as large
as possible; if no gain is possible, the answer is 0.
Example: `[7, 1, 5, 3, 6, 4]` -> buy at 1, sell at 6 -> `5`.

## Key insight
- The best sale on day `i` pairs with the lowest price seen *before or on* day `i`.
- So keep a running minimum and a running best gain: one pass, two scalars, no look-back.
- This is exactly a streaming operator: each sample is consumed once and can be discarded - ideal for sensor data.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <climits>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    int maxProfit(std::vector<int>& prices) {
        int lo = INT_MAX, best = 0;
        for (int p : prices) {
            lo = std::min(lo, p);
            best = std::max(best, p - lo);  // p >= lo here and prices are >= 0: no overflow
        }
        return best;
    }
};
```

## Embedded variant
Two forms: a raw `pointer + length` batch call, and a push-style streaming state that can sit in an ISR or DMA
half-transfer callback. For arbitrary signed `int32` samples the rise `p - lo` can reach `2^32 - 1`, which does not fit
in `int32_t` - but when `p >= lo` it always fits in `uint32_t`, and unsigned subtraction is exact modulo 2^32.
```cpp
// Largest rise max(a[j] - a[i]) for i <= j over arbitrary int32 samples; 0 if the sequence never rises.
struct MaxRise {
    std::int32_t lo = INT32_MAX;
    std::uint32_t best = 0;

    void push(std::int32_t p) {
        if (p < lo) { lo = p; return; }
        // p >= lo, so the true difference is in [0, 2^32): modular unsigned subtraction is exact.
        const std::uint32_t rise = static_cast<std::uint32_t>(p) - static_cast<std::uint32_t>(lo);
        if (rise > best) best = rise;
    }
};

inline std::uint32_t max_rise(const std::int32_t* a, std::size_t n) {
    MaxRise s;
    for (std::size_t i = 0; i < n; ++i) s.push(a[i]);
    return s.best;
}
```

## Complexity
- O(n) time, O(1) space. One sequential read of the input: memory-bandwidth bound, prefetch-friendly.
- Streaming state is 8 bytes; there is no buffer at all, so latency per sample is constant.

## Pitfalls
- Tracking the global max and global min separately is wrong: the max must come *after* the min.
- `INT_MAX` as the initial minimum is fine; initializing `lo = prices[0]` crashes on an empty vector.
- Signed difference of two general `int32` values overflows (UB). Use `int64_t` or the unsigned trick above.
- Returning a negative answer: the problem says return 0 if you cannot profit; `best` starting at 0 handles it.

## Interview angle (senior)
- This is "max drawup" / running-extreme tracking, the same shape as peak detection, min/max calibration, or an
  activation-range observer used for post-training quantization (track running min/max per tensor, then derive
  scale and zero point). Interviewers like the leap from "stock" to "calibration observer".
- Follow-up: *multiple transactions (LC 122)?* Sum every positive day-to-day delta.
- Follow-up: *at most k transactions?* DP with `O(k)` state per step - still streaming.
- Follow-up: *can the ISR and the main loop share `MaxRise`?* Not safely as-is: two 32-bit fields are not updated
  atomically. Either do all pushes in one context, disable interrupts around the read, or double-buffer a snapshot.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
int main() {
    Solution s;
    std::vector<int> a{7, 1, 5, 3, 6, 4}, b{7, 6, 4, 3, 1}, c{5}, d{}, e{2, 4, 1};
    assert(s.maxProfit(a) == 5);
    assert(s.maxProfit(b) == 0);
    assert(s.maxProfit(c) == 0);
    assert(s.maxProfit(d) == 0);
    assert(s.maxProfit(e) == 2);  // later lower min must not beat the earlier pair

    const std::int32_t x[] = {INT32_MIN, 0, INT32_MAX};
    assert(max_rise(x, 3) == 0xFFFFFFFFu);  // full 32-bit span, no signed overflow
    const std::int32_t y[] = {-5, -10, -3, -20, -19};
    assert(max_rise(y, 5) == 7);
    assert(max_rise(y, 0) == 0);
    const std::int32_t z[] = {INT32_MAX, INT32_MIN};
    assert(max_rise(z, 2) == 0);
    puts("ok");
}
```
