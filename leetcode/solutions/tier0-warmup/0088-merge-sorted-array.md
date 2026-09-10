# 88. Merge Sorted Array

**Difficulty:** Easy · **Pattern:** Two pointers, write from the back · **Link:** [LeetCode 88](https://leetcode.com/problems/merge-sorted-array/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Two arrays are each sorted ascending. The first has room for `m + n` elements, with its `m` real values at the front;
the second holds `n` values. Merge the second into the first so the first becomes one sorted array of length `m + n`.
Example: `a = [1, 2, 3, 0, 0, 0], m = 3, b = [2, 5, 6], n = 3` -> `a = [1, 2, 2, 3, 5, 6]`.

## Key insight
- Merging from the front would overwrite unread values of `a`. Merging from the back writes into the free tail.
- Write index `k = i + j` (counts of remaining elements) is always >= `i`, so a write never lands on unread `a` data.
- Once `b` is exhausted, the rest of `a` is already in place - stop. If `a` is exhausted, copy the rest of `b`.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    void merge(std::vector<int>& nums1, int m, std::vector<int>& nums2, int n) {
        int i = m - 1, j = n - 1, k = m + n - 1;  // signed on purpose: they go to -1
        while (j >= 0) {
            if (i >= 0 && nums1[i] > nums2[j]) nums1[k--] = nums1[i--];
            else                               nums1[k--] = nums2[j--];  // ties take b: stable (a before b)
        }
    }
};
```

## Embedded variant
Raw pointers, unsigned counts instead of signed indices (so no `-1` sentinel and no sign-conversion warnings), no
allocation. This is the in-place step of a bottom-up merge when the destination buffer has headroom.
```cpp
// a has capacity >= m + n; a[0..m) and b[0..n) sorted ascending. Result: a[0..m+n) sorted.
inline void merge_into(std::int32_t* a, std::size_t m, const std::int32_t* b, std::size_t n) {
    std::size_t i = m, j = n;  // counts of unmerged elements; next candidates are a[i-1], b[j-1]
    while (j > 0) {
        // i + j - 1 is the write slot; since j > 0 it is >= i, never an unread a[] element.
        if (i > 0 && a[i - 1] > b[j - 1]) { a[i + j - 1] = a[i - 1]; --i; }
        else                              { a[i + j - 1] = b[j - 1]; --j; }
    }
}
```

## Complexity
- O(m + n) time, O(1) extra space. Each output slot is written exactly once.
- Memory traffic: reads m + n elements, writes at most m + n (fewer when b runs out early). Descending streams are
  prefetched as well as ascending ones on modern cores; on MCUs without caches it makes no difference.

## Pitfalls
- Using `size_t i = m - 1` underflows to `SIZE_MAX` when `m == 0`. Count-based indices (above) avoid it.
- Looping `while (i >= 0 && j >= 0)` then forgetting to copy the leftover `b` elements.
- Copying leftover `a` elements is unnecessary work - they are already in place.
- Tie-breaking: taking from `b` on ties when writing backwards keeps the merge stable (`a`'s equal elements end up first).
- `nums1.size()` is `m + n`, not `m` - do not use it as the count of real values.

## Interview angle (senior)
- Backward in-place writes appear whenever a buffer grows into its own headroom: unpacking int4 weights to int8 in the
  same buffer (expand from the end so you never overwrite unread packed bytes), or `memmove` with overlapping ranges.
  Interviewers often ask for that exact int4 unpack as the follow-up.
- Follow-up: *merge k sorted streams (e.g., top-k from multiple NPU cores)?* A k-element min-heap in a fixed array,
  O(N log k), no allocation.
- Follow-up: *no headroom in a?* Then true in-place merging is O(n log n) or needs a scratch buffer; preallocate it.
- Follow-up: *branch-free?* Compute the condition once, select source pointer and decrement index arithmetically;
  the data-dependent branch is 50/50 on random input.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstring>
int main() {
    Solution s;
    std::vector<int> a{1, 2, 3, 0, 0, 0}, b{2, 5, 6};
    s.merge(a, 3, b, 3); assert((a == std::vector<int>{1, 2, 2, 3, 5, 6}));
    std::vector<int> c{1}, d{};
    s.merge(c, 1, d, 0); assert((c == std::vector<int>{1}));
    std::vector<int> e{0}, f{1};
    s.merge(e, 0, f, 1); assert((e == std::vector<int>{1}));
    std::vector<int> g{4, 5, 6, 0, 0, 0}, h{1, 2, 3};
    s.merge(g, 3, h, 3); assert((g == std::vector<int>{1, 2, 3, 4, 5, 6}));

    std::int32_t x[7] = {-5, 0, 9};
    const std::int32_t y[] = {-7, 0, 3, INT32_MAX};
    merge_into(x, 3, y, 4);
    const std::int32_t want[] = {-7, -5, 0, 0, 3, 9, INT32_MAX};
    assert(std::memcmp(x, want, sizeof want) == 0);
    std::int32_t z[2] = {};
    const std::int32_t w[] = {1, 2};
    merge_into(z, 0, w, 2); assert(z[0] == 1 && z[1] == 2);
    merge_into(z, 2, w, 0); assert(z[0] == 1 && z[1] == 2);
    puts("ok");
}
```
