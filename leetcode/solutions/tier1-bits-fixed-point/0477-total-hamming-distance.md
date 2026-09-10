# 477. Total Hamming Distance

**Difficulty:** Medium · **Pattern:** Bit manipulation / bit-plane counting · **Link:** [LeetCode 477](https://leetcode.com/problems/total-hamming-distance/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an array of non-negative integers, add up the Hamming distance (number of differing bit positions) over
every unordered pair of elements. Example: `[4, 14, 2]` -> pairs (4,14)=2, (4,2)=2, (14,2)=2, total `6`.

## Key insight
- Transpose the problem: instead of iterating over O(n^2) pairs, iterate over the 32 bit positions (bit planes).
- At bit `b`, if `c` elements have a 1, then exactly `c * (n - c)` pairs differ at that bit.
- Total = sum over bits of `c_b * (n - c_b)`. O(32 n) instead of O(n^2).

## Solution (C++, LeetCode signature)
```cpp
#include <bit>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <random>
#include <vector>

class Solution {
public:
    int totalHammingDistance(std::vector<int>& nums) {
        const long long n = static_cast<long long>(nums.size());
        long long total = 0;
        for (int b = 0; b < 32; ++b) {
            long long ones = 0;
            for (int x : nums) ones += (static_cast<uint32_t>(x) >> b) & 1u;  // unsigned: no sign-bit games
            total += ones * (n - ones);  // every (1, 0) pair at bit b differs exactly there
        }
        return static_cast<int>(total);
    }
};
```

## Embedded variant
Two things matter on a real target: memory passes and data layout. (a) keeps 32 counters and reads memory once;
(b) works directly on packed int8 data with SWAR popcounts.

```cpp
// (a) One pass over memory with 32 counters: each word is loaded once instead of 32 times
//     (the bit-outer loop above streams the whole array 32x). Cost ~ popcount(x) per word.
uint64_t total_hamming_u32(const uint32_t* v, size_t n) {
    uint32_t ones[32] = {};
    for (size_t i = 0; i < n; ++i)
        for (uint32_t x = v[i]; x != 0; x &= x - 1) ++ones[std::countr_zero(x)];
    uint64_t total = 0;
    for (int b = 0; b < 32; ++b) total += uint64_t{ones[b]} * (n - ones[b]);
    return total;
}

// (b) int8 codes (e.g. quantized activations / binary-net weights) packed 4 per 32-bit word.
//     Bit-plane b of all 4 lanes is isolated by one AND with 0x01010101 << b, so one popcount
//     counts 4 elements at once: SWAR bit-plane transposition without unpacking.
uint64_t total_hamming_u8(const uint8_t* p, size_t n) {
    uint32_t ones[8] = {};
    size_t i = 0;
    for (; i + 4 <= n; i += 4) {
        uint32_t w;
        std::memcpy(&w, p + i, 4);  // unaligned-safe, no strict-aliasing UB; compiles to one load
        for (int b = 0; b < 8; ++b) ones[b] += static_cast<uint32_t>(std::popcount(w & (0x01010101u << b)));
    }
    for (; i < n; ++i)  // tail
        for (int b = 0; b < 8; ++b) ones[b] += (p[i] >> b) & 1u;
    uint64_t total = 0;
    for (int b = 0; b < 8; ++b) total += uint64_t{ones[b]} * (n - ones[b]);
    return total;
}
```

## Complexity
- LeetCode form: O(32 n) time, O(1) space, but 32 full passes over the array - fine in L1, wasteful from DRAM/flash.
- (a): one pass, O(n + total set bits) time; the 32-entry counter array (128 B) stays in registers/L1.
- (b): per 4 bytes, 8 AND+popcount ops, one 32-bit load; bytes moved = n exactly once. On cores with a vector
  SIMD (NEON, Helium) the same structure widens to 16 byte lanes per instruction.

## Pitfalls
- Shifting a negative `int` right is implementation-defined pre-C++20; cast to `uint32_t` first.
- `c * (n - c)` can reach n^2/4 per bit; accumulate in 64-bit when n is not bounded by LeetCode's 10^4.
- Loop over all 32 bits (or `std::bit_width` of the OR of all elements) - stopping at bit 30 is only valid for
  LeetCode's non-negative inputs.
- Type-punning `uint8_t*` to `uint32_t*` is an aliasing/alignment bug; use `std::memcpy` (free after optimization).

## Interview angle (senior)
- **Why it matters:** this is the exact kernel of binary / XNOR networks and hashing-based retrieval: distance =
  `popcount(a ^ b)`, and bit-plane decomposition is how bit-serial accelerators and some int4/int8 kernels work
  (process weight bit b, shift, accumulate).
- **"Pairwise distance between two packed vectors?"** XOR word-by-word + popcount; on Cortex-M without a popcount
  instruction use the SWAR `0x55../0x33../0x0F..` reduction or a 256-entry LUT (256 B of flash).
- **"Why not iterate bits outer on a microcontroller?"** 32 passes over flash-resident data is 32x the bus traffic;
  flip the loops (variant a) or transpose into bit planes once, offline, if the data is constant (weights).
- **"Can you vectorize (b)?"** Yes: with 16-byte vectors, `(v >> b) & 1` leaves a 0/1 in every byte lane; add
  that into 8-bit lane counters and flush them into 32-bit totals every 255 iterations, before they can wrap.

## Quick test
```cpp
static uint64_t brute(const std::vector<uint32_t>& v) {
    uint64_t t = 0;
    for (size_t i = 0; i < v.size(); ++i)
        for (size_t j = i + 1; j < v.size(); ++j) t += static_cast<uint64_t>(std::popcount(v[i] ^ v[j]));
    return t;
}

int main() {
    Solution s;
    std::vector<int> a{4, 14, 2};
    assert(s.totalHammingDistance(a) == 6);
    std::vector<int> b{4, 14, 4};
    assert(s.totalHammingDistance(b) == 4);
    std::vector<int> one{7};
    assert(s.totalHammingDistance(one) == 0);
    std::vector<int> neg{-1, 0};  // sign bit counts too: 32 differing bits
    assert(s.totalHammingDistance(neg) == 32);

    std::mt19937 rng(42);
    for (int trial = 0; trial < 200; ++trial) {
        const size_t n = rng() % 40;
        std::vector<uint32_t> v(n);
        std::vector<int> vi(n);
        std::vector<uint8_t> bytes(n);
        for (size_t i = 0; i < n; ++i) {
            v[i] = rng() & 0x3FFFFFFFu;  // LeetCode range: 0..1e9 < 2^30
            vi[i] = static_cast<int>(v[i]);
            bytes[i] = static_cast<uint8_t>(rng());
        }
        const uint64_t ref = brute(v);
        assert(static_cast<uint64_t>(s.totalHammingDistance(vi)) == ref);
        assert(total_hamming_u32(v.data(), n) == ref);
        std::vector<uint32_t> widened(bytes.begin(), bytes.end());
        assert(total_hamming_u8(bytes.data(), n) == brute(widened));
    }
    assert(total_hamming_u32(nullptr, 0) == 0);
    puts("ok");
}
```
