# 191. Number of 1 Bits

**Difficulty:** Easy · **Pattern:** Bit manipulation / popcount · **Link:** [LeetCode 191](https://leetcode.com/problems/number-of-1-bits/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a positive integer, return how many bits are set in its binary representation (its Hamming weight).
Example: `11` is `1011` in binary -> `3`.

## Key insight
Three standard answers, in the order a senior should present them:
- **`std::popcount`** (C++20 `<bit>`): compiles to one instruction where the ISA has it (x86 `popcnt`, AArch64 via NEON `cnt`).
- **Kernighan:** `x &= x - 1` clears the lowest set bit, so the loop runs once per set bit - good for sparse words.
- **SWAR:** count bits in parallel inside the register: 2-bit sums, then 4-bit, then bytes, then one multiply to add
  the four bytes. Branch-free, constant time, no table - the right fallback on Cortex-M (no popcount instruction).

## Solution (C++, LeetCode signature)
```cpp
#include <bit>
#include <cstddef>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    // Current LeetCode template takes int (1 <= n <= 2^31 - 1); older versions used uint32_t. Either way,
    // go through uint32_t: bit tricks on signed values invite UB (shifts of negatives, -INT_MIN).
    int hammingWeight(int n) {
        return std::popcount(static_cast<std::uint32_t>(n));
    }
};
```

## Embedded variant
Portable fallbacks plus the kernel where popcount actually earns its keep in embedded AI: the XNOR-popcount dot
product of binarized neural networks (weights and activations in {-1, +1}, packed 32 per word).
```cpp
constexpr int popcount_kernighan(std::uint32_t x) {
    int c = 0;
    for (; x != 0; x &= x - 1) ++c;  // one iteration per set bit
    return c;
}

constexpr int popcount_swar(std::uint32_t x) {
    x = x - ((x >> 1) & 0x55555555u);                  // 16 x 2-bit counts (0..2)
    x = (x & 0x33333333u) + ((x >> 2) & 0x33333333u);  // 8 x 4-bit counts (0..4)
    x = (x + (x >> 4)) & 0x0F0F0F0Fu;                  // 4 x 8-bit counts (0..8), no carry between bytes
    return static_cast<int>((x * 0x01010101u) >> 24);  // top byte = sum of all four bytes
}

// Binary dot product: bit 1 encodes +1, bit 0 encodes -1. Matching bits contribute +1, differing bits -1:
//   dot = nbits - 2 * popcount(a ^ b).  Requires nbits == 32 * words (pad with equal bits otherwise).
inline std::int32_t bnn_dot(const std::uint32_t* a, const std::uint32_t* b, std::size_t words) {
    std::uint32_t mismatches = 0;
    for (std::size_t i = 0; i < words; ++i) mismatches += static_cast<std::uint32_t>(popcount_swar(a[i] ^ b[i]));
    return static_cast<std::int32_t>(32 * words) - 2 * static_cast<std::int32_t>(mismatches);
}

static_assert(popcount_swar(0xFFFFFFFFu) == 32 && popcount_kernighan(0x80000001u) == 2);
```

## Complexity
- `std::popcount`: O(1), 1 instruction with hardware support (compile with `-mpopcnt` / an appropriate `-march`),
  otherwise the compiler emits a SWAR sequence or a libgcc call.
- Kernighan: O(k) for k set bits - data-dependent timing (bad for WCET and constant-time crypto).
- SWAR: ~12 ALU ops, constant time. A 256-entry byte LUT is 4 loads + 3 adds but costs 256 B of flash and cache.
- `bnn_dot`: 32 MACs replaced by one XOR + one popcount - the reason BNNs are attractive on tiny cores.

## Pitfalls
- Signed input: `n >>= 1` on a negative `int` is implementation-defined pre-C++20 and never terminates in a loop
  that waits for `n == 0` (arithmetic shift keeps the sign bit). Convert to unsigned first.
- Kernighan on signed `int`: `x - 1` with `x == INT_MIN` overflows (UB), as does `-x` - stay unsigned.
- SWAR multiply on a 32-bit type: the `>> 24` must happen in 32-bit arithmetic; on a 64-bit `unsigned long` you would
  pick up extra bytes.
- `__builtin_popcount` without hardware support becomes a library call - check the disassembly on your target.

## Interview angle (senior)
- Popcount is the inner loop of binary/XNOR networks, Hamming distance for binary descriptors (ORB/BRIEF features),
  bitmap-based sparse formats (count non-zeros before an index to find a value's offset), and allocator bitmaps.
- Follow-up: *count bits over a 1 MB bitmap fast?* Harley-Seal / carry-save adders over SIMD, or NEON `vcnt` on bytes
  then pairwise-add widen (`vpaddl`) - accumulate in 8-bit lanes for up to 31 iterations before widening.
- Follow-up: *which variant on Cortex-M4?* SWAR (no popcount instruction); the M-profile MVE (Helium) has `VCNT`.
- Follow-up: *why is constant time a feature?* Predictable WCET for hard real-time and no timing side channel.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
int main() {
    Solution s;
    assert(s.hammingWeight(11) == 3);
    assert(s.hammingWeight(128) == 1);
    assert(s.hammingWeight(2147483645) == 30);
    assert(s.hammingWeight(INT_MIN) == 1);  // only the sign bit, handled via uint32_t
    assert(s.hammingWeight(-1) == 32);

    std::uint32_t x = 0x9E3779B9u;
    for (int i = 0; i < 1000; ++i) {  // cross-check all three on pseudo-random words
        x = x * 1664525u + 1013904223u;
        const int ref = std::popcount(x);
        assert(popcount_kernighan(x) == ref && popcount_swar(x) == ref);
    }
    assert(popcount_swar(0) == 0 && popcount_kernighan(0) == 0);

    const std::uint32_t a[] = {0xFFFFFFFFu, 0x00000000u}, b[] = {0xFFFFFFFFu, 0x0000000Fu};
    assert(bnn_dot(a, a, 2) == 64);        // identical vectors
    assert(bnn_dot(a, b, 2) == 64 - 2 * 4);
    assert(bnn_dot(a, b, 0) == 0);
    puts("ok");
}
```
