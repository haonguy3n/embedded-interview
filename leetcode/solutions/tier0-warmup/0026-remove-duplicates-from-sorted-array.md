# 26. Remove Duplicates from Sorted Array

**Difficulty:** Easy · **Pattern:** Two pointers (read/write) · **Link:** [LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
An array is sorted in non-decreasing order. Rewrite it in place so each distinct value appears once, in order, at the
front, and return how many distinct values there are; what remains past that count does not matter.
Example: `[0, 0, 1, 1, 1, 2]` -> returns `3`, array starts with `[0, 1, 2]`.

## Key insight
- Sorted means duplicates are adjacent, so "is new" is just `a[r] != a[w - 1]` (compare with the last value kept).
- A read index scans everything; a write index only advances when a new value appears. `w <= r` always, so writing
  in place never clobbers unread data.
- This is `std::unique` - worth saying out loud.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    int removeDuplicates(std::vector<int>& nums) {
        if (nums.empty()) return 0;
        std::size_t w = 1;  // nums[0] is always kept
        for (std::size_t r = 1; r < nums.size(); ++r)
            if (nums[r] != nums[w - 1]) nums[w++] = nums[r];
        return static_cast<int>(w);
        // Library one-liner: return std::unique(nums.begin(), nums.end()) - nums.begin();
    }
};
```

## Embedded variant
Raw pointer + length, returns the new length, no allocation. The branch-free form stores unconditionally and advances
the write index by a 0/1 flag: on cores with a short pipeline and unpredictable data (random runs of duplicates) it
trades a mispredicted branch for one redundant store.
```cpp
inline std::size_t dedup_sorted(std::int32_t* a, std::size_t n) {
    if (n == 0) return 0;
    std::size_t w = 1;
    for (std::size_t r = 1; r < n; ++r) {
        const std::int32_t v = a[r];
        a[w] = v;                   // harmless if not kept: w <= r, slot will be overwritten or ignored
        w += (v != a[w - 1]);       // advance only when v differs from the last kept value
    }
    return w;
}

// "At most k copies" generalization (LC 80 with k = 2): compare against the element k slots back.
inline std::size_t dedup_sorted_keep_k(std::int32_t* a, std::size_t n, std::size_t k) {
    if (n <= k) return n;
    std::size_t w = k;
    for (std::size_t r = k; r < n; ++r)
        if (a[r] != a[w - k]) a[w++] = a[r];
    return w;
}
```

## Complexity
- O(n) time, O(1) extra space. One sequential read stream and one trailing write stream - both in the same cache lines,
  so the data is touched roughly once.
- Branch-free version: exactly n-1 stores regardless of data, which also makes WCET analysis trivial.

## Pitfalls
- Comparing `a[r]` with `a[r - 1]` works for k = 1 but breaks the k-copies generalization; compare with the last *kept*.
- In the branch-free form, read `a[r]` into a local before storing to `a[w]` - when `w == r` it is the same slot.
- Empty input: return 0 before touching `a[0]`.
- Returning an `int` from a `size_t` count: fine for LeetCode sizes, but be explicit with the cast.

## Interview angle (senior)
- Read/write compaction is the core of many embedded kernels: removing duplicate detections, collapsing repeated
  CTC tokens in speech decoding (collapse repeats, then drop blanks), and deduplicating sorted event timestamps.
- Follow-up: *unsorted input?* Either sort first (O(n log n), in place) or use a bounded hash set; say which one fits
  the memory budget.
- Follow-up: *branchy vs branch-free?* Measure. On a Cortex-M with no branch predictor a taken branch costs a pipeline
  refill; on a big OoO core with mostly-unique data the branchy version predicts perfectly and saves stores.
- Follow-up: *is it stable?* Yes - relative order of kept elements is preserved, which matters for timestamped data.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
int main() {
    Solution s;
    std::vector<int> a{1, 1, 2}, b{0, 0, 1, 1, 1, 2, 2, 3, 3, 4}, c{7}, d{};
    assert(s.removeDuplicates(a) == 2 && a[0] == 1 && a[1] == 2);
    assert(s.removeDuplicates(b) == 5 && (std::vector<int>(b.begin(), b.begin() + 5) == std::vector<int>{0, 1, 2, 3, 4}));
    assert(s.removeDuplicates(c) == 1);
    assert(s.removeDuplicates(d) == 0);

    std::int32_t x[] = {-3, -3, -3, 0, 5, 5, 9};
    assert(dedup_sorted(x, 7) == 4 && x[0] == -3 && x[1] == 0 && x[2] == 5 && x[3] == 9);
    std::int32_t y[] = {4, 4, 4, 4};
    assert(dedup_sorted(y, 4) == 1 && y[0] == 4);
    assert(dedup_sorted(y, 0) == 0);
    std::int32_t z[] = {1, 1, 1, 2, 2, 3};
    assert(dedup_sorted_keep_k(z, 6, 2) == 5 && z[0] == 1 && z[1] == 1 && z[2] == 2 && z[3] == 2 && z[4] == 3);
    puts("ok");
}
```
