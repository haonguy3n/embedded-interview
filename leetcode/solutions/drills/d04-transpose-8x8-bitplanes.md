# D04. Transpose an 8x8 bit matrix (bit-plane packing)

**Type:** Custom drill (no LeetCode equivalent) · **Pattern:** SWAR / delta swaps (Hacker's Delight 7-3)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Implement `void transpose8x8(const uint8_t in[8], uint8_t out[8]);` treating the 8 bytes as an 8x8 bit matrix
and writing its transpose, with no per-bit loop.
**Bit order (state it up front in the interview):** `M[i][j]` = bit `j` (LSB = bit 0) of `in[i]`; the result
satisfies *bit `i` of `out[j]` == bit `j` of `in[i]`*. Example: `in = {0xFF, 0, 0, 0, 0, 0, 0, 0}` (row 0 all ones)
gives `out = {1, 1, 1, 1, 1, 1, 1, 1}` (column 0 all ones).

## Constraints / assumptions
- Portable C++, 64-bit integer ops; no intrinsics required.
- Endianness-independent: pack/unpack with shifts, not `memcpy` (the compiler still emits a single 64-bit
  load/store on little-endian targets).
- Branch-free, constant time; `in` and `out` may not alias (use a temporary if you need in-place - the packed
  `uint64_t` already is one).

## Approach
Pack the matrix as `x = sum in[i] << 8i`, so `M[i][j]` is bit `8i + j`. The naive transpose is 64 single-bit moves.
Instead do a recursive block transpose in log2(8) = 3 steps, each a **delta swap**:
`t = (x ^ (x >> d)) & mask; x ^= t ^ (t << d);` swaps every bit in `mask` with the bit `d` positions above it
(XOR trick: `t` is 1 where the two bits differ; flipping both swaps them).
1. `d = 7`, mask `0x00AA00AA00AA00AA`: within each 2x2 cell swap `(i, j+1)` <-> `(i+1, j)`
   (bit `8i + j + 1` <-> `8(i+1) + j` - exactly 7 apart).
2. `d = 14`, mask `0x0000CCCC0000CCCC`: treat 2x2 cells as elements and swap the off-diagonal cells of each 4x4.
3. `d = 28`, mask `0x00000000F0F0F0F0`: swap the off-diagonal 4x4 quadrants.
Transposing the blocks and then the elements inside them composes to the full transpose.
The same pattern scales: 32x32 in 5 steps on 32-bit words, 64x64 in 6.

## Code
```cpp
#include <cassert>
#include <cstdint>
#include <cstdio>
#include <random>

// Bit matrix convention: M[i][j] = bit j (LSB = 0) of in[i].
// Output is the transpose: bit i of out[j] = bit j of in[i].
// Packed into a uint64_t as x = sum in[i] << 8i, so M[i][j] sits at bit 8i + j and the
// transpose moves it to bit 8j + i.
inline void transpose8x8(const uint8_t in[8], uint8_t out[8]) {
    uint64_t x = 0;
    for (int i = 0; i < 8; ++i) x |= uint64_t(in[i]) << (8 * i);   // one 64-bit load on LE targets

    // Hacker's Delight transpose8: transpose 2x2 blocks of bits, then 2x2 blocks of 2x2, then of 4x4.
    // Each step is a "delta swap": t marks bit pairs that differ, XOR flips both of them.
    uint64_t t;
    t = (x ^ (x >> 7))  & 0x00AA00AA00AA00AAull;  x ^= t ^ (t << 7);   // swap (i,j)<->(i+1,j-1), 1x1 cells
    t = (x ^ (x >> 14)) & 0x0000CCCC0000CCCCull;  x ^= t ^ (t << 14);  // swap 2x2 cells
    t = (x ^ (x >> 28)) & 0x00000000F0F0F0F0ull;  x ^= t ^ (t << 28);  // swap 4x4 cells

    for (int j = 0; j < 8; ++j) out[j] = uint8_t(x >> (8 * j));
}

// ---------------------------------------------------------------- tests
static void transpose_naive(const uint8_t in[8], uint8_t out[8]) {
    for (int j = 0; j < 8; ++j) {
        out[j] = 0;
        for (int i = 0; i < 8; ++i) out[j] |= uint8_t(((in[i] >> j) & 1u) << i);
    }
}

static void check(const uint8_t in[8]) {
    uint8_t a[8], b[8], back[8];
    transpose8x8(in, a);
    transpose_naive(in, b);
    for (int k = 0; k < 8; ++k) assert(a[k] == b[k]);
    transpose8x8(a, back);                          // transpose is an involution
    for (int k = 0; k < 8; ++k) assert(back[k] == in[k]);
}

int main() {
    // Identity is its own transpose.
    const uint8_t id[8] = {1, 2, 4, 8, 16, 32, 64, 128};
    uint8_t o[8];
    transpose8x8(id, o);
    for (int k = 0; k < 8; ++k) assert(o[k] == id[k]);

    // Row 0 all ones -> column 0 all ones: every output byte has bit 0 set.
    const uint8_t row0[8] = {0xFF, 0, 0, 0, 0, 0, 0, 0};
    transpose8x8(row0, o);
    for (int k = 0; k < 8; ++k) assert(o[k] == 0x01);

    // Anti-diagonal, all-zero, all-ones.
    const uint8_t anti[8] = {128, 64, 32, 16, 8, 4, 2, 1};
    transpose8x8(anti, o);
    for (int k = 0; k < 8; ++k) assert(o[k] == anti[k]);
    check(anti);

    // Every single-bit matrix (64 cases): bit (i,j) must land at (j,i).
    for (int i = 0; i < 8; ++i)
        for (int j = 0; j < 8; ++j) {
            uint8_t in[8] = {};
            in[i] = uint8_t(1u << j);
            transpose8x8(in, o);
            for (int k = 0; k < 8; ++k) assert(o[k] == (k == j ? (1u << i) : 0u));
            check(in);
        }

    std::mt19937_64 rng(7);
    for (int n = 0; n < 1'000'000; ++n) {
        uint64_t r = rng();
        uint8_t in[8];
        for (int k = 0; k < 8; ++k) in[k] = uint8_t(r >> (8 * k));
        check(in);
    }
    std::puts("ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d04.cpp` - identity, anti-diagonal,
all 64 single-bit matrices, and 10^6 random matrices vs the naive bit loop, plus involution (`T(T(x)) == x`).

## Complexity & bytes moved
3 delta swaps = 18 ALU ops on one register, vs 64 extract/insert pairs for the naive loop. 8 bytes in, 8 out;
everything stays in a register. On x86 with GFNI a single `vgf2p8affineqb` can do it for 8 matrices at once;
on NEON the same delta-swap sequence runs on 64-bit lanes (`vshr`, `veor`, `vand`, `vshl`).

## Pitfalls
- Undefined bit order is the #1 source of "works but wrong": LSB-first vs MSB-first rows flip the result about the
  anti-diagonal. Hacker's Delight uses MSB-first; with the LSB-first packing above the same masks and shifts work
  because the delta swap is symmetric - but verify against the naive loop, do not assume.
- Masks must be `uint64_t` literals (`ull`); `1 << 40` on `int` is UB.
- `memcpy` into a `uint64_t` makes the row order endian-dependent; a big-endian target would transpose about the
  other diagonal.
- Using `int8_t` / signed shifts: sign extension smears ones into the high bytes when packing. Keep it `uint8_t`
  -> `uint64_t`.

## Interview angle / follow-ups
- *Where does this show up in embedded AI?*
  - **Bit-serial / bit-plane arithmetic**: take 8 int8 activations, transpose, and `out[j]` is bit-plane `j`
    (bit `i` = bit `j` of value `i`). A dot product with binary or low-bit weights becomes
    `sum_j (popcount(plane_j & w) << j)` (with a correction for the sign plane) - the kernel pattern of
    bit-serial accelerators and of ultra-low-bit (1-4 bit) inference on MCUs.
  - **Binary neural networks**: XNOR-popcount kernels need sign bits packed along the channel dimension; a
    layer that produces channel-major bytes needs a bit transpose to feed the next layer (layout change
    NHWC <-> bit-packed).
  - Also: bit-sliced crypto/CRC, LED/e-paper framebuffers (row vs column scan), sensor bit streams.
- *Can you do it in place on a byte array?* Load to the register, transform, store - the register is the temp.
- *32x32?* Five delta-swap steps with masks `0x55555555 / 0x33333333 / 0x0F0F0F0F / 0x00FF00FF / 0x0000FFFF`
  (Hacker's Delight `transpose32`): 5 rounds of 16 word-pair delta swaps, ~500 ops instead of 1024 bit moves.
- *How to verify?* Single-bit matrices prove the index mapping; random + involution catch mask typos.
