# 2090. K Radius Subarray Averages

**Difficulty:** Medium · **Pattern:** Sliding window / moving-average FIR · **Link:** [LeetCode 2090](https://leetcode.com/problems/k-radius-subarray-averages/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
For each index `i`, output the integer (truncated) average of the `2k + 1` elements centered at `i`, or `-1` if that
window would run off either end of the array. Example: `nums = [7,4,3,9,1,8,5,2,6], k = 3` ->
`[-1,-1,-1,5,4,4,-1,-1,-1]` (e.g. index 3: (7+4+3+9+1+8+5)/7 = 37/7 = 5).

## Key insight
- A centered moving average is a length-`W = 2k+1` box FIR filter. Keep a running sum: add the sample entering the
  window, subtract the one leaving. O(1) per output regardless of `k`.
- Values are up to 1e5 and `W` up to ~2e5, so the window sum reaches ~2e10: **it overflows int32**. Use `int64_t`.
- If `W > n`, every output is `-1` (also guards the `k` up to 1e5 case where `2k+1` itself is large).

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    std::vector<int> getAverages(std::vector<int>& nums, int k) {
        const int n = static_cast<int>(nums.size());
        std::vector<int> out(n, -1);
        const int64_t w = 2LL * k + 1;
        if (w > n) return out;
        int64_t sum = 0;
        for (int i = 0; i < w; ++i) sum += nums[i];
        for (int c = k; c + k < n; ++c) {  // c = window center
            out[c] = static_cast<int>(sum / w);
            if (c + k + 1 < n) sum += nums[c + k + 1] - nums[c - k];  // slide right by one
        }
        return out;
    }
};
```

## Embedded variant
Streaming version for a sensor pipeline: samples arrive one at a time (ADC ISR / DMA half-transfer callback), there
is no array to index into, and memory is a fixed ring of the last `W` samples. Output is delayed by `k` samples (a
centered filter is non-causal - you can only emit the average for sample `t - k` at time `t`). Int16 samples, int32
accumulator is enough when `W * 32768 < 2^31` (W < 65536), checked at compile time.
```cpp
template <size_t W>  // window length (2k+1 for the centered filter)
class MovingAverage {
    static_assert(W > 0 && W < 65536, "int32 accumulator of int16 samples needs W * 2^15 < 2^31");
    int16_t ring_[W] = {};
    size_t head_ = 0;   // next slot to overwrite (= oldest sample once full)
    size_t count_ = 0;
    int32_t sum_ = 0;
public:
    // Push one sample. Returns true and writes the window average (truncated toward zero) once W samples are in.
    bool push(int16_t x, int16_t* avg) {
        if (count_ == W) sum_ -= ring_[head_];  // evict the oldest
        else ++count_;
        ring_[head_] = x;
        sum_ += x;
        head_ = (head_ + 1 == W) ? 0 : head_ + 1;  // no modulo: W need not be a power of two
        if (count_ < W) return false;
        *avg = static_cast<int16_t>(sum_ / static_cast<int32_t>(W));
        return true;
    }
};
```

## Complexity
- O(n) time, O(1) extra (besides the output). Each input is read twice (enter and leave); perfectly sequential.
- Streaming: O(1) per sample, `W * 2` bytes of ring + 4-byte accumulator. One division per output: for
  power-of-two `W` it is a shift (careful: arithmetic shift rounds toward -inf, `/` truncates toward 0); otherwise
  multiply by a precomputed reciprocal in Q-format.

## Pitfalls
- `int sum`: overflows for large `k` (values up to 1e5 times a window of 2e5 + 1). `2 * k + 1` fits in `int` here,
  but compute window sizes in 64-bit out of habit.
- Off-by-one on which index leaves: when the center moves from `c` to `c+1`, `nums[c-k]` leaves and `nums[c+k+1]`
  enters.
- Reading `nums[c + k + 1]` on the last window - guard it.
- `k = 0` must return the input unchanged.
- Integer moving averages drift if you update the sum with *rounded* values; always accumulate raw samples.

## Interview angle (senior)
- This is the cheapest low-pass filter: a boxcar FIR with all taps 1/W. Its frequency response is a sinc with nulls
  at multiples of `fs/W` - pick `W` so a null lands on mains hum (e.g. 50 Hz at fs = 1 kHz -> W = 20).
- Follow-up: *cascaded moving averages?* Two passes approximate a triangle, three approximate a Gaussian - this is
  how CIC decimators in audio/PDM microphone front ends work (integrators + combs, no multipliers).
- Follow-up: *float running sum?* Accumulated rounding error drifts over millions of samples; recompute the sum
  periodically or use integers (exact) - another reason fixed-point wins here.
- Follow-up: *EMA instead?* `y += (x - y) >> s` needs one state word instead of a W-sample ring, but it is IIR (infinite
  memory, non-linear phase).

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<int> a{7, 4, 3, 9, 1, 8, 5, 2, 6};
    assert((s.getAverages(a, 3) == std::vector<int>{-1, -1, -1, 5, 4, 4, -1, -1, -1}));
    std::vector<int> b{100000};
    assert((s.getAverages(b, 0) == std::vector<int>{100000}));
    std::vector<int> c{8};
    assert((s.getAverages(c, 100000) == std::vector<int>{-1}));
    assert((s.getAverages(a, 4) == std::vector<int>{-1, -1, -1, -1, 5, -1, -1, -1, -1}));
    std::vector<int> big(200001, 100000);  // window sum 2e10: needs 64-bit
    std::vector<int> r = s.getAverages(big, 100000);
    assert(r[100000] == 100000 && r[0] == -1 && r[200000] == -1);

    MovingAverage<3> ma;
    int16_t y = 0;
    assert(!ma.push(3, &y) && !ma.push(6, &y));
    assert(ma.push(9, &y) && y == 6);       // (3+6+9)/3
    assert(ma.push(-30, &y) && y == -5);    // (6+9-30)/3
    assert(ma.push(0, &y) && y == -7);      // (9-30+0)/3
    assert(ma.push(-1, &y) && y == -10);    // -31/3 = -10.33 -> -10 (truncates toward zero)
    MovingAverage<4> sat;
    for (int i = 0; i < 4; ++i) sat.push(32767, &y);
    assert(y == 32767);
    for (int i = 0; i < 4; ++i) sat.push(-32768, &y);
    assert(y == -32768);
    puts("ok");
}
```
