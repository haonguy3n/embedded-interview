# 136. Single Number

**Difficulty:** Easy · **Pattern:** Bit manipulation / XOR reduction · **Link:** [LeetCode 136](https://leetcode.com/problems/single-number/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
In a non-empty integer array every value occurs exactly twice except one value that occurs once. Find that value in
linear time using only constant extra memory.
Example: `[4, 1, 2, 1, 2]` -> `4`.

## Key insight
- XOR is associative and commutative, `x ^ x == 0`, and `x ^ 0 == x`.
- XOR-ing everything cancels every pair, leaving the lone value. Order does not matter.
- It is a reduction, so it parallelizes and vectorizes trivially (split, reduce each chunk, XOR the partials).

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <functional>
#include <numeric>
#include <vector>

class Solution {
public:
    int singleNumber(std::vector<int>& nums) {
        int acc = 0;
        for (int x : nums) acc ^= x;  // XOR on negative ints is well-defined (bitwise, no overflow)
        return acc;
        // Library: return std::reduce(nums.begin(), nums.end(), 0, std::bit_xor<>{});
    }
};
```

## Embedded variant
Raw pointer + length on `uint32_t` words, with four independent accumulators. A single accumulator makes every XOR
depend on the previous one (a 1-cycle dependency chain); four chains let a dual-issue or superscalar core retire more
than one XOR per cycle and let the compiler map lanes onto SIMD registers.
```cpp
inline std::uint32_t xor_reduce(const std::uint32_t* a, std::size_t n) {
    std::uint32_t x0 = 0, x1 = 0, x2 = 0, x3 = 0;
    std::size_t i = 0;
    for (; i + 4 <= n; i += 4) {  // i + 4 <= n (not i < n - 3) avoids unsigned underflow for n < 3
        x0 ^= a[i]; x1 ^= a[i + 1]; x2 ^= a[i + 2]; x3 ^= a[i + 3];
    }
    for (; i < n; ++i) x0 ^= a[i];  // tail
    return (x0 ^ x1) ^ (x2 ^ x3);
}
```

## Complexity
- O(n) time, O(1) space. Pure streaming: 4 bytes read per element, no writes - bandwidth-bound on anything with SIMD.
- The hash-set or sort approaches are O(n) space or O(n log n) time; XOR beats both on every axis.

## Pitfalls
- Only valid when every other value appears an *even* number of times; with triples use LC 137's counter approach.
- Summation tricks (`2 * sum(set) - sum(all)`) overflow; XOR cannot overflow.
- Unrolled loops: write the bound as `i + 4 <= n`, never `i < n - 3` with `size_t` (wraps when n < 3).
- Empty input returns 0, which is indistinguishable from "the single value is 0" - the problem rules out empty input,
  but a production API should signal it.

## Interview angle (senior)
- XOR reductions are the basis of parity checks, simple checksums over weight blobs, RAID-style erasure codes, and
  bit-sliced arithmetic. Linear-over-GF(2) reasoning shows up again in CRCs and ECC for memories holding model weights.
- Follow-up: *why multiple accumulators?* Latency vs throughput: the chain length bounds IPC. Same trick applies to
  int32 MAC accumulators in a dot product (with the caveat that integer adds are reassociable, float adds are not
  without `-ffast-math`).
- Follow-up: *two unique values?* LC 260: split by a differing bit. *Appears three times?* LC 137: per-bit mod-3 counters.
- Follow-up: *data arrives over UART in chunks?* The accumulator is the whole state - XOR each chunk as it lands.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
int main() {
    Solution s;
    std::vector<int> a{2, 2, 1}, b{4, 1, 2, 1, 2}, c{1}, d{-7, INT_MIN, -7, 3, INT_MIN};
    assert(s.singleNumber(a) == 1);
    assert(s.singleNumber(b) == 4);
    assert(s.singleNumber(c) == 1);
    assert(s.singleNumber(d) == 3);
    assert(std::reduce(b.begin(), b.end(), 0, std::bit_xor<>{}) == 4);

    const std::uint32_t w[] = {9, 0xDEADBEEF, 5, 9, 5, 0xFFFFFFFF, 0xDEADBEEF, 0xFFFFFFFF, 42};
    for (std::size_t n = 0; n <= 3; ++n) {  // short inputs exercise the tail-only path
        std::uint32_t ref = 0;
        for (std::size_t i = 0; i < n; ++i) ref ^= w[i];
        assert(xor_reduce(w, n) == ref);
    }
    assert(xor_reduce(w, 9) == 42);
    puts("ok");
}
```
