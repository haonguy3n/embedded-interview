# 33. Search in Rotated Sorted Array

**Difficulty:** Medium · **Pattern:** Binary search (one sorted half) · **Link:** [LeetCode 33](https://leetcode.com/problems/search-in-rotated-sorted-array/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
An ascending array of distinct integers was rotated at some unknown pivot (e.g. `[0,1,2,4,5,6,7]` became
`[4,5,6,7,0,1,2]`). Find the index of `target` in O(log n), or return -1.
Example: `[4,5,6,7,0,1,2], target = 0 -> 4`; `target = 3 -> -1`.

## Key insight
- Split at `mid`: at least one of `[lo, mid]` and `[mid, hi]` is sorted (the rotation point lies in at most one).
- Detect the sorted half with `a[lo] <= a[mid]`. If `target` lies within that half's value range, recurse there;
  otherwise it can only be in the other half.
- Alternative (two passes): find the rotation point (index of the minimum, LeetCode 153), then do an ordinary binary
  search on the logical index `(i + pivot) % n`. This is exactly how you search a ring buffer.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    int search(std::vector<int>& nums, int target) {
        int lo = 0, hi = static_cast<int>(nums.size()) - 1;
        while (lo <= hi) {
            const int mid = lo + (hi - lo) / 2;
            if (nums[mid] == target) return mid;
            if (nums[lo] <= nums[mid]) {  // left half [lo, mid] is sorted (<= handles lo == mid)
                if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
                else lo = mid + 1;
            } else {                      // right half [mid, hi] is sorted
                if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
                else hi = mid - 1;
            }
        }
        return -1;
    }
};
```

## Embedded variant
A ring buffer of sensor samples keyed by a `uint32_t` millisecond timestamp. Physically it is a rotated sorted array:
oldest entry at `head`, newest at `head + count - 1` (mod capacity). When you know `head` you do not need the
rotation trick - binary search the *logical* index and map to the physical slot. Two senior details: (1) timestamps
wrap every 2^32 ms (49.7 days), so compare by signed difference, not `<`; (2) if `head` is lost (raw log sectors
read back from flash after a reset), recover it with the find-minimum binary search first.
```cpp
// Wrap-safe "a is before b" for free-running counters (valid while |a - b| < 2^31).
inline bool ts_before(uint32_t a, uint32_t b) { return static_cast<int32_t>(a - b) < 0; }

// Logical index (0 = oldest) of the first entry with timestamp >= t, or count if none.
inline size_t ring_lower_bound(const uint32_t* ts, size_t cap, size_t head, size_t count, uint32_t t) {
    size_t lo = 0, hi = count;  // search [lo, hi)
    while (lo < hi) {
        const size_t mid = lo + (hi - lo) / 2;
        size_t phys = head + mid;
        if (phys >= cap) phys -= cap;  // cheaper than %, valid since head < cap and mid < cap
        if (ts_before(ts[phys], t)) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

// Recover the head (index of the oldest entry) of a full ring, strictly increasing in wrap-safe order.
inline size_t ring_find_head(const uint32_t* ts, size_t cap) {
    size_t lo = 0, hi = cap - 1;
    while (lo < hi) {
        const size_t mid = lo + (hi - lo) / 2;
        if (ts_before(ts[hi], ts[mid])) lo = mid + 1;  // mid is in the newer run; head is right of mid
        else hi = mid;
    }
    return lo;
}
```

## Complexity
- O(log n) time, O(1) space for all three functions.
- Ring search: each probe is a random access into the buffer; for small rings (< a few hundred entries in SRAM) a
  linear scan from the newest end can be just as fast and is branch-predictable - measure.

## Pitfalls
- `nums[lo] <= nums[mid]`, not `<`: when `lo == mid` the "left half" is a single sorted element.
- Mixing inclusive/exclusive bounds between the two halves (use `<` on the `mid` side, `<=` on the endpoint side).
- With duplicates (LeetCode 81) `nums[lo] == nums[mid]` gives no information; you must `++lo`, and the worst case
  degrades to O(n).
- Ring buffers: `(head + i) % cap` costs a division on MCUs without hardware divide; use the conditional subtract or
  a power-of-two capacity with a mask.
- Timestamp wrap: plain `a < b` on raw `uint32_t` ticks breaks after 49.7 days of uptime - a classic field bug.

## Interview angle (senior)
- Tie-in: "give me the sensor window between t0 and t1 for the model input" is two `ring_lower_bound` calls on a
  wrapped ring - the most common real use of this pattern.
- Follow-up: *find the minimum / the rotation count?* `ring_find_head` above (LeetCode 153).
- Follow-up: *writer is an ISR while the reader searches?* Snapshot `head`/`count` atomically (or use a sequence
  counter / seqlock) and ensure the writer cannot overwrite the entries you are reading - otherwise size the ring
  with slack so the searched window cannot be lapped.
- Follow-up: *why the signed-difference compare works?* Modular subtraction gives the forward distance; interpreting
  it as `int32_t` means "less than half the ring of time ahead or behind" - same trick as TCP sequence numbers.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<int> a{4, 5, 6, 7, 0, 1, 2};
    assert(s.search(a, 0) == 4 && s.search(a, 3) == -1 && s.search(a, 4) == 0 && s.search(a, 2) == 6);
    std::vector<int> one{1}, two{3, 1}, empty{};
    assert(s.search(one, 1) == 0 && s.search(one, 0) == -1);
    assert(s.search(two, 1) == 1 && s.search(two, 3) == 0);
    assert(s.search(empty, 5) == -1);
    std::vector<int> base{1, 3, 5, 7, 9, 11};  // exhaustive over every rotation and target
    for (size_t r = 0; r < base.size(); ++r) {
        std::vector<int> v(base.size());
        for (size_t i = 0; i < v.size(); ++i) v[i] = base[(i + r) % base.size()];
        for (int t = 0; t <= 12; ++t) {
            const int got = s.search(v, t);
            if (t % 2) assert(got >= 0 && v[got] == t);
            else assert(got == -1);
        }
    }

    // Ring of 6, full, head at physical 4; timestamps cross the 2^32 wrap.
    const uint32_t W = 0xFFFFFFF0u;
    uint32_t ts[6] = {W + 30, W + 40, W + 50, W + 60, W + 10, W + 20};  // W+30.. wrap to small values
    assert(ring_find_head(ts, 6) == 4);
    assert(ring_lower_bound(ts, 6, 4, 6, W + 10) == 0);
    assert(ring_lower_bound(ts, 6, 4, 6, W + 11) == 1);
    assert(ring_lower_bound(ts, 6, 4, 6, W + 35) == 3);   // first >= is W+40 (logical 3)
    assert(ring_lower_bound(ts, 6, 4, 6, W + 61) == 6);   // none
    assert(ring_lower_bound(ts, 6, 4, 3, W + 35) == 3);   // partially filled: only 3 valid entries
    uint32_t sorted[4] = {1, 2, 3, 4};
    assert(ring_find_head(sorted, 4) == 0);
    puts("ok");
}
```
