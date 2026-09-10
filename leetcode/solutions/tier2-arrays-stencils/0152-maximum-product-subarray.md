# 152. Maximum Product Subarray

**Difficulty:** Medium · **Pattern:** DP with min/max tracking · **Link:** [LeetCode 152](https://leetcode.com/problems/maximum-product-subarray/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a non-empty integer array, find the largest product obtainable from a contiguous, non-empty run of elements.
Example: `[-2, 3, -4]` -> `24` (the whole array: two negatives cancel).

## Key insight
- Unlike sums, a negative factor flips order: the **smallest** product ending at i-1 becomes the **largest** after
  multiplying by a negative. So carry both `hi` and `lo` for runs ending at the current element.
- On a negative `x`, swap `hi`/`lo`, then `hi = max(x, hi*x)`, `lo = min(x, lo*x)`. Zero resets both to 0.
- It is Kadane with a two-element state: the reachable **range** `[lo, hi]` of products ending here.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cassert>
#include <climits>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <utility>
#include <vector>

class Solution {
public:
    int maxProduct(std::vector<int>& nums) {  // nums non-empty
        long long hi = nums[0], lo = nums[0], best = nums[0];
        for (size_t i = 1; i < nums.size(); ++i) {
            const long long x = nums[i];
            if (x < 0) std::swap(hi, lo);  // a negative factor turns the most negative into the largest
            hi = sat(std::max(x, hi * x));
            lo = sat(std::min(x, lo * x));
            best = std::max(best, hi);
        }
        return static_cast<int>(best);
    }

private:
    // Saturate at +-2^31. Since every nonzero integer has |x| >= 1, a saturated magnitude can never shrink
    // back into range, and the answer is guaranteed to fit in int - so clamping is exact, and it keeps
    // |hi * x| <= 2^62 (no int64 overflow even on adversarial inputs like [0,10,...,10,-10,10,...]).
    static constexpr long long kSat = 1LL << 31;
    static long long sat(long long v) { return std::clamp(v, -kSat, kSat); }
};
```

## Embedded variant
Same recurrence on int8 data with 32-bit arithmetic, where the clamp is chosen so no multiply can overflow.

```cpp
// int8 inputs, 32-bit math only (no 64-bit multiply on the hot path). Tracking [lo, hi] is range
// tracking, like a min/max observer during quantization calibration; the clamp is a saturating
// accumulator. Returns min(true answer, kSat): exact whenever the answer is below kSat.
int32_t max_product_i8(const int8_t* v, size_t n) {  // n >= 1
    static constexpr int32_t kSat = INT32_MAX / 128;   // |kSat * x| <= INT32_MAX for every int8 x
    const auto sat = [](int32_t p) { return std::clamp(p, -kSat, kSat); };
    int32_t hi = v[0], lo = v[0], best = v[0];
    for (size_t i = 1; i < n; ++i) {
        const int32_t x = v[i];
        if (x < 0) std::swap(hi, lo);
        hi = sat(std::max(x, hi * x));
        lo = sat(std::min(x, lo * x));
        best = std::max(best, hi);
    }
    return best;
}
```

## Complexity
- O(n) time, O(1) space, one sequential pass.
- The variant needs only 32x32->32 multiplies (`MUL`, 1 cycle on M3/M4) - no `SMULL` or 64-bit compare chains.

## Pitfalls
- Updating `hi` before computing `lo` from the **old** `hi` - use the swap trick or temporaries.
- Overflow: the answer fits in int, but the running `lo`/`hi` need not - in the Quick test's
  `[0, 10 x9, -10, 10 x9, 0]` the running minimum reaches `-10^19`, past int64, so a plain `long long` version is UB. Saturation is exact here because magnitudes never decrease without a zero.
- Pick the clamp so `kSat * max|x|` fits the accumulator: `2^31 * 2^31 = 2^62` for int64, `INT32_MAX/128 * 128` for
  int32 with int8 inputs.
- Signed overflow is UB in C++ (not wraparound): sanitizers catch it in tests, the optimizer exploits it in release.
- Single negative element: the answer is that negative number, not 0 or 1.

## Interview angle (senior)
- **Why it matters:** carrying `[lo, hi]` through a multiplicative chain is interval arithmetic - exactly how you
  bound activation ranges through a network to pick int8 scales, and why a negative scale/weight swaps the bounds.
- **"Saturate or wrap?"** For DSP/NN accumulators, saturation (`QADD`, `SSAT`, `vqaddq`) degrades gracefully;
  wraparound turns a big positive into a big negative. Here saturation is even exact because of monotone growth.
- **"Avoid multiplies entirely?"** Track sign parity and count of zeros/log-magnitudes: `log|p| = sum log|x|` turns
  products into sums (then it is Kadane again), at the cost of float precision.
- **"Floats instead of ints?"** Products of values in (0, 1) shrink, so saturation logic flips to underflow
  handling; the min/max tracking stays the same.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{2, 3, -2, 4};
    assert(s.maxProduct(a) == 6);
    std::vector<int> b{-2, 0, -1};
    assert(s.maxProduct(b) == 0);
    std::vector<int> c{-2, 3, -4};
    assert(s.maxProduct(c) == 24);  // two negatives
    std::vector<int> d{-5};
    assert(s.maxProduct(d) == -5);
    // Adversarial LeetCode-style case: intermediate products reach 10^19 (overflows int64 without the clamp).
    std::vector<int> e{0};
    for (int i = 0; i < 9; ++i) e.push_back(10);
    e.push_back(-10);
    for (int i = 0; i < 9; ++i) e.push_back(10);
    e.push_back(0);
    assert(s.maxProduct(e) == 1000000000);

    std::mt19937 rng(9);
    for (int t = 0; t < 3000; ++t) {
        const size_t n = 1 + rng() % 8;
        std::vector<int> v(n);
        std::vector<int8_t> v8(n);
        for (size_t i = 0; i < n; ++i) {
            v[i] = static_cast<int>(rng() % 21) - 10;  // |prod| <= 10^8: int64 brute force is safe
            v8[i] = static_cast<int8_t>(v[i]);
        }
        long long ref = LLONG_MIN;
        for (size_t i = 0; i < n; ++i) {
            long long p = 1;
            for (size_t j = i; j < n; ++j) ref = std::max(ref, p *= v[j]);
        }
        assert(s.maxProduct(v) == ref);
        const long long clamp8 = std::min<long long>(ref, INT32_MAX / 128);
        assert(max_product_i8(v8.data(), n) == clamp8);  // exercises the saturating path too
    }
    puts("ok");
}
```
