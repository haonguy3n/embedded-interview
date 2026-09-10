# D12. SWAR int8 Wrapping and Saturating Add

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Treat a `uint32_t` as 4 independent int8 lanes (and a `uint64_t` as 8) and implement, with plain integer ops:
1. lane-wise **wrapping** add (mod 256 per lane, no carry into the neighbour lane);
2. lane-wise **signed saturating** add (clamp each lane to `[-128, 127]`), i.e. what ARM `QADD8` or NEON
   `vqadd.s8` do in one instruction.

Prove correctness exhaustively against a scalar reference, then use it in an int8 array kernel.

## Constraints / assumptions
- No intrinsics, no branches, no multiplies; portable C++20 (the target might be Cortex-M0+ or a RISC-V core
  without the P extension).
- Lane `k` is byte `k` of the word (little-endian memory order after `memcpy`). The ops are purely lane-wise, so
  byte order only matters for which element lands in which lane, not for correctness.
- Two's complement int8 (guaranteed since C++20).

## Approach
Let `H = 0x80808080` (every lane's sign bit).
- **Wrapping add.** The problem is the carry out of bit 7 of each lane. Clear the MSBs, so the low 7 bits of each
  lane add without ever carrying past bit 7: `low = (a & ~H) + (b & ~H)`. Bit 7 of the true sum is
  `a7 ^ b7 ^ carry_in`, and `carry_in` is already sitting in bit 7 of `low`, so
  `sum = low ^ ((a ^ b) & H)`. Five logic ops + one add for all lanes.
- **Signed saturation.** Signed overflow happens iff both operands have the same sign and the wrapped sum has the
  other sign: `ov = ~(a ^ b) & (a ^ sum) & H` (1 in the MSB of each overflowed lane).
  - Spread MSB to a full-lane mask: `mask = (ov - (ov >> 7)) | ov`. Per lane `0x80 - 0x01 = 0x7F`, then OR 0x80
    gives `0xFF`; lanes with `ov = 0` give `0x00`, and a lane is never smaller than what is subtracted from it,
    so no borrow crosses lanes. (`(ov >> 7) * 0xFF` also works if multiply is cheap.)
  - Saturation value depends on the sign of `a` (same as `b` when overflowing): `0x7F + sign_bit` gives 0x7F
    or 0x80 per lane, again carry-free.
  - Blend: `(sum & ~mask) | (sat & mask)`.
- **64-bit variant.** Everything is templated on the word type; `H` becomes `0x8080808080808080`. On a 64-bit core
  (Cortex-A, RISC-V RV64) that is 8 lanes per op.
- **Array kernel.** Load/store words with `memcpy` (compiles to one `LDR`/`STR`; legal for any alignment and no
  strict-aliasing violation), scalar loop for the `n % 4` tail.

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d12.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <concepts>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>

// Lanes of int8 packed into an unsigned word (4 in uint32_t, 8 in uint64_t). Lane k = byte k.
template <std::unsigned_integral U>
inline constexpr U kHi = static_cast<U>(~U{0}) / 0xFF * 0x80;   // 0x8080...80: each lane's MSB

// Wrapping add (like ADD8 / vadd.i8): add the low 7 bits (their carry stops at the MSB, which
// is zero in both operands), then fix the MSB with XOR (sum bit = a ^ b ^ carry_in).
template <std::unsigned_integral U>
constexpr U add8_wrap(U a, U b) {
    constexpr U H = kHi<U>;
    return static_cast<U>(((a & ~H) + (b & ~H)) ^ ((a ^ b) & H));
}

// Signed saturating add (like QADD8 / vqadd.s8).
template <std::unsigned_integral U>
constexpr U add8_sat(U a, U b) {
    constexpr U H = kHi<U>;
    const U s = add8_wrap(a, b);
    // Overflow iff a, b have the same sign and the sum's sign differs: MSB of (~(a^b) & (a^s)).
    const U ov = static_cast<U>(~(a ^ b) & (a ^ s) & H);
    // Spread each lane's MSB to a full 0xFF lane mask; 0x80 - 0x01 never borrows across lanes.
    const U mask = static_cast<U>((ov - (ov >> 7)) | ov);
    // Saturation value per lane: 0x7F if a >= 0, 0x80 if a < 0  (0x7F + sign bit, no carry out).
    const U sat = static_cast<U>(static_cast<U>(~H) + ((a & H) >> 7));
    return static_cast<U>((s & ~mask) | (sat & mask));
}

// Array kernel: word-at-a-time with memcpy loads (no alignment or strict-aliasing assumptions),
// scalar tail. On Cortex-M3/M4 each memcpy is a single (unaligned-capable) LDR/STR.
inline std::int8_t sat8(int v) { return static_cast<std::int8_t>(std::clamp(v, -128, 127)); }

void add_sat_i8(const std::int8_t* a, const std::int8_t* b, std::int8_t* out, std::size_t n) {
    std::size_t i = 0;
    for (; i + 4 <= n; i += 4) {
        std::uint32_t wa, wb;
        std::memcpy(&wa, a + i, 4);
        std::memcpy(&wb, b + i, 4);
        const std::uint32_t r = add8_sat(wa, wb);
        std::memcpy(out + i, &r, 4);
    }
    for (; i < n; ++i) out[i] = sat8(a[i] + b[i]);
}

// ---------------------------------------------------------------- tests
template <std::unsigned_integral U>
constexpr std::uint8_t lane(U w, int k) { return static_cast<std::uint8_t>(w >> (8 * k)); }

template <std::unsigned_integral U>
constexpr U with_lane(U w, int k, std::uint8_t v) {
    const U m = static_cast<U>(U{0xFF} << (8 * k));
    return static_cast<U>((w & ~m) | (static_cast<U>(v) << (8 * k)));
}

// Exhaustive per lane: every (x, y) pair in every lane position, other lanes random (catches
// carries leaking into neighbours); all lanes are checked against the scalar reference.
template <std::unsigned_integral U>
void exhaustive() {
    constexpr int kLanes = sizeof(U);
    std::uint64_t rng = 0x9E3779B97F4A7C15ull;
    auto next = [&] { rng ^= rng << 13; rng ^= rng >> 7; rng ^= rng << 17; return static_cast<U>(rng); };
    for (int k = 0; k < kLanes; ++k)
        for (int x = 0; x < 256; ++x)
            for (int y = 0; y < 256; ++y) {
                const U a = with_lane(next(), k, std::uint8_t(x)), b = with_lane(next(), k, std::uint8_t(y));
                const U w = add8_wrap(a, b), s = add8_sat(a, b);
                for (int j = 0; j < kLanes; ++j) {
                    const auto la = static_cast<std::int8_t>(lane(a, j)), lb = static_cast<std::int8_t>(lane(b, j));
                    assert(lane(w, j) == static_cast<std::uint8_t>(la + lb));               // mod 256
                    assert(static_cast<std::int8_t>(lane(s, j)) == sat8(la + lb));
                }
            }
}

int main() {
    // Hand-checked corners, 4 lanes: 127+1, -128+(-1), -1+1, 100+100
    constexpr std::uint32_t a = 0x64FF807Fu, b = 0x6401FF01u;
    static_assert(add8_wrap(a, b) == 0xC8007F80u);      // wraps: 0x80, 0x7F, 0x00, 0xC8
    static_assert(add8_sat(a, b) == 0x7F00807Fu);       // saturates: 127, -128, 0, 127
    static_assert(kHi<std::uint64_t> == 0x8080808080808080ull);
    static_assert(add8_sat<std::uint64_t>(0x7F7F7F7F80808080ull, 0x0101010180808080ull) ==
                  0x7F7F7F7F80808080ull);

    exhaustive<std::uint32_t>();   // 4 x 65536 cases
    exhaustive<std::uint64_t>();   // 8 x 65536 cases

    // Array kernel with odd length (tail path) and misaligned pointers
    alignas(8) std::int8_t x[64], y[64], out[64];
    for (int i = 0; i < 64; ++i) { x[i] = std::int8_t(i * 37 - 100); y[i] = std::int8_t(i * -53 + 90); }
    add_sat_i8(x + 1, y + 3, out + 2, 57);
    for (int i = 0; i < 57; ++i) assert(out[2 + i] == sat8(x[1 + i] + y[3 + i]));
    std::puts("ok");
}
```

## Complexity & bytes moved
| Per 4 lanes (32-bit core) | Scalar int8 | SWAR | ARMv7E-M DSP (M4/M7/M33) |
|---|---|---|---|
| Loads + stores | 8 `LDRSB` + 4 `STRB` | 2 `LDR` + 1 `STR` | 2 `LDR` + 1 `STR` |
| Wrapping add | 4 `ADD` | ~6 ALU ops | 1 `SADD8` |
| Saturating add | 4 x (`ADD` + `SSAT`) or 4 x (add, 2 compares, 2 selects) on M0 | ~16 ALU ops | 1 `QADD8` |

The memory side is the real win: 3 memory ops instead of 12, and on a Cortex-M0+ (2-cycle loads, no `SSAT`,
no DSP) the saturating path goes from ~40+ cycles to ~20 per 4 elements. Exhaustive tests: 4 x 65,536 cases for
32-bit, 8 x 65,536 for 64-bit, each also checking every other lane (random) for cross-lane leakage - runs in ~50 ms.

## When does SWAR beat scalar on MCUs without SIMD?
- **Wins:** memory-bound elementwise ops on int8/int4 (add, sub, average, abs-diff, compare-to-mask, min/max with a
  bit more work), and whenever the core has no DSP extension (M0/M0+/M23, many RISC-V MCUs). Also packing
  checks: "does any byte equal X" (`haszero` trick) for parsers.
- **Loses / ties:** when the op needs a multiply (lane products overflow 8 bits - use `SMLAD` on M4 or widen
  to 16-bit lanes with 2 per word), when data is already in registers one element at a time, or when the tail
  and packing overhead dominate short arrays (n < 16).
- **Headroom trick:** for sums of many int8 values, widen to 16-bit lanes (`uint32` holds 2) and accumulate
  without per-step saturation - the same idea as `SXTB16` + `SMLAD` in CMSIS-NN.

## Relation to NEON / Helium
- NEON (Cortex-A): `vqaddq_s8` saturates 16 lanes per instruction; Helium/MVE (Cortex-M55/M85): `vqadd.s8` on
  128-bit Q registers, with tail predication instead of a scalar tail loop.
- SWAR is the same data-parallel idea inside a general-purpose register: the lane-carry fixups above are exactly what
  the SIMD ALU does for free by cutting the carry chain. Write the scalar reference first, then SWAR, then
  intrinsics - and test all three against each other exhaustively.
- Compilers: GCC/Clang auto-vectorize the scalar saturating loop with NEON/MVE at `-O3`; they will not invent SWAR
  on a scalar core, so on M0 you write it by hand.

## Pitfalls
- Adding the full words and "fixing up" afterwards: the carry has already corrupted the next lane.
- Using `>>` on a signed word to spread sign bits - arithmetic shift smears across lanes; keep everything unsigned.
- Integer promotion with `uint8_t`/`uint16_t` template arguments: `~x` becomes `int`. The code casts back to `U`
  everywhere (and `std::unsigned_integral` rejects signed types).
- `reinterpret_cast<const uint32_t*>(int8_ptr)` for loads: strict-aliasing UB and a possible alignment fault
  (`LDRD`/`LDM` fault on unaligned addresses even on M4). Use `memcpy`.
- Endianness: lane order is memory order after `memcpy`; the algorithm is lane-agnostic, but code that extracts a
  particular lane with shifts assumes little-endian.

## Interview angle / follow-ups
- *Saturating subtract?* `a - b` = `a + (~b + 1)` per lane is awkward because negating `-128` overflows; directly:
  wrapping sub `((a | H) - (b & ~H)) ^ ((a ^ ~b) & H)`, overflow iff signs of `a` and `b` differ and the result's
  sign differs from `a`.
- *Unsigned saturating add (`UQADD8`)?* Carry-out per lane = `((a & b) | ((a | b) & ~sum)) & H`; spread it and OR
  it into the sum (saturate to 0xFF).
- *Why exhaustively test?* 2^16 pairs per lane is trivial, so there is no reason to trust a hand proof of carry logic;
  randomizing the other lanes catches cross-lane leaks a broadcast test would miss.
- *int4?* Same derivation with `H = 0x88888888` (8 nibble lanes) and the mask spread by `>> 3`; saturation
  values become 0x7 / 0x8 - relevant for 4-bit weight/activation packing.
