# 190. Reverse Bits

**Difficulty:** Easy · **Pattern:** Bit manipulation / SWAR · **Link:** [LeetCode 190](https://leetcode.com/problems/reverse-bits/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Take a 32-bit value and return the value whose bit 0 is the original bit 31, bit 1 is the original bit 30, and so on.
Example: `0b0000...0001011` (11) -> `0b1101000...0000` (3489660928).

## Key insight
- A loop over 32 bits works but is 32 dependent iterations. Instead, reverse in log2(32) = 5 rounds of divide and conquer:
  swap adjacent bits, then adjacent pairs, then nibbles, then bytes, then half-words.
- Each round is two masks, two shifts, one OR - applied to all 32 bits at once (SWAR: SIMD within a register).
- The last two rounds are a byte swap: `std::byteswap` (C++23) / `__builtin_bswap32` / ARM `REV`. ARMv7-M and
  AArch64 even have `RBIT`, a single-instruction full bit reverse.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    // Classic template: uint32_t. If your judge's template shows int, wrap with static_cast<uint32_t> in and out.
    uint32_t reverseBits(uint32_t n) {
        n = ((n >> 1) & 0x55555555u) | ((n & 0x55555555u) << 1);  // swap odd/even bits
        n = ((n >> 2) & 0x33333333u) | ((n & 0x33333333u) << 2);  // swap bit pairs
        n = ((n >> 4) & 0x0F0F0F0Fu) | ((n & 0x0F0F0F0Fu) << 4);  // swap nibbles
        n = ((n >> 8) & 0x00FF00FFu) | ((n & 0x00FF00FFu) << 8);  // swap bytes
        return (n >> 16) | (n << 16);                              // swap half-words
    }
};
```

## Embedded variant
Three things you actually need on a target: a `constexpr` reverse usable at compile time, an N-bit index reversal
(the FFT bit-reversal permutation), and the in-place permutation itself on a raw buffer with no scratch memory.
```cpp
constexpr std::uint32_t rev32(std::uint32_t n) {
#if defined(__clang__)
    return __builtin_bitreverse32(n);  // clang: lowers to a single RBIT on ARM, still constexpr
#else
    n = ((n >> 1) & 0x55555555u) | ((n & 0x55555555u) << 1);
    n = ((n >> 2) & 0x33333333u) | ((n & 0x33333333u) << 2);
    n = ((n >> 4) & 0x0F0F0F0Fu) | ((n & 0x0F0F0F0Fu) << 4);
    n = ((n >> 8) & 0x00FF00FFu) | ((n & 0x00FF00FFu) << 8);
    return (n >> 16) | (n << 16);
#endif
}

// Reverse the low `bits` bits of i (1 <= bits <= 32). bits == 0 would be a shift by 32: UB, so it is excluded.
constexpr std::uint32_t rev_n(std::uint32_t i, unsigned bits) { return rev32(i) >> (32u - bits); }

// In-place bit-reversal permutation for a radix-2 FFT of size 2^log2n. Swap each pair once (only when j > i).
inline void bitrev_permute(std::int16_t* x, unsigned log2n) {
    const std::uint32_t n = 1u << log2n;
    for (std::uint32_t i = 0; i < n; ++i) {
        const std::uint32_t j = (log2n == 0) ? 0 : rev_n(i, log2n);
        if (j > i) { const std::int16_t t = x[i]; x[i] = x[j]; x[j] = t; }
    }
}

static_assert(rev32(1u) == 0x80000000u && rev_n(0b001u, 3) == 0b100u && rev_n(0b110u, 3) == 0b011u);
```

## Complexity
- SWAR: O(log w) = 5 rounds, ~15 ALU ops, constant time, no memory. `RBIT`: 1 cycle.
- Bit loop: 32 iterations with a loop-carried dependency - roughly 3-5x slower (constant time, but a long serial chain).
- Byte LUT (256 entries): 4 loads + shifts; costs 256 B of flash and cache pressure. A 16-entry nibble LUT is a
  reasonable compromise on MCUs without `RBIT` (Cortex-M0).
- `bitrev_permute`: O(n) with n/2 swaps at most; access pattern is scattered, so for large FFTs it is cache-hostile -
  real libraries use precomputed index tables (CMSIS-DSP `arm_bitreversal`).

## Pitfalls
- Shifting a signed `int` left into the sign bit is UB before C++20 and still error-prone; keep everything `uint32_t`.
- `x >> 32` on a 32-bit type is UB - guard `bits == 0` in the N-bit version.
- Mask constants without the `u` suffix: `0xF0F0F0F0` is already unsigned in C++ (doesn't fit in int), but `0x55555555`
  is a signed int. Mixed signedness works here but invites warnings; suffix them all.
- Reversing bits is not reversing bytes - do not confuse with endianness conversion (`bswap`).

## Interview angle (senior)
- Bit reversal is the address permutation of radix-2 FFTs (keyword spotting front-ends compute MFCCs via FFT on the MCU),
  appears in CRC implementations with reflected polynomials, and in some bitstream/packed-format decoders.
- Follow-up: *called millions of times?* On ARM use `__rbit` (CMSIS intrinsic) or `__builtin_bitreverse32` on clang;
  on GCC write the SWAR form - it pattern-matches poorly, so check the disassembly.
- Follow-up: *reverse 64 bits?* One more round (swap 32-bit halves) with 64-bit masks.
- Follow-up: *palindrome in binary?* `rev32(x) >> (32 - bit_width(x)) == x` for x > 0.
- Follow-up: *why SWAR rather than a LUT?* Constant time, no memory traffic, no flash; LUTs win only when the loads hit L1
  and ALU is the bottleneck.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
static std::uint32_t rev_loop(std::uint32_t n) {  // reference
    std::uint32_t r = 0;
    for (int b = 0; b < 32; ++b) { r = (r << 1) | (n & 1u); n >>= 1; }
    return r;
}
int main() {
    Solution s;
    assert(s.reverseBits(43261596u) == 964176192u);
    assert(s.reverseBits(4294967293u) == 3221225471u);
    assert(s.reverseBits(0u) == 0u && s.reverseBits(0xFFFFFFFFu) == 0xFFFFFFFFu);
    std::uint32_t x = 12345u;
    for (int i = 0; i < 1000; ++i) {
        x = x * 1664525u + 1013904223u;
        assert(s.reverseBits(x) == rev_loop(x) && rev32(x) == rev_loop(x));
        assert(rev32(rev32(x)) == x);  // involution
    }
    assert(rev_n(0xABCDu, 32) == rev32(0xABCDu));

    std::int16_t buf[8] = {0, 1, 2, 3, 4, 5, 6, 7};
    bitrev_permute(buf, 3);
    const std::int16_t want[8] = {0, 4, 2, 6, 1, 5, 3, 7};
    for (int i = 0; i < 8; ++i) assert(buf[i] == want[i]);
    std::int16_t one[1] = {42};
    bitrev_permute(one, 0); assert(one[0] == 42);
    puts("ok");
}
```
