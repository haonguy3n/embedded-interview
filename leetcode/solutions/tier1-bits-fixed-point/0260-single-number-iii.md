# 260. Single Number III

**Difficulty:** Medium · **Pattern:** Bit manipulation / XOR partition by lowest set bit · **Link:** [LeetCode 260](https://leetcode.com/problems/single-number-iii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
In an integer array, exactly two distinct values occur once each and every other value occurs exactly twice. Return
the two lone values (in any order) using linear time and constant extra space.
Example: `[1, 2, 1, 3, 2, 5]` -> `[3, 5]`.

## Key insight
- XOR of everything gives `x = a ^ b`, which is non-zero because `a != b`.
- Any set bit of `x` is a position where `a` and `b` differ. Pick the lowest one: `low = x & -x` (two's complement
  negation isolates the lowest set bit).
- Split all numbers by that bit. Pairs land in the same group and cancel; `a` and `b` land in different groups.
  XOR each group separately to recover them.
- Do the `-x` on **unsigned**: for signed `int`, `x == INT_MIN` makes `-x` overflow (UB). That case is real: it happens
  whenever `a` and `b` differ only in the sign bit.

## Solution (C++, LeetCode signature)
```cpp
#include <bit>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <utility>
#include <vector>

class Solution {
public:
    std::vector<int> singleNumber(std::vector<int>& nums) {
        std::uint32_t x = 0;
        for (int v : nums) x ^= static_cast<std::uint32_t>(v);
        const std::uint32_t low = x & (0u - x);  // lowest set bit; unsigned negation is modular, never UB
        std::uint32_t a = 0, b = 0;
        for (int v : nums) {
            const auto u = static_cast<std::uint32_t>(v);
            if (u & low) a ^= u; else b ^= u;
        }
        return {static_cast<int>(a), static_cast<int>(b)};
    }
};
```

## Embedded variant
Raw pointer + length, results through out-parameters, contract checked (returns false if the input does not contain two
distinct singletons, i.e. `x == 0`). The partition XOR is branch-free: select the accumulator with a mask instead of an
`if`, since the split bit is 50/50 random - a worst case for branch prediction.
```cpp
// On success writes the two singletons with *lo < *hi (as unsigned). Two passes over the data, no allocation.
inline bool find_two_singletons(const std::uint32_t* a, std::size_t n, std::uint32_t* lo, std::uint32_t* hi) {
    std::uint32_t x = 0;
    for (std::size_t i = 0; i < n; ++i) x ^= a[i];
    if (x == 0) return false;                        // contract violated: no two distinct singletons
    const unsigned k = static_cast<unsigned>(std::countr_zero(x));  // same bit as x & -x, as an index
    std::uint32_t g1 = 0;
    for (std::size_t i = 0; i < n; ++i) {
        const std::uint32_t m = 0u - ((a[i] >> k) & 1u);  // all ones if bit k set, else 0
        g1 ^= a[i] & m;                                    // XOR of the "bit k set" group only
    }
    const std::uint32_t g0 = x ^ g1;                      // the other group needs no second accumulator
    *lo = g0 < g1 ? g0 : g1;
    *hi = g0 < g1 ? g1 : g0;
    return true;
}
```

## Complexity
- O(n) time (two passes), O(1) space. Bytes moved: 2 x 4n reads, zero writes.
- The second group's XOR is `x ^ g1`, so the second pass needs one accumulator, not two.
- Single-pass alternative (hash set) is O(n) memory - not acceptable on an MCU and slower anyway.

## Pitfalls
- `x & -x` with `int x == INT_MIN` is signed overflow (UB). Example input: `[INT_MIN, 0]` -> `x = INT_MIN`.
  UBSan flags it; on hardware it happens to "work", which is why it survives code review. Use `uint32_t`.
- `x & (x - 1)` clears the lowest bit - that is the *complement* of what you need here; do not mix them up.
- Assuming the answer order: LeetCode accepts any order; your own API should define it (sorted here).
- Shifting by `countr_zero(0) == 32` is UB - which is why the `x == 0` check comes first.

## Interview angle (senior)
- Lowest-set-bit isolation (`x & -x`) is the core of bitmap allocators (find a free block), Fenwick trees (`i & -i`),
  and iterating the set bits of a mask (`while (m) { b = countr_zero(m); m &= m - 1; }`) - e.g. walking the non-zero
  channels of a sparsity mask or the pending bits of an interrupt status register.
- Follow-up: *`x & -x` vs `countr_zero`?* `x & -x` gives the bit as a mask (2 ops: `NEG`, `AND`); `countr_zero` gives an
  index (`RBIT` + `CLZ` on Cortex-M3+, `TZCNT` on x86). Use whichever the next step consumes.
- Follow-up: *why is signed overflow UB and not just wraparound?* The optimizer assumes it never happens (e.g., folds
  `x + 1 > x` to true). `-fwrapv` makes it defined but hides bugs; UBSan (`-fsanitize=undefined`) finds them.
- Follow-up: *three singletons?* No clean XOR trick; fall back to sorting in place or a bounded hash table.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <climits>
static std::vector<int> sorted(std::vector<int> v) { std::sort(v.begin(), v.end()); return v; }
int main() {
    Solution s;
    std::vector<int> a{1, 2, 1, 3, 2, 5}, b{-1, 0}, c{0, 1};
    std::vector<int> d{INT_MIN, 7, 0, 7};                 // x == INT_MIN: signed -x would be UB
    std::vector<int> e{INT_MAX, INT_MIN, 4, 4};
    assert((sorted(s.singleNumber(a)) == std::vector<int>{3, 5}));
    assert((sorted(s.singleNumber(b)) == std::vector<int>{-1, 0}));
    assert((sorted(s.singleNumber(c)) == std::vector<int>{0, 1}));
    assert((sorted(s.singleNumber(d)) == std::vector<int>{INT_MIN, 0}));
    assert((sorted(s.singleNumber(e)) == std::vector<int>{INT_MIN, INT_MAX}));

    std::uint32_t lo = 0, hi = 0;
    const std::uint32_t x[] = {9, 0x80000000u, 12, 9, 0, 12};
    assert(find_two_singletons(x, 6, &lo, &hi) && lo == 0 && hi == 0x80000000u);
    const std::uint32_t y[] = {6, 10, 6, 3};
    assert(find_two_singletons(y, 4, &lo, &hi) && lo == 3 && hi == 10);
    const std::uint32_t z[] = {5, 5};
    assert(!find_two_singletons(z, 2, &lo, &hi));        // no singletons: rejected
    assert(!find_two_singletons(z, 0, &lo, &hi));
    puts("ok");
}
```
