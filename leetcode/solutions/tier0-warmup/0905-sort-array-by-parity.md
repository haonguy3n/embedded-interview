# 905. Sort Array By Parity

**Difficulty:** Easy · **Pattern:** Two pointers / in-place partition · **Link:** [LeetCode 905](https://leetcode.com/problems/sort-array-by-parity/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Reorder an array of non-negative integers so all even values come before all odd values; any arrangement that meets
this is accepted.
Example: `[3, 1, 2, 4]` -> `[4, 2, 1, 3]` (or `[2, 4, 3, 1]`, etc.).

## Key insight
- It is a two-way partition by a predicate - the same step as quicksort's Hoare partition.
- Left index skips evens, right index skips odds; when both stop, swap. Each element moves at most once.
- Order is not required, so no stability cost is paid. If order were required, you would need extra space or O(n log n).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <utility>
#include <vector>

class Solution {
public:
    std::vector<int> sortArrayByParity(std::vector<int>& nums) {
        std::size_t i = 0, j = nums.size();  // invariant: [0,i) even, [j,n) odd
        while (i < j) {
            if ((nums[i] & 1) == 0) ++i;
            else if ((nums[j - 1] & 1) != 0) --j;
            else std::swap(nums[i++], nums[--j]);
        }
        return nums;
        // Library: std::partition(nums.begin(), nums.end(), [](int x) { return (x & 1) == 0; });
    }
};
```

## Embedded variant
Raw pointer + length, in place, returns the split point (number of evens) so the caller can process the two groups
without a second scan. Half-open indices avoid the classic `size_t j = n - 1` underflow on empty input.
```cpp
// Partition in place: evens first. Returns count of evens. Works for negative values (x & 1 in two's complement).
inline std::size_t partition_even_first(std::int32_t* a, std::size_t n) {
    std::int32_t* lo = a;
    std::int32_t* hi = a + n;
    for (;;) {
        while (lo < hi && (*lo & 1) == 0) ++lo;   // find an odd on the left
        while (lo < hi && (hi[-1] & 1) != 0) --hi; // find an even on the right
        if (lo >= hi) break;
        const std::int32_t t = *lo; *lo = hi[-1]; hi[-1] = t;
        ++lo; --hi;
    }
    return static_cast<std::size_t>(lo - a);
}
```

## Complexity
- O(n) time, O(1) space; at most n/2 swaps. Two streams, one ascending and one descending - both prefetchable.
- Alternative "write evens to a fresh output" is O(n) extra memory; avoid it when RAM is the constraint.

## Pitfalls
- `x % 2 == 1` is false for negative odd numbers (`-3 % 2 == -1`). Use `x & 1` or `x % 2 != 0`.
- `size_t j = n - 1` wraps to `SIZE_MAX` when `n == 0`; use half-open `[i, j)` ranges.
- Returning `nums` by value copies the vector - required by the LeetCode signature, but note it.
- `std::partition` is not stable; `std::stable_partition` may allocate.

## Interview angle (senior)
- Partitioning by a predicate is everywhere in inference post-processing: split detections above/below a confidence
  threshold before NMS, split active/inactive anchors, or group tensor channels by quantization scheme.
- Follow-up: *three groups (LC 75, Dutch national flag)?* Three pointers, still single pass.
- Follow-up: *branch-free partition?* Lomuto with conditional swaps compiles to `csel`/`cmov`; useful when the
  predicate is 50/50 random and mispredictions dominate.
- Follow-up: *stable and no extra memory?* O(n log n) via in-place merge-based `stable_partition`; usually you would
  instead allocate a fixed scratch buffer at init time.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
static bool evens_then_odds(const std::int32_t* a, std::size_t n, std::size_t split) {
    for (std::size_t i = 0; i < n; ++i)
        if (((a[i] & 1) == 0) != (i < split)) return false;
    return true;
}
int main() {
    Solution s;
    std::vector<int> a{3, 1, 2, 4}, b{0}, c{1, 3, 5}, d{};
    auto ra = s.sortArrayByParity(a);
    assert(std::is_partitioned(ra.begin(), ra.end(), [](int x) { return (x & 1) == 0; }));
    std::sort(ra.begin(), ra.end()); assert((ra == std::vector<int>{1, 2, 3, 4}));
    assert((s.sortArrayByParity(b) == std::vector<int>{0}));
    assert((s.sortArrayByParity(c) == std::vector<int>{1, 3, 5}));
    assert(s.sortArrayByParity(d).empty());

    std::int32_t x[] = {-3, 7, -4, 0, 9, 2, INT32_MIN};
    const std::size_t k = partition_even_first(x, 7);
    assert(k == 4 && evens_then_odds(x, 7, k));
    std::int32_t y[] = {2, 4, 6};
    assert(partition_even_first(y, 3) == 3);
    assert(partition_even_first(y, 0) == 0);
    std::int32_t z[] = {1};
    assert(partition_even_first(z, 1) == 0);
    puts("ok");
}
```
