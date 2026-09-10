# 372. Super Pow

**Difficulty:** Medium · **Pattern:** Modular exponentiation · **Link:** [LeetCode 372](https://leetcode.com/problems/super-pow/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Compute `a^b mod 1337`, where `a` is a positive int and the exponent `b` is a huge number given as an array of its
decimal digits (most significant first). Example: `a = 2, b = [1, 0]` -> `1024`.

## Key insight
- Treat the digit array like Horner's rule: if `E` is the prefix and `d` the next digit, `a^(10E + d) = (a^E)^10 * a^d`.
  One pass over the digits, each step two small modular powers.
- Reduce modulo `m` after **every** multiply so nothing overflows: with `m = 1337`, operands are < 1337 and
  products < 1337^2 < 2^21 - plain `uint32_t` is enough.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <vector>

class Solution {
public:
    int superPow(int a, std::vector<int>& b) {
        constexpr uint32_t kMod = 1337;
        const uint32_t base = static_cast<uint32_t>(a) % kMod;
        uint32_t r = 1;
        // Horner over decimal digits: a^(10*E + d) = (a^E)^10 * a^d. Every value stays < 1337.
        for (int d : b) r = powmod(r, 10, kMod) * powmod(base, static_cast<uint32_t>(d), kMod) % kMod;
        return static_cast<int>(r);
    }

private:
    static uint32_t powmod(uint32_t x, uint32_t e, uint32_t m) {  // m < 2^16 so x*x < 2^32
        uint32_t r = 1 % m;
        x %= m;
        for (; e != 0; e >>= 1) {
            if (e & 1u) r = r * x % m;
            x = x * x % m;
        }
        return r;
    }
};
```

## Embedded variant
For an arbitrary 32-bit modulus the product needs 64 bits. The digit stream is consumed with constant state.

```cpp
// General modulus m < 2^32: products need a 64-bit intermediate. The exponent is streamed
// most-significant digit first (e.g. arriving over a link) with O(1) state - no bignum ever built.
constexpr uint32_t mulmod32(uint32_t a, uint32_t b, uint32_t m) {
    return static_cast<uint32_t>(static_cast<uint64_t>(a) * b % m);
}

constexpr uint32_t powmod32(uint32_t x, uint32_t e, uint32_t m) {
    uint32_t r = 1 % m;  // 1 % m handles m == 1
    x %= m;
    for (; e != 0; e >>= 1) {
        if (e & 1u) r = mulmod32(r, x, m);
        x = mulmod32(x, x, m);
    }
    return r;
}

// digits: decimal digits of the exponent, MSB first, each 0..9. Precondition m >= 1.
uint32_t super_pow(uint32_t a, const uint8_t* digits, size_t n, uint32_t m) {
    uint32_t r = 1 % m;
    for (size_t i = 0; i < n; ++i) r = mulmod32(powmod32(r, 10, m), powmod32(a, digits[i], m), m);
    return r;
}

static_assert(powmod32(2, 10, 1000) == 24 && powmod32(5, 0, 1) == 0);
```

## Complexity
- Time O(len(b) * log 10) = O(len(b)) modular multiplies (~8 per digit), O(1) extra space.
- Each `uint64 % uint32` on a 32-bit MCU is a library call (`__aeabi_uldivmod`, tens to hundreds of cycles) -
  that, not the multiply, dominates.

## Pitfalls
- Reducing only at the end: `x * x` overflows after a couple of squarings. Reduce after every multiply.
- For `m` near 2^32, `a * b` needs 64 bits; for `m` near 2^64 you need a 128-bit product (`unsigned __int128`
  where available, otherwise Montgomery or a 64-bit `mulmod` by shift-and-add).
- `1 % m`, not `1`: when `m == 1` every result must be 0.
- Euler shortcut `b mod phi(1337) = b mod 1140` is only valid when `gcd(a, 1337) = 1`; for `a = 7 * k` it gives wrong
  answers unless you use the generalized form (`b mod phi + phi` for large b). Horner avoids the question entirely.
- `a` up to 2^31-1: reduce `a % m` first.

## Interview angle (senior)
- **Why it matters:** modular exponentiation is the core of RSA signature verification in secure boot and
  firmware-update checks on edge devices; the "stream the exponent, keep O(1) state" idea applies to any
  associative fold over data you cannot buffer.
- **"How do you make the modular multiply fast on an MCU?"** Avoid the divide: **Barrett** reduction (precompute
  `floor(2^k / m)`, reduce with multiplies and shifts) or **Montgomery** multiplication (keep values in Montgomery
  form, reduction is multiply + shift). Both are standard in embedded crypto libraries.
- **"Is this constant-time?"** No: the branch on exponent bits leaks the exponent via timing. For secret exponents
  use a Montgomery ladder or always-multiply-and-select. Public-exponent verification (e = 65537) does not care.
- **"Why is 1337 convenient?"** `1337 < 2^16`, so products fit in 32 bits - the same reasoning as choosing int16
  operands so an int32 accumulator cannot overflow in a dot product.

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> b{3};
    assert(s.superPow(2, b) == 8);
    b = {1, 0};
    assert(s.superPow(2, b) == 1024);
    b = {4, 3, 3, 8, 5, 2};
    assert(s.superPow(1, b) == 1);
    b = {2, 0, 0};
    assert(s.superPow(2147483647, b) == 1198);
    b = {0};
    assert(s.superPow(5, b) == 1);  // a^0 = 1
    b = {1};
    assert(s.superPow(1337, b) == 0);  // a multiple of the modulus

    std::mt19937 rng(11);
    const uint32_t mods[] = {1337, 4294967291u /* largest 32-bit prime */, 1u << 31, 97, 1};
    for (int t = 0; t < 2000; ++t) {
        const uint32_t m = mods[t % 5];
        const uint32_t a = rng();
        const uint32_t e = rng() % 5000;
        uint8_t digs[4] = {uint8_t(e / 1000), uint8_t(e / 100 % 10), uint8_t(e / 10 % 10), uint8_t(e % 10)};
        uint64_t ref = 1 % m;  // brute force: e repeated multiplies
        for (uint32_t i = 0; i < e; ++i) ref = ref * (a % m) % m;
        assert(super_pow(a, digs, 4, m) == ref);
        assert(powmod32(a, e, m) == ref);
        if (m == 1337 && a <= INT32_MAX) {
            std::vector<int> bv(digs, digs + 4);
            assert(static_cast<uint64_t>(s.superPow(static_cast<int>(a), bv)) == ref);
        }
    }
    puts("ok");
}
```
