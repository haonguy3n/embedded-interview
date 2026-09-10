# 268. Missing Number

**Difficulty:** Easy · **Pattern:** XOR cancellation / arithmetic series · **Link:** [LeetCode 268](https://leetcode.com/problems/missing-number/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
An array holds `n` distinct values taken from `0..n`, so exactly one value in that range is absent. Return it using
O(1) extra memory. Example: `[3, 0, 1]` (n = 3) -> `2`; `[0]` -> `1`.

## Key insight
- XOR: `x ^ x = 0` and XOR is commutative, so XOR-ing all indices `0..n` with all values cancels every present number
  and leaves the missing one. No carries, so it **cannot overflow** for any n.
- Sum: `n(n+1)/2 - sum(nums)`. Correct mathematically, but `n(n+1)/2` overflows `int32` once n > 65535 (the product
  `n*(n+1)` alone overflows at n = 46341). Fix by using unsigned (modular arithmetic still gives the right answer,
  because the true result is in range) or by interleaving `+i - nums[i]` so the running value stays small.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <numeric>
#include <vector>

class Solution {
public:
    int missingNumber(std::vector<int>& nums) {
        const int n = static_cast<int>(nums.size());
        int x = n;  // include index n, which has no slot in the array
        for (int i = 0; i < n; ++i) x ^= i ^ nums[i];
        return x;
    }

    // Sum variant done safely: unsigned wraps mod 2^32 and the true answer fits, so the result is exact.
    int missingNumberSum(const std::vector<int>& nums) {
        const uint32_t n = static_cast<uint32_t>(nums.size());
        uint32_t acc = n;
        for (uint32_t i = 0; i < n; ++i) acc += i - static_cast<uint32_t>(nums[i]);
        return static_cast<int>(acc);
    }
};
```

## Embedded variant
Real-world form: detecting which packet sequence number / buffer slot is missing. With one missing item XOR works;
with **several** missing (lost frames in a window) a bitmap of the window is the robust O(n/8)-byte answer. Here: a
fixed-capacity bitmap over a window of sequence numbers, with no heap.
```cpp
template <size_t N>  // window size in slots
struct SeqBitmap {
    uint32_t words[(N + 31) / 32] = {};
    void mark(uint32_t seq) { words[seq / 32] |= 1u << (seq % 32); }
    // Writes up to max_out missing slot numbers in [0, N) to out; returns how many were written.
    size_t missing(uint32_t* out, size_t max_out) const {
        size_t k = 0;
        for (size_t w = 0; w < (N + 31) / 32 && k < max_out; ++w) {
            uint32_t holes = ~words[w];
            if (w == N / 32) holes &= (N % 32) ? ((1u << (N % 32)) - 1) : 0;  // ignore bits past N
            while (holes && k < max_out) {
                const uint32_t b = static_cast<uint32_t>(__builtin_ctz(holes));
                out[k++] = static_cast<uint32_t>(w * 32 + b);
                holes &= holes - 1;  // clear lowest set bit
            }
        }
        return k;
    }
};
```

## Complexity
- XOR / sum: O(n) time, O(1) space, one streaming read of the array - memory bandwidth bound; auto-vectorizes.
- Bitmap: O(N) bits of storage, O(N/32) words scanned; `ctz` makes the scan proportional to the number of holes.

## Pitfalls
- `n * (n + 1) / 2` in `int`: signed overflow is UB for n >= 46341. Use `int64_t`, `uint32_t`, or the interleaved
  form.
- Forgetting to seed XOR with `n` (the index that has no array slot) - fails whenever the missing number is `n`.
- Sorting first (O(n log n), mutates input) or a `std::vector<bool>` "seen" array (O(n) memory) - both miss the point.
- XOR trick requires *exactly one* missing value and distinct values; with duplicates it breaks.

## Interview angle (senior)
- XOR vs sum is the whole question: the senior answer names the overflow threshold and explains why modular
  (unsigned) arithmetic still yields the exact answer when the final result is known to be in range.
- Follow-up: *two missing numbers?* XOR gives `a ^ b`; pick any set bit of it to partition values into two groups,
  XOR each group separately (LeetCode 260 idea).
- Follow-up: *data arrives as a stream you cannot store?* XOR and the unsigned sum are both single-pass, O(1) state.
- Embedded tie-in: the same XOR property underlies parity/RAID-5 recovery of one lost block and simple checksums;
  the bitmap is how a receiver builds a NACK list for lost sensor packets.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<int> a{3, 0, 1}, b{0, 1}, c{9, 6, 4, 2, 3, 5, 7, 0, 1}, d{0}, e{1};
    assert(s.missingNumber(a) == 2 && s.missingNumberSum(a) == 2);
    assert(s.missingNumber(b) == 2 && s.missingNumberSum(b) == 2);
    assert(s.missingNumber(c) == 8 && s.missingNumberSum(c) == 8);
    assert(s.missingNumber(d) == 1 && s.missingNumberSum(d) == 1);
    assert(s.missingNumber(e) == 0 && s.missingNumberSum(e) == 0);

    // Large n where the naive int sum n(n+1)/2 would overflow.
    const int n = 100000;
    std::vector<int> big(n);
    std::iota(big.begin(), big.end(), 0);
    big[77777] = n;  // 77777 missing, n present
    assert(s.missingNumber(big) == 77777 && s.missingNumberSum(big) == 77777);

    SeqBitmap<70> bm;
    for (uint32_t i = 0; i < 70; ++i)
        if (i != 3 && i != 40 && i != 69) bm.mark(i);
    uint32_t out[8];
    const size_t k = bm.missing(out, 8);
    assert(k == 3 && out[0] == 3 && out[1] == 40 && out[2] == 69);
    assert(bm.missing(out, 1) == 1 && out[0] == 3);
    SeqBitmap<64> full;
    for (uint32_t i = 0; i < 64; ++i) full.mark(i);
    assert(full.missing(out, 8) == 0);
    puts("ok");
}
```
