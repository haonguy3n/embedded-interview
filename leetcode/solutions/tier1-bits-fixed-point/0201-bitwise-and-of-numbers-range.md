# 201. Bitwise AND of Numbers Range

**Difficulty:** Medium · **Pattern:** Bit manipulation / common prefix · **Link:** [LeetCode 201](https://leetcode.com/problems/bitwise-and-of-numbers-range/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given two non-negative integers `left <= right`, return the bitwise AND of every integer in the closed range between
them. Looping over the range is too slow when it spans billions of values.
Example: `left = 5 (101), right = 7 (111)` -> `4 (100)`.

## Key insight
- Consider the highest bit position where `left` and `right` differ. Somewhere in the range, the count rolls over at that
  bit, so every lower bit is 0 in at least one number. Those bits AND to 0.
- Bits above it are identical for all numbers in the range (the range is too narrow to change them).
- Answer = common binary prefix of `left` and `right`, zeros below. Compute it by shifting both right until equal, or
  in O(1): `w = bit_width(left ^ right)`, answer = `left` with its low `w` bits cleared.
- That clear-low-bits step is exactly `align_down(left, 1 << w)`.

## Solution (C++, LeetCode signature)
```cpp
#include <bit>
#include <cstddef>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    int rangeBitwiseAnd(int left, int right) {
        int shift = 0;
        while (left < right) {  // strip differing low bits until only the common prefix remains
            left >>= 1;
            right >>= 1;
            ++shift;
        }
        return left << shift;   // result <= original left: cannot overflow
    }
};
```

## Embedded variant
Branch-free O(1) on unsigned values, plus the alignment math this problem really is. The same computation answers
"what is the smallest naturally aligned power-of-two block that contains the address range [lo, hi]?" - exactly what
you need to program an ARMv7-M MPU region (size must be a power of two, base aligned to that size), or to check that a
DMA burst does not cross a 1 KB boundary.
```cpp
constexpr std::uint32_t range_and(std::uint32_t lo, std::uint32_t hi) {
    const int w = std::bit_width(lo ^ hi);  // number of low bits that vary across [lo, hi]; 0..32
    // Shift a 64-bit mask so w == 32 is legal (a 32-bit shift by 32 is UB).
    return lo & static_cast<std::uint32_t>(~std::uint64_t{0} << w);
}
constexpr std::uint32_t range_or(std::uint32_t lo, std::uint32_t hi) {  // dual: prefix, then all ones
    const int w = std::bit_width(lo ^ hi);
    return hi | static_cast<std::uint32_t>((std::uint64_t{1} << w) - 1);
}

constexpr std::uint32_t align_down(std::uint32_t a, std::uint32_t pow2) { return a & ~(pow2 - 1); }
constexpr std::uint32_t align_up(std::uint32_t a, std::uint32_t pow2) { return (a + pow2 - 1) & ~(pow2 - 1); }
constexpr bool same_block(std::uint32_t a, std::uint32_t b, unsigned log2_block) {
    return ((a ^ b) >> log2_block) == 0;  // equal prefixes above the block offset bits
}

struct Block { std::uint32_t base; std::uint64_t size; };
// Smallest power-of-two, size-aligned block covering [lo, hi] (hi inclusive).
constexpr Block covering_block(std::uint32_t lo, std::uint32_t hi) {
    const int w = std::bit_width(lo ^ hi);
    return {range_and(lo, hi), std::uint64_t{1} << w};
}

static_assert(range_and(5, 7) == 4 && range_or(5, 7) == 7 && range_and(0, 0xFFFFFFFFu) == 0);
static_assert(align_up(0x2000'0001u, 32) == 0x2000'0020u && same_block(0x400, 0x7FF, 10) && !same_block(0x3FF, 0x400, 10));
```

## Complexity
- Shift loop: O(log right) <= 31 iterations. Kernighan-style `while (right > left) right &= right - 1;` is O(set bits).
- `range_and`: O(1) - one XOR, one count-leading-zeros (`CLZ` on ARM), one shift, one AND. Branch-free.

## Pitfalls
- Looping `for (i = left; i <= right; ++i)` is O(range) and `++i` overflows at `INT_MAX` when `right == INT_MAX`.
- `1u << 32` is UB - happens exactly when the two values differ in the top bit. Use a 64-bit mask or a branch.
- Signed shifts: `left << shift` is fine here only because the result never exceeds `left`; in general keep bit math
  unsigned.
- `align_up` overflows (wraps) near the top of the address space - check `a <= UINT32_MAX - (pow2 - 1)` first.
- Alignment helpers require `pow2` to be a power of two; assert it (`std::has_single_bit`) in debug builds.

## Interview angle (senior)
- This is the alignment-mask identity every firmware engineer uses daily: tensor arena alignment (TFLite Micro wants
  16-byte aligned tensors; SIMD loads want 16/32/64), cache-line maintenance before DMA (clean/invalidate
  `align_down(start, 32)` to `align_up(end, 32)` on Cortex-M7), and MPU/page granularity.
- Follow-up: *DMA buffer spans two cache lines at the edges - what breaks?* Invalidating a partially shared line
  discards neighbouring CPU writes. Answer: align and pad DMA buffers to the cache-line size.
- Follow-up: *MPU region for a 5 KB buffer at 0x2000_1400?* `covering_block(0x20001400, 0x200027FF)` gives the
  smallest legal region; often a 16 KB region with subregion-disable bits is the fit.
- Follow-up: *OR of a range?* Same prefix, but all ones below: `range_or`.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
int main() {
    Solution s;
    assert(s.rangeBitwiseAnd(5, 7) == 4);
    assert(s.rangeBitwiseAnd(0, 0) == 0);
    assert(s.rangeBitwiseAnd(1, INT_MAX) == 0);
    assert(s.rangeBitwiseAnd(INT_MAX, INT_MAX) == INT_MAX);
    assert(s.rangeBitwiseAnd(12, 15) == 12);
    assert(s.rangeBitwiseAnd(6, 7) == 6);

    for (std::uint32_t lo = 0; lo < 300; ++lo)      // brute-force cross-check on small ranges
        for (std::uint32_t hi = lo; hi < 300; ++hi) {
            std::uint32_t a = ~0u, o = 0;
            for (std::uint32_t v = lo; v <= hi; ++v) { a &= v; o |= v; }
            assert(range_and(lo, hi) == a && range_or(lo, hi) == o);
            assert(range_and(lo, hi) == static_cast<std::uint32_t>(s.rangeBitwiseAnd(int(lo), int(hi))));
        }
    assert(range_and(0x80000000u, 0xFFFFFFFFu) == 0x80000000u);
    assert(range_and(0x7FFFFFFFu, 0x80000000u) == 0);  // differ in the top bit: w == 32 path

    constexpr Block b = covering_block(0x20001400u, 0x200027FFu);
    static_assert(b.base == 0x20000000u && b.size == 0x4000u);  // 16 KB region at 0x2000_0000
    assert(covering_block(0, 0xFFFFFFFFu).size == 0x100000000ull);
    assert(align_down(0x1234u, 0x100u) == 0x1200u && align_up(0x1200u, 0x100u) == 0x1200u);
    puts("ok");
}
```
