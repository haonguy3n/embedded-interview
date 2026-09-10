# 518. Coin Change II

**Difficulty:** Medium · **Pattern:** Counting DP / unbounded knapsack · **Link:** [LeetCode 518](https://leetcode.com/problems/coin-change-ii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
With unlimited coins of each given denomination, count the distinct **combinations** (multisets, so order
doesn't matter) that sum to `amount`. Example: amount 5 with coins `[1,2,5]` gives 4: `5`, `2+2+1`,
`2+1+1+1`, and `1+1+1+1+1`.

## Key insight
- `dp[a]` = the number of ways to make `a`, with `dp[0] = 1` (the empty selection) and `dp[a] += dp[a - c]`.
- **Loop order decides what you count:**
  - **Coins outer, amount inner**: after processing coin i, `dp` counts multisets that use only the first i
    coin types. Each multiset is built in exactly one canonical order, so this counts **combinations** (518).
  - **Amount outer, coins inner**: for each `a`, any coin can be the last one, so `1+2` and `2+1` are both
    counted. This counts **ordered sequences** (LC 377, which LeetCode calls "Combination Sum IV" even though
    it counts permutations).
- The rolling row is the collapsed 2D table `dp[i][a] = dp[i-1][a] + dp[i][a-c_i]`. An ascending inner
  loop reads the already-updated `dp[i][a-c]`, which is what allows reusing a coin.

## Solution (C++, LeetCode signature)
```cpp
#include <cstdint>
#include <vector>

class Solution {
public:
    int change(int amount, std::vector<int>& coins) {
        // Unsigned cells: intermediate dp[a] for a < amount can exceed 2^31
        // even when the final answer fits (LeetCode has such tests). Unsigned
        // wrap is defined, and the result mod 2^32 equals the true answer
        // because that answer is guaranteed to fit in 32 bits.
        std::vector<std::uint32_t> dp(amount + 1, 0);
        dp[0] = 1;                                   // one way to make 0: take nothing
        for (int c : coins)                          // coins OUTER => combinations
            for (int a = c; a <= amount; ++a)
                dp[a] += dp[a - c];
        return static_cast<int>(dp[amount]);
    }
};
```

## Embedded variant
This shows both counting semantics on the same one-row buffer: no heap, and unsigned arithmetic
throughout.
```cpp
#include <cstddef>
#include <cstdint>

// Both loop orders side by side; same rolling row, caller-provided dp[amount+1].
// Results are mod 2^32 (exact whenever the true count fits in 32 bits).

// Combinations (LC 518): coins outer. Coin types enter in a fixed order, so a
// multiset like {1,2,2} is built exactly one way.
inline std::uint32_t count_combinations(const std::uint32_t* coins, std::size_t nc,
                                        std::size_t amount, std::uint32_t* dp) noexcept {
    dp[0] = 1;
    for (std::size_t a = 1; a <= amount; ++a) dp[a] = 0;
    for (std::size_t i = 0; i < nc; ++i)
        for (std::size_t a = coins[i]; a <= amount; ++a) dp[a] += dp[a - coins[i]];
    return dp[amount];
}

// Ordered sequences (LC 377 "Combination Sum IV"): amount outer. Every coin
// may be the LAST one for every a, so 1+2+2, 2+1+2 and 2+2+1 all count.
inline std::uint32_t count_sequences(const std::uint32_t* coins, std::size_t nc,
                                     std::size_t amount, std::uint32_t* dp) noexcept {
    dp[0] = 1;
    for (std::size_t a = 1; a <= amount; ++a) {
        std::uint32_t sum = 0;                       // accumulate in a register
        for (std::size_t i = 0; i < nc; ++i)
            if (coins[i] <= a) sum += dp[a - coins[i]];
        dp[a] = sum;
    }
    return dp[amount];
}
```

## Complexity
- Time O(n_coins * amount) for both. Space O(amount): one row instead of an `(n+1) x (amount+1)` table.
- Combinations: each coin pass streams the row with two sequential pointers (`a` and `a - c`), which
  vectorizes poorly because of the loop-carried dependency when `c` is small, but it's perfectly
  prefetchable.
- Sequences: the inner loop gathers `dp[a - c_i]` for each coin into a register accumulator, and there's one
  store per `a`.

## Pitfalls
- **Swapping the loops silently changes the answer.** For amount 3 with coins `[1,2]` you get 2 combinations
  but 3 sequences. Say which you're counting before you code.
- `dp[0] = 1`, not 0. Otherwise everything stays 0.
- **Overflow:** intermediate `dp[a]` can exceed `INT_MAX` even though the final answer fits (see the
  even-coins test). With `int` that's signed overflow, which is UB, and UBSan flags it. Unsigned wraps
  modulo 2^32, and the final answer is exact when it fits. If you need the true big counts, use `uint64_t`,
  a modulus (typically 1e9+7), or saturation.
- A descending inner loop counts 0/1 subsets (each coin used at most once), which is a different problem.

## Interview angle (senior)
- **"Explain in one sentence why the orders differ."** Coins-outer fixes the order in which coin types are
  introduced, so each multiset has one canonical build order. Amount-outer lets any coin be the last step
  for every amount, so every ordering counts separately.
- **"Why unsigned rather than long long?"** It keeps the 32-bit datapath (4-byte cells, native adds on
  Cortex-M) and gives defined behavior on wrap. The problem guarantees the final value fits, and modular
  arithmetic is exact for anything that fits. It's the same reasoning as int32 accumulators in int8 GEMM:
  know your bounds, then choose the narrowest safe type.
- **"Counting vs optimizing."** 322 (min) is order-insensitive because `min` doesn't care how many paths
  reach a state. Counting is order-sensitive because every path adds to the total.
- **"The same algebra elsewhere?"** Change (+, x) to (min, +) and you get 322. Change it to (or, and) and you
  get reachability. It's one DP skeleton over different semirings, the same way one tiled loop nest serves
  GEMM, min-plus shortest paths, and boolean matrix products.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <functional>
#include <random>

int main() {
    Solution s;
    std::vector<int> c1{1, 2, 5}, c2{2}, c3{10};
    assert(s.change(5, c1) == 4);           // 5, 2+2+1, 2+1+1+1, 1*5
    assert(s.change(3, c2) == 0);
    assert(s.change(10, c3) == 1);
    assert(s.change(0, c1) == 1);

    // Intermediate overflow: dp[1000] with 50 even coins is astronomically
    // large (signed int would be UB), yet dp[1001] = 1 (999 + 2).
    std::vector<int> even;
    for (int c = 2; c <= 100; c += 2) even.push_back(c);
    even.push_back(999);
    assert(s.change(1001, even) == 1);

    std::uint32_t dp[1002];
    std::uint32_t k[] = {1, 2, 3};
    assert(count_combinations(k, 3, 4, dp) == 4);   // 1111 112 22 13
    assert(count_sequences(k, 3, 4, dp) == 7);      // LC 377 example

    // Brute-force cross-check on small inputs.
    std::mt19937 rng(21);
    for (int iter = 0; iter < 300; ++iter) {
        std::vector<std::uint32_t> coins;
        for (std::uint32_t c = 1; c <= 6; ++c)
            if (rng() % 2) coins.push_back(c);
        if (coins.empty()) coins.push_back(1);
        std::size_t amount = rng() % 15;
        // combinations: choose a count for each coin type in turn
        std::function<std::uint32_t(std::size_t, std::size_t)> comb = [&](std::size_t i, std::size_t rem) -> std::uint32_t {
            if (i == coins.size()) return rem == 0;
            std::uint32_t total = 0;
            for (std::size_t used = 0; used <= rem; used += coins[i]) total += comb(i + 1, rem - used);
            return total;
        };
        // sequences: choose the next coin
        std::function<std::uint32_t(std::size_t)> seq = [&](std::size_t rem) -> std::uint32_t {
            if (rem == 0) return 1;
            std::uint32_t total = 0;
            for (std::uint32_t c : coins)
                if (c <= rem) total += seq(rem - c);
            return total;
        };
        std::vector<int> ci(coins.begin(), coins.end());
        assert(count_combinations(coins.data(), coins.size(), amount, dp) == comb(0, amount));
        assert(count_sequences(coins.data(), coins.size(), amount, dp) == seq(amount));
        assert(static_cast<std::uint32_t>(s.change(static_cast<int>(amount), ci)) == comb(0, amount));
    }
    puts("ok");
}
```
