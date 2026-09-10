# 338. Counting Bits

**Difficulty:** Easy · **Pattern:** Bit manipulation / DP on bits · **Link:** [LeetCode 338](https://leetcode.com/problems/counting-bits/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
For a non-negative `n`, produce an array of length `n + 1` whose entry `i` is the number of set bits in `i`.
Aim for a single linear pass rather than calling popcount on every value.
Example: `n = 5` -> `[0, 1, 1, 2, 1, 2]`.

## Key insight
- `i >> 1` drops the lowest bit, so `bits(i) = bits(i >> 1) + (i & 1)`. The smaller index is already computed.
- Equivalent recurrence: `bits(i) = bits(i & (i - 1)) + 1` (Kernighan: drop the lowest set bit).
- Each entry is O(1) with no branches - the table fills at memory speed.

## Solution (C++, LeetCode signature)
```cpp
#include <array>
#include <bit>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    std::vector<int> countBits(int n) {
        std::vector<int> dp(static_cast<std::size_t>(n) + 1, 0);
        for (int i = 1; i <= n; ++i) dp[i] = dp[i >> 1] + (i & 1);
        return dp;
    }
};
```

## Embedded variant
Two forms. (1) Fill a caller-owned `uint8_t` buffer (a count never exceeds 32, so 1 byte per entry is enough -
4x less memory than `int`). (2) Build the classic 256-entry popcount table at *compile time* with the same recurrence,
so it lives in flash/`.rodata` and costs zero startup time and zero RAM.
```cpp
// out must hold n + 1 bytes. No allocation.
inline void count_bits_u8(std::uint8_t* out, std::uint32_t n) {
    out[0] = 0;
    for (std::uint32_t i = 1; i <= n && i != 0; ++i)  // i != 0 guards the wrap when n == UINT32_MAX
        out[i] = static_cast<std::uint8_t>(out[i >> 1] + (i & 1u));
}

constexpr std::array<std::uint8_t, 256> make_popcount_lut() {
    std::array<std::uint8_t, 256> t{};
    for (std::size_t i = 1; i < 256; ++i) t[i] = static_cast<std::uint8_t>(t[i >> 1] + (i & 1u));
    return t;
}
inline constexpr std::array<std::uint8_t, 256> kPop8 = make_popcount_lut();  // placed in .rodata (flash)

// Count set bits across a byte buffer, e.g. a 1-bit activation map or a sparsity bitmask.
inline std::uint32_t popcount_bytes(const std::uint8_t* p, std::size_t len) {
    std::uint32_t c = 0;
    for (std::size_t i = 0; i < len; ++i) c += kPop8[p[i]];
    return c;
}

static_assert(kPop8[0] == 0 && kPop8[0xFF] == 8 && kPop8[0xA5] == 4);
```

## Complexity
- O(n) time, O(n) output. Each step reads one earlier entry (`i >> 1`, a location already in cache since it is behind
  the write front at half speed) and writes one.
- Output bytes: `int` table = 4(n+1) B; `uint8_t` table = n+1 B. At n = 65535 that is 256 KB vs 64 KB -
  decisive on a device with 256 KB of SRAM.
- `kPop8`: 256 B of flash, built by the compiler; `popcount_bytes` is one load + one add per byte.

## Pitfalls
- `n + 1` with `int n == INT_MAX` overflows; cast to `size_t` before adding.
- The loop `for (uint32_t i = 1; i <= n; ++i)` never terminates when `n == UINT32_MAX` (i wraps to 0). Guard it.
- `vector<int>` is the LeetCode contract; do not return `uint8_t` there. In your own API, pick the narrowest type.
- A LUT indexed by a `char` that may be signed goes negative for bytes >= 0x80 - index with `uint8_t`.

## Interview angle (senior)
- "Compute the table at compile time" is the senior answer: `constexpr` tables replace startup init code and put
  constants in flash instead of RAM (on Cortex-M, `.rodata` stays in flash; `.data` is copied to RAM at boot).
  The same pattern builds requantization tables, sigmoid/tanh LUTs for int8, CRC tables, and gamma curves.
- Follow-up: *LUT vs `std::popcount` vs SWAR?* LUT = memory loads (fine if hot in cache, 256 B flash); SWAR = pure ALU;
  hardware popcount beats both where it exists. On MCUs with flash wait states, a LUT in flash may be slower than SWAR.
- Follow-up: *how many bytes does `kPop8` cost if declared non-constexpr `static uint8_t[]` with an init loop?* 256 B of
  RAM plus the init code - and it is mutable, so it could be corrupted.
- Follow-up: *DP connection?* This is the smallest example of reusing overlapping subproblems - the same shape as
  prefix sums for integral images.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
int main() {
    Solution s;
    assert((s.countBits(0) == std::vector<int>{0}));
    assert((s.countBits(2) == std::vector<int>{0, 1, 1}));
    assert((s.countBits(5) == std::vector<int>{0, 1, 1, 2, 1, 2}));
    auto big = s.countBits(100000);
    for (int i = 0; i <= 100000; ++i) assert(big[i] == std::popcount(static_cast<unsigned>(i)));

    std::uint8_t buf[1025];
    count_bits_u8(buf, 1024);
    for (std::uint32_t i = 0; i <= 1024; ++i) assert(buf[i] == std::popcount(i));
    count_bits_u8(buf, 0); assert(buf[0] == 0);
    for (unsigned i = 0; i < 256; ++i) assert(kPop8[i] == std::popcount(i));

    const std::uint8_t mask[] = {0xFF, 0x00, 0x81, 0x10};
    assert(popcount_bytes(mask, 4) == 11);
    assert(popcount_bytes(mask, 0) == 0);
    puts("ok");
}
```
