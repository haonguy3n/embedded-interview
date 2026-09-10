# 300. Longest Increasing Subsequence

**Difficulty:** Medium · **Pattern:** DP + binary search (patience sorting) · **Link:** [LeetCode 300](https://leetcode.com/problems/longest-increasing-subsequence/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an integer array, return the length of the longest subsequence (elements kept in their original order,
not necessarily adjacent) whose values strictly increase. Example: `[10,9,2,5,3,7,101,18]` gives 4, for
instance `2,3,7,18`.

## Key insight
- The O(n^2) DP is `dp[i] = 1 + max(dp[j])` over `j < i` with `a[j] < a[i]`. It's correct, but too slow for
  large n.
- Keep `tails[k]` = the smallest tail value of any increasing subsequence of length `k+1`. This array is
  always sorted, because a longer subsequence can't have a smaller best tail.
- For each `x`, binary-search the first `tails[k] >= x`. If there is none, append (the LIS grows). Otherwise
  replace it (a smaller tail for that length keeps more options open).
- `tails` is **not** an actual LIS. Only its length is meaningful.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    int lengthOfLIS(std::vector<int>& nums) {
        // tails[k] = smallest possible last element of a strictly increasing
        // subsequence of length k+1 seen so far. tails is always sorted.
        std::vector<int> tails;
        tails.reserve(nums.size());
        for (int x : nums) {
            auto it = std::lower_bound(tails.begin(), tails.end(), x);  // first tail >= x
            if (it == tails.end())
                tails.push_back(x);     // x extends the longest subsequence
            else
                *it = x;                // x is a better (smaller) tail for that length
        }
        return static_cast<int>(tails.size());
    }
};
```

## Embedded variant
This version uses caller-owned scratch, int32 data, a hand-rolled binary search (no iterator machinery), a
compile-time switch for strict vs non-decreasing, and optional in-place operation (O(1) extra memory).
```cpp
#include <cstddef>
#include <cstdint>

// Heap-free patience sorting. `tails` needs room for n elements. It may be the
// input buffer itself (destructive, O(1) extra space): the write index lo is
// <= len <= i, so it only ever overwrites elements that were already consumed.
// Strict = true: strictly increasing (LeetCode). Strict = false: non-decreasing.
template <bool Strict = true>
std::size_t lis_length(const std::int32_t* a, std::size_t n, std::int32_t* tails) noexcept {
    std::size_t len = 0;
    for (std::size_t i = 0; i < n; ++i) {
        const std::int32_t x = a[i];
        std::size_t lo = 0, hi = len;    // lower_bound (strict) / upper_bound (non-strict)
        while (lo < hi) {
            std::size_t mid = lo + (hi - lo) / 2;
            bool right = Strict ? tails[mid] < x : tails[mid] <= x;
            if (right) lo = mid + 1; else hi = mid;
        }
        tails[lo] = x;
        len += (lo == len);              // branch-free extend
    }
    return len;
}
```

## Complexity
- Time O(n log L) where L is the answer (at most O(n log n)). Space O(L) for `tails`, or O(1) extra when run
  in place.
- `tails` is small and sequential, so the binary search stays in L1. The input is streamed once, which makes
  it suitable for data arriving from a sensor, as long as L fits in the buffer.

## Pitfalls
- Strict vs non-strict: `lower_bound` (first `>= x`) gives strictly increasing, `upper_bound` (first `> x`)
  gives non-decreasing. `[7,7,7]` gives 1 vs 3.
- Don't return `tails` as the subsequence. Reconstruction needs `parent[i]` plus the index of the element
  stored at each `tails` slot.
- `mid = (lo + hi) / 2` can overflow for huge ranges. `lo + (hi - lo) / 2` can't.
- Empty input gives 0. `INT32_MIN`/`INT32_MAX` values need no special handling since there's no sentinel
  arithmetic.

## Interview angle (senior)
- **"Reconstruct the sequence."** Store `tail_idx[k]` (the index into `a`, not the value) and `parent[i] =
  tail_idx[k-1]` when placing `a[i]` at slot k, then walk back from `tail_idx[L-1]`. That's O(n) extra ints,
  still O(n log n).
- **"Why is `tails` sorted?"** If `tails[k] >= tails[k+1]`, the length-(k+2) subsequence ending at
  `tails[k+1]` contains a length-(k+1) prefix whose tail is smaller still, which contradicts the minimality
  of `tails[k]`.
- **"Applications?"** Longest monotone run in a sensor trace, LCS between two permutations (map one to
  positions and take the LIS of the other: O(n log n) instead of O(n^2)), and Russian-doll envelopes (sort
  by width ascending and height descending, then LIS on heights).
- **"Memory budget on an MCU with n = 100k?"** In-place on the input buffer gives zero extra RAM. If the
  input must be preserved, the extra cost is 4*L bytes.
- **Guide rule for DP:** the O(n^2) table has no rolling-row form (it depends on all earlier `j`). The
  space win here comes from changing the state to "best tail per length" instead.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

static int lis_quadratic(const std::vector<int>& a) {     // O(n^2) reference DP
    std::vector<int> dp(a.size(), 1);
    int best = 0;
    for (std::size_t i = 0; i < a.size(); ++i) {
        for (std::size_t j = 0; j < i; ++j)
            if (a[j] < a[i]) dp[i] = std::max(dp[i], dp[j] + 1);
        best = std::max(best, dp[i]);
    }
    return best;
}

int main() {
    Solution s;
    std::vector<int> a{10, 9, 2, 5, 3, 7, 101, 18};
    assert(s.lengthOfLIS(a) == 4);                        // e.g. 2,3,7,18
    std::vector<int> b{0, 1, 0, 3, 2, 3};
    assert(s.lengthOfLIS(b) == 4);
    std::vector<int> c{7, 7, 7, 7};
    assert(s.lengthOfLIS(c) == 1);

    std::int32_t sevens[] = {7, 7, 7, 7}, tails[8];
    assert(lis_length<true>(sevens, 4, tails) == 1);
    assert(lis_length<false>(sevens, 4, tails) == 4);    // non-decreasing counts duplicates
    assert(lis_length(sevens, 0, tails) == 0);            // empty input
    std::int32_t extremes[] = {INT32_MAX, INT32_MIN, 0, INT32_MAX};
    assert(lis_length(extremes, 4, tails) == 3);

    std::mt19937 rng(5);
    for (int iter = 0; iter < 500; ++iter) {
        std::vector<int> v(rng() % 40);
        for (int& x : v) x = static_cast<int>(rng() % 20) - 10;
        std::vector<std::int32_t> scratch(v.size() + 1);
        int want = lis_quadratic(v);
        assert(static_cast<std::size_t>(want) == lis_length(v.data(), v.size(), scratch.data()));
        assert(s.lengthOfLIS(v) == want);
        std::vector<std::int32_t> inplace(v.begin(), v.end());   // tails aliases input
        assert(static_cast<std::size_t>(want) ==
               lis_length(inplace.data(), inplace.size(), inplace.data()));
    }
    puts("ok");
}
```
