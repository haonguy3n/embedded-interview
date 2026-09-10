# 137. Single Number II

**Difficulty:** Medium · **Pattern:** Bit manipulation / bit-sliced counters · **Link:** [LeetCode 137](https://leetcode.com/problems/single-number-ii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Every value in an integer array occurs exactly three times, except one value that occurs once. Return that value using
linear time and constant extra memory.
Example: `[0, 1, 0, 1, 0, 1, 99]` -> `99`.

## Key insight
- XOR no longer works (three copies XOR to one copy). Instead count, per bit position, how many inputs have that bit
  set - modulo 3. Tripled values contribute 0 mod 3; the survivor bits are exactly the single value.
- A mod-3 counter needs 2 bits. Store the low bit of all 32 counters in one word `ones` and the high bit in `twos`:
  two *bit-planes*, 32 counters updated in parallel with a handful of logic ops (bit-slicing).
- State per lane `(twos, ones)`: `0 = (0,0) -> 1 = (0,1) -> 2 = (1,0) -> 0`. Update on input bit `x`:
  `ones = (ones ^ x) & ~twos; twos = (twos ^ x) & ~ones;` (the second line uses the *new* `ones`).
- After the pass, lanes holding count 1 have `ones = 1`, so `ones` is the answer.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    int singleNumber(std::vector<int>& nums) {
        std::uint32_t ones = 0, twos = 0;  // bit-planes of 32 parallel mod-3 counters
        for (int v : nums) {
            const auto x = static_cast<std::uint32_t>(v);  // unsigned: sign bit is just bit 31
            ones = (ones ^ x) & ~twos;
            twos = (twos ^ x) & ~ones;
        }
        return static_cast<int>(ones);  // well-defined modular conversion in C++20
    }
};
```

## Embedded variant
Raw pointer + length. The two-plane state machine is the tight version; the per-bit counter version generalizes to
"every value appears k times except one" for any k, using a fixed 32-byte counter array on the stack.
```cpp
inline std::uint32_t single_mod3(const std::uint32_t* a, std::size_t n) {
    std::uint32_t ones = 0, twos = 0;
    for (std::size_t i = 0; i < n; ++i) {
        ones = (ones ^ a[i]) & ~twos;
        twos = (twos ^ a[i]) & ~ones;
    }
    return ones;
}

// General k >= 2: 32 counters, each kept in [0, k). O(32 n) but branch-light and obvious to review.
inline std::uint32_t single_mod_k(const std::uint32_t* a, std::size_t n, std::uint8_t k) {
    std::uint8_t cnt[32] = {};
    for (std::size_t i = 0; i < n; ++i)
        for (unsigned b = 0; b < 32; ++b) {
            cnt[b] = static_cast<std::uint8_t>(cnt[b] + ((a[i] >> b) & 1u));
            if (cnt[b] == k) cnt[b] = 0;  // compiles to a conditional select, no data-dependent branch needed
        }
    std::uint32_t r = 0;
    for (unsigned b = 0; b < 32; ++b) r |= static_cast<std::uint32_t>(cnt[b] != 0) << b;
    return r;
}
```

## Complexity
- Bit-plane version: O(n) time, 4 logic ops per element, 8 bytes of state. One streaming read of the input.
- Per-bit counters: O(32 n) time, 32 bytes of state; vectorizes well (32 lanes of uint8 fit one 256-bit register).
- Sum-of-set tricks (`(3 * sum(set) - sum(all)) / 2`) need O(n) memory for the set and overflow - avoid.

## Pitfalls
- Updating `twos` with the *old* `ones` breaks the state machine; order matters.
- Working on signed `int`: `~` and `^` are fine, but shifting negative values (`v >> b`) in the per-bit version is
  implementation-defined before C++20 and sign-extends - use `uint32_t`.
- Converting the result back: `static_cast<int>(uint32_t)` is modular in C++20 (was implementation-defined before).
- Negative singletons: the sign bit is simply bit 31's counter - no special case, which is a good sign you did it right.
- Per-bit counter width: `uint8_t` is enough because it is reduced mod k after every add (requires k <= 255).

## Interview angle (senior)
- Bit-slicing - storing bit *i* of many small counters in one machine word and updating them with logic ops - is how
  binary/ternary networks and some popcount-accumulate kernels run on scalar cores, and how bitsliced crypto is done.
  Recognising `(ones, twos)` as a 2-bit counter per lane is the senior insight; memorizing the formula is not.
- Follow-up: *derive the update from the truth table.* Write the 3-state table for `(twos, ones, x)`, then minimize -
  interviewers want to see you derive it, not recite it.
- Follow-up: *k = 5?* Needs 3 bit-planes (ceil(log2 5)); the generic counter array is simpler to verify.
- Follow-up: *singleton appears twice, others three times?* Then answer is `twos`, not `ones`.
- Follow-up: *data too big to store?* The state is 8 bytes - a pure streaming reducer over a sensor or network feed.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
int main() {
    Solution s;
    std::vector<int> a{2, 2, 3, 2}, b{0, 1, 0, 1, 0, 1, 99}, c{-2, -2, 1, 1, 4, 1, 4, 4, -4, -2};
    std::vector<int> d{INT_MIN, INT_MIN, INT_MIN, INT_MAX}, e{7};
    assert(s.singleNumber(a) == 3);
    assert(s.singleNumber(b) == 99);
    assert(s.singleNumber(c) == -4);
    assert(s.singleNumber(d) == INT_MAX);
    assert(s.singleNumber(e) == 7);

    const std::uint32_t x[] = {5, 0xFFFFFFFFu, 5, 9, 0xFFFFFFFFu, 5, 0xFFFFFFFFu};
    assert(single_mod3(x, 7) == 9);
    assert(single_mod_k(x, 7, 3) == 9);
    const std::uint32_t y[] = {8, 8, 8, 8, 8, 0x80000000u, 1, 1, 1, 1, 1};
    assert(single_mod_k(y, 11, 5) == 0x80000000u);
    const std::uint32_t z[] = {3, 3, 6};
    assert(single_mod_k(z, 3, 2) == 6);  // k = 2 is plain XOR
    assert(single_mod3(z, 0) == 0);
    puts("ok");
}
```
