# 371. Sum of Two Integers

**Difficulty:** Medium · **Pattern:** Bit manipulation / ripple-carry adder · **Link:** [LeetCode 371](https://leetcode.com/problems/sum-of-two-integers/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Add two 32-bit signed integers without using the `+` or `-` operators. Inputs are small enough (|a|, |b| <= 1000 on
LeetCode) that the true sum fits, but the method should work for any 32-bit pair with wraparound semantics.
Example: `a = 2, b = 3 -> 5`; `a = -2, b = 3 -> 1`.

## Key insight
- `a ^ b` is the sum of each bit column ignoring carries; `(a & b) << 1` is the carry into the next column.
- Repeat `sum = a ^ b; carry = (a & b) << 1` until the carry is zero. Each round the lowest possible carry position
  moves left by at least one bit, so at most 32 rounds.
- Do it on **`uint32_t`**: left-shifting a negative `int` is UB before C++20 (and still an error-prone habit), and
  `unsigned` arithmetic wraps by definition. Two's-complement addition is the same bit pattern for signed and unsigned,
  so converting back at the end gives the right signed result (the conversion is well defined since C++20).

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <climits>
#include <cstdint>
#include <cstdio>

class Solution {
public:
    int getSum(int a, int b) {
        uint32_t x = static_cast<uint32_t>(a);
        uint32_t y = static_cast<uint32_t>(b);
        while (y != 0) {
            const uint32_t carry = (x & y) << 1;  // well defined: unsigned shift, bit 31 just drops
            x ^= y;                                // partial sum without carries
            y = carry;
        }
        return static_cast<int>(x);  // modular conversion; defined in C++20
    }
};
```

## Embedded variant
Two things a hardware-aware interviewer may ask for: subtraction via the same adder (`a - b = a + ~b + 1`), and
detecting signed overflow from the bits (the V flag): overflow iff both inputs have the same sign and the result's
sign differs. Also a SWAR lane-wise add of four `uint8` lanes packed in a `uint32_t` (no carry between lanes) - the
software form of what `UADD8` / NEON `vadd.u8` do for int8 activations.
```cpp
inline uint32_t add_u32(uint32_t x, uint32_t y) {
    while (y) {
        const uint32_t c = (x & y) << 1;
        x ^= y;
        y = c;
    }
    return x;
}

inline int32_t sub_i32(int32_t a, int32_t b) {
    return static_cast<int32_t>(add_u32(static_cast<uint32_t>(a), add_u32(~static_cast<uint32_t>(b), 1u)));
}

// True if a + b overflows int32 (what the CPU's V flag reports).
inline bool add_overflows(int32_t a, int32_t b) {
    const uint32_t ua = static_cast<uint32_t>(a), ub = static_cast<uint32_t>(b);
    const uint32_t s = add_u32(ua, ub);
    return ((~(ua ^ ub)) & (ua ^ s)) >> 31;  // same input signs AND result sign differs
}

// Four independent uint8 lanes, each wrapping mod 256.
inline uint32_t add_u8x4(uint32_t x, uint32_t y) {
    const uint32_t H = 0x80808080u;
    const uint32_t low7 = (x & ~H) + (y & ~H);  // cannot carry out of a lane
    return low7 ^ ((x ^ y) & H);                // top bit of each lane: XOR, carry out discarded
}
```

## Complexity
- O(w) iterations worst case for w-bit words (32 here), e.g. `x = 0xFFFFFFFF, y = 1` propagates a carry through every
  bit. O(1) space.
- This is a ripple-carry adder in software. Hardware uses carry-lookahead / prefix adders (Kogge-Stone) to get
  O(log w) depth - the same parallel-prefix idea as a scan.

## Pitfalls
- `(a & b) << 1` on negative `int`: UB before C++20; in C++20 it is defined but you still want unsigned for clarity
  and for C and older toolchains (many embedded compilers are C++14/17).
- Python-style solutions mask with `0xFFFFFFFF` because Python ints are unbounded; in C++ `uint32_t` already is the
  mask.
- Converting an out-of-range `uint32_t` to `int` was implementation-defined before C++20 (every real compiler did
  modular conversion).
- In `add_u8x4`, the plain `+` is fine: the interview constraint is about the scalar problem; SWAR shows the lane trick.

## Interview angle (senior)
- Shows you understand that signed and unsigned addition are the *same* machine instruction; signedness only changes
  how flags (C vs V) and comparisons are interpreted.
- Follow-up: *multiply without `*`?* Shift-and-add over the bits of one operand (Booth's algorithm in hardware).
  Relevant on cores without a hardware multiplier or for constant multiplication by shifts.
- Follow-up: *saturating add for int8 activations?* Detect overflow with the sign rule above, then select
  `0x7F`/`0x80`; on Arm use `QADD8`/`SSAT` or NEON `vqadd.s8`.
- Follow-up: *why SWAR?* Four int8 adds per 32-bit ALU op on an MCU without SIMD; mask the lane MSBs so carries
  cannot cross lanes.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    assert(s.getSum(2, 3) == 5);
    assert(s.getSum(-2, 3) == 1);
    assert(s.getSum(-1000, -1000) == -2000);
    assert(s.getSum(0, 0) == 0 && s.getSum(-1, 1) == 0);
    assert(s.getSum(INT_MAX, 1) == INT_MIN);  // wraps (defined here because we work in uint32_t)
    assert(s.getSum(INT_MIN, -1) == INT_MAX);
    for (int a = -300; a <= 300; a += 7)
        for (int b = -300; b <= 300; b += 11) assert(s.getSum(a, b) == a + b);

    assert(sub_i32(5, 8) == -3 && sub_i32(INT_MIN, 1) == INT_MAX && sub_i32(0, INT_MIN) == INT_MIN);
    assert(add_overflows(INT_MAX, 1) && add_overflows(INT_MIN, -1) && add_overflows(INT_MIN, INT_MIN));
    assert(!add_overflows(INT_MAX, INT_MIN) && !add_overflows(-5, 3) && !add_overflows(INT_MAX, 0));
    assert(add_u8x4(0x01FF7F80u, 0x01010101u) == 0x02008081u);
    assert(add_u8x4(0xFFFFFFFFu, 0x01010101u) == 0x00000000u);
    puts("ok");
}
```
