# 1. Two Sum

**Difficulty:** Easy · **Pattern:** Hash map / complement lookup · **Link:** [LeetCode 1](https://leetcode.com/problems/two-sum/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an integer array and a target value, return the positions of the two distinct elements whose values add up to the
target. Exactly one valid pair is guaranteed, and an element may not be paired with itself.
Example: `nums = [2, 7, 11, 15], target = 9` -> `[0, 1]`.

## Key insight
- For each element `x`, the partner we need is `target - x`. If we have already seen that value, we are done.
- A hash map from value to index turns the O(n^2) pair scan into a single O(n) pass.
- Check before inserting, so an element never matches itself (handles `[3, 3], 6` naturally).

## Solution (C++, LeetCode signature)
```cpp
#include <cstdint>
#include <cstdio>
#include <unordered_map>
#include <vector>

class Solution {
public:
    std::vector<int> twoSum(std::vector<int>& nums, int target) {
        std::unordered_map<int, int> seen;  // value -> index
        seen.reserve(nums.size());          // avoid rehashing mid-loop
        for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
            // LeetCode bounds (|v| <= 1e9) keep target - nums[i] inside int; see Pitfalls.
            const int need = target - nums[i];
            if (auto it = seen.find(need); it != seen.end()) return {it->second, i};
            seen.emplace(nums[i], i);
        }
        return {};  // unreachable under the problem's guarantee
    }
};
```

## Embedded variant
Raw pointer + length, no heap: a fixed-capacity open-addressing table that lives on the stack. Capacity is a
compile-time power of two and the caller promises `n <= Cap / 2` (load factor <= 0.5 keeps linear-probe chains short).
```cpp
#include <bit>
#include <cstddef>

// Returns true and writes (i < j) with a[i] + a[j] == target. No allocation; stack use = Cap * 6 bytes.
template <std::size_t Cap = 256>
bool two_sum_fixed(const std::int32_t* a, std::size_t n, std::int32_t target,
                   std::size_t* out_i, std::size_t* out_j) {
    static_assert(Cap >= 2 && std::has_single_bit(Cap), "Cap must be a power of two >= 2");
    static_assert(Cap / 2 <= 0xFFFF, "slot stores index+1 in uint16_t");
    constexpr int kShift = 32 - (std::bit_width(Cap) - 1);  // top log2(Cap) bits of the product
    if (n > Cap / 2) return false;  // contract violation: refuse instead of degrading silently

    std::int32_t key[Cap];
    std::uint16_t slot[Cap] = {};  // 0 = empty, otherwise index + 1
    auto home = [](std::int32_t k) {  // Fibonacci hashing: cheap, spreads sequential keys
        return static_cast<std::size_t>((static_cast<std::uint32_t>(k) * 2654435769u) >> kShift);
    };

    for (std::size_t i = 0; i < n; ++i) {
        const std::int64_t need = std::int64_t{target} - a[i];  // exact, cannot overflow in 64 bits
        if (need >= INT32_MIN && need <= INT32_MAX) {
            for (std::size_t h = home(static_cast<std::int32_t>(need)); slot[h]; h = (h + 1) & (Cap - 1)) {
                if (key[h] == need) { *out_i = slot[h] - 1u; *out_j = i; return true; }
            }
        }
        std::size_t h = home(a[i]);
        while (slot[h]) h = (h + 1) & (Cap - 1);  // never full: n <= Cap/2
        key[h] = a[i];
        slot[h] = static_cast<std::uint16_t>(i + 1);
    }
    return false;
}
```
Alternative when `n` is small and bounded (say <= 64): sort a `uint8_t` index array by value (insertion sort, no
heap) and run two pointers from both ends - O(n log n) or O(n^2) with a tiny constant, zero extra tables, and fully
deterministic timing. For n <= ~16 the plain double loop often wins outright: no hashing, perfectly predictable branches.

## Complexity
- Hash map: O(n) expected time, O(n) space. `unordered_map` does one node allocation per insert - poor locality.
- Fixed table: O(n) expected, O(Cap) stack; keys and slots are contiguous, so probes stay in one or two cache lines.
- Worst case for any hash scheme is O(n^2) under adversarial collisions; sort + two pointers is a guaranteed O(n log n).

## Pitfalls
- `target - nums[i]` overflows `int` for general inputs (e.g. `target = INT_MIN`, `nums[i] = 1`); widen to 64 bits.
- Inserting before looking up lets `x + x == target` match the same index.
- Duplicate values: keep the first index (or either one) - the answer only needs one valid pair.
- Fixed table: a full table makes linear probing loop forever. Enforce the load-factor contract up front.
- Sorting destroys original positions - sort indices, not values.

## Interview angle (senior)
- "No heap allowed" is the default on MCU firmware: MISRA/AUTOSAR-style rules forbid dynamic allocation after init,
  so you must state capacity, show the stack cost (`Cap * 6` bytes = 1.5 KB here), and decide what happens on overflow.
- Follow-up: *why power-of-two capacity?* Masking replaces a modulo (a divide is 2-12+ cycles on Cortex-M, absent on M0).
- Follow-up: *hash vs sort?* Hashing gives expected O(n) but variable latency; real-time code often prefers the bounded
  worst case of sort + two pointers.
- Follow-up: *unsorted stream, return all pairs?* Keep counts per value; for sorted input, two pointers with O(1) space.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
int main() {
    Solution s;
    std::vector<int> a{2, 7, 11, 15}, b{3, 2, 4}, c{3, 3}, d{-3, 4, 3, 90};
    assert((s.twoSum(a, 9) == std::vector<int>{0, 1}));
    assert((s.twoSum(b, 6) == std::vector<int>{1, 2}));
    assert((s.twoSum(c, 6) == std::vector<int>{0, 1}));
    assert((s.twoSum(d, 0) == std::vector<int>{0, 2}));

    std::size_t i = 99, j = 99;
    const std::int32_t e[] = {2, 7, 11, 15};
    assert(two_sum_fixed(e, 4, 9, &i, &j) && i == 0 && j == 1);
    const std::int32_t f[] = {INT32_MAX, INT32_MIN, 5};  // extremes: need must be computed in 64 bits
    assert(two_sum_fixed(f, 3, -1, &i, &j) && i == 0 && j == 1);
    assert(!two_sum_fixed(f, 3, INT32_MAX, &i, &j));      // INT32_MAX - (-...) out of range, no pair
    const std::int32_t g[] = {0, 256, 512, 768, 1};       // keys that collide under a naive k % Cap hash
    assert(two_sum_fixed<8>(g, 4, 1280, &i, &j) && i == 2 && j == 3);
    assert(!two_sum_fixed<8>(g, 5, 1, &i, &j));           // n > Cap/2: refused
    assert(!two_sum_fixed(e, 0, 9, &i, &j));              // empty input
    puts("ok");
}
```
