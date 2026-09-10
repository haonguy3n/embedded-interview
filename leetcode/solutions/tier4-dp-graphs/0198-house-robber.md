# 198. House Robber

**Difficulty:** Medium · **Pattern:** 1D DP / two-scalar rolling state · **Link:** [LeetCode 198](https://leetcode.com/problems/house-robber/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
A row of houses each holds some non-negative amount. Choose a set of houses with no two adjacent ones and
maximize the total. Example: `[2,7,9,3,1]` gives 12 (2 + 9 + 1). `[1,2,3,1]` gives 4 (1 + 3).

## Key insight
- At house i you either skip it (keep `best[i-1]`) or rob it (`best[i-2] + nums[i]`).
  `best[i] = max(best[i-1], best[i-2] + nums[i])`.
- The recurrence reads only the two previous entries, so the O(n) table becomes **two scalars** that shift
  each step. This is the smallest possible rolling window.
- Starting both scalars at 0 handles empty and single-house inputs without special cases.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    int rob(std::vector<int>& nums) {
        // dp[i] = max(dp[i-1], dp[i-2] + nums[i]) only ever looks two steps
        // back, so the whole table collapses into two scalars.
        int prev2 = 0;   // best total up to house i-2
        int prev1 = 0;   // best total up to house i-1
        for (int x : nums) {
            int cur = std::max(prev1, prev2 + x);   // skip house i, or rob it
            prev2 = prev1;
            prev1 = cur;
        }
        return prev1;
    }
};
```

## Embedded variant
This version takes raw pointer plus length, uses a wide accumulator and a branch-free select, and handles the
circular follow-up by reusing the linear kernel on two subranges (no copies).
```cpp
#include <cstddef>
#include <cstdint>

// Raw pointer + length, unsigned values, 64-bit accumulator (n * UINT32_MAX
// cannot overflow for any realistic n), and a select instead of a branch:
// the compiler emits a cmov / csel / IT-block, so no misprediction on
// data-dependent choices.
inline std::uint64_t rob_linear(const std::uint32_t* v, std::size_t n) noexcept {
    std::uint64_t prev2 = 0, prev1 = 0;
    for (std::size_t i = 0; i < n; ++i) {
        const std::uint64_t take = prev2 + v[i];
        const std::uint64_t cur = take > prev1 ? take : prev1;
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}

// Follow-up (LC 213, houses in a circle): first and last are adjacent, so
// the answer is the better of "exclude the last" and "exclude the first".
inline std::uint64_t rob_circular(const std::uint32_t* v, std::size_t n) noexcept {
    if (n == 1) return v[0];
    const std::uint64_t a = rob_linear(v, n - 1);
    const std::uint64_t b = rob_linear(v + 1, n - 1);
    return a > b ? a : b;
}
```

## Complexity
- Time O(n), one streaming pass. Space O(1): two registers, versus 4n bytes for the dp table.
- Every element is read once and nothing is written, so it runs at memory bandwidth. The loop-carried
  dependency (`prev1` feeds the next `cur`) limits it to about 2 cycles per element (an add plus a select),
  but it's latency-bound, not memory-bound.

## Pitfalls
- Indexing `dp[i-2]` for `i < 2` without guards. The scalars starting at 0 avoid the special cases entirely.
- Updating `prev2 = prev1` **after** computing `cur` from the old values. Getting the order wrong reuses the
  new value.
- 32-bit overflow of the sum. LeetCode bounds it (n <= 100, values <= 400), but general data needs a wider
  accumulator (`uint64_t`, as in the int8 dot-product rule).
- Circular version with n == 1: both subranges are empty, so return `v[0]` directly.
- Greedy "take every other house" (odds vs evens) fails on inputs like `[2,1,1,2]`, where the answer is 4 = first + last.

## Interview angle (senior)
- **"Generalize the rolling window."** If the recurrence looks back k steps, keep a k-entry ring (or k
  registers). If it looks back one row in 2D, keep one row. Say this rule out loud for every DP question.
- **"Why branch-free?"** The skip/take decision depends on the data and is unpredictable, so a mispredict
  costs 10-20 cycles on an A-class core. A select compiles to `csel` (AArch64), `cmov` (x86), or an IT block
  (Thumb-2). Check the assembly rather than assuming it.
- **"Reconstruct which houses."** You can't do it from two scalars. Either keep a 1-bit decision per house
  (n/8 bytes, a bitset) and backtrack, or recompute the table. Storing decisions as bits is the classic
  embedded compromise.
- **"Where is this shape in ML inference?"** It's a 2-state Viterbi / HMM forward pass (a max-plus
  recurrence with a small state). CTC and beam decoding for on-device ASR use exactly this rolling-state
  structure with a wider state.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

// Exhaustive: try every subset with no two adjacent (circular optional).
static std::uint64_t brute(const std::vector<std::uint32_t>& v, bool circular) {
    const std::size_t n = v.size();
    std::uint64_t best = 0;
    for (std::uint32_t m = 0; m < (1u << n); ++m) {
        if (m & (m >> 1)) continue;                                   // adjacent pair
        if (circular && n > 1 && (m & 1u) && (m >> (n - 1) & 1u)) continue;
        std::uint64_t s = 0;
        for (std::size_t i = 0; i < n; ++i)
            if (m >> i & 1u) s += v[i];
        best = std::max(best, s);
    }
    return best;
}

int main() {
    Solution s;
    std::vector<int> a{1, 2, 3, 1}, b{2, 7, 9, 3, 1}, e{}, one{5};
    assert(s.rob(a) == 4);            // 1 + 3
    assert(s.rob(b) == 12);           // 2 + 9 + 1
    assert(s.rob(e) == 0 && s.rob(one) == 5);

    std::uint32_t c[] = {2, 3, 2};
    assert(rob_circular(c, 3) == 3);  // LC 213 example: 2 and 2 are adjacent
    std::uint32_t big[] = {UINT32_MAX, 0, UINT32_MAX};
    assert(rob_linear(big, 3) == 2ull * UINT32_MAX);   // would overflow 32 bits
    assert(rob_linear(big, 0) == 0);

    std::mt19937 rng(17);
    for (int iter = 0; iter < 2000; ++iter) {
        std::vector<std::uint32_t> v(1 + rng() % 12);
        for (auto& x : v) x = rng() % 400;
        std::vector<int> vi(v.begin(), v.end());
        assert(static_cast<std::uint64_t>(s.rob(vi)) == brute(v, false));
        assert(rob_linear(v.data(), v.size()) == brute(v, false));
        assert(rob_circular(v.data(), v.size()) == brute(v, true));
    }
    puts("ok");
}
```
