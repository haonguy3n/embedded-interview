# 322. Coin Change

**Difficulty:** Medium · **Pattern:** 1D DP / unbounded knapsack · **Link:** [LeetCode 322](https://leetcode.com/problems/coin-change/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You have unlimited coins of each given denomination. Return the smallest number of coins that add up exactly
to `amount`, or -1 if no combination works. Example: coins `[1,2,5]` and amount 11 give 3 (5+5+1). Coins `[2]`
and amount 3 give -1.

## Key insight
- `dp[a]` = the fewest coins that make `a`, with `dp[0] = 0` and `dp[a] = min over c of dp[a-c] + 1`.
- Greedy (always take the largest coin) is wrong for arbitrary denominations: `[1,3,4]` with amount 6 gives
  greedy 4+1+1 = 3 coins, but the optimum is 3+3 = 2.
- The 2D table `dp[i][a]` (using the first i coin types) only reads row i-1 at `a` and row i at `a - c`. The
  second read is in the same row, so the table collapses to **one row updated with a ascending**, and
  ascending order is exactly what allows reusing a coin.
- For a minimum, the loop order (coins outer vs amount outer) doesn't matter. It does matter for counting
  (see [518](0518-coin-change-ii.md)).

## Solution (C++, LeetCode signature)
```cpp
#include <vector>

class Solution {
public:
    int coinChange(std::vector<int>& coins, int amount) {
        // dp[a] = fewest coins summing to a. amount+1 acts as infinity: no
        // answer can exceed `amount` coins (all 1s), and +1 cannot overflow.
        const int kInf = amount + 1;
        std::vector<int> dp(amount + 1, kInf);
        dp[0] = 0;
        for (int c : coins)                       // unbounded knapsack: ascending a
            for (int a = c; a <= amount; ++a)     // lets coin c be reused
                if (dp[a - c] + 1 < dp[a]) dp[a] = dp[a - c] + 1;
        return dp[amount] == kInf ? -1 : dp[amount];
    }
};
```

## Embedded variant
This is the rolling-row form with no heap and narrower cells, and it validates coin values.
```cpp
#include <cstddef>
#include <cstdint>

// Heap-free: caller provides dp[amount + 1]. uint16_t cells halve the table
// (amount = 10^4 -> 20 KB instead of 40 KB). The answer is at most `amount`,
// so 0xFFFF is a safe "unreachable" sentinel as long as amount < 0xFFFF.
inline int coin_change(const std::int32_t* coins, std::size_t nc, std::size_t amount,
                       std::uint16_t* dp) noexcept {
    constexpr std::uint16_t kInf = 0xFFFF;
    if (amount >= kInf) return -1;                // outside the supported range
    dp[0] = 0;
    for (std::size_t a = 1; a <= amount; ++a) dp[a] = kInf;
    for (std::size_t i = 0; i < nc; ++i) {
        if (coins[i] <= 0 || static_cast<std::size_t>(coins[i]) > amount) continue;
        const auto c = static_cast<std::size_t>(coins[i]);
        for (std::size_t a = c; a <= amount; ++a) {
            const std::uint16_t prev = dp[a - c];
            if (prev != kInf && prev + 1 < dp[a]) dp[a] = static_cast<std::uint16_t>(prev + 1);
        }
    }
    return dp[amount] == kInf ? -1 : dp[amount];
}
```

## Complexity
- Time O(n_coins * amount). Space O(amount): one row. The 2D table would be O(n_coins * amount).
- Memory traffic: each coin pass streams the row once, reading `dp[a-c]` and read-modify-writing `dp[a]`, both
  sequential with a fixed distance `c`. That's prefetch-friendly. uint16_t halves the bytes moved.
- Coins-outer order keeps the inner loop a pure stream. Amount-outer order jumps around `dp` for each coin.

## Pitfalls
- Using `INT_MAX` as infinity makes `dp[a-c] + 1` overflow (UB). Use `amount + 1`, or check the sentinel
  before adding, as the variant does.
- Initializing `dp` to 0 instead of infinity makes every amount look reachable with 0 coins.
- Coins larger than `amount` (up to 2^31-1 in LeetCode): `a = c` then starts past the end, so the loop
  simply doesn't run. Don't compute `amount - c` into an unsigned without a guard.
- `amount == 0` means 0 coins, not -1.
- A descending inner loop turns this into 0/1 knapsack (each coin used at most once), which is a different
  problem.

## Interview angle (senior)
- **"Why not greedy?"** It's only optimal for "canonical" coin systems (like 1,2,5,10...). Give the [1,3,4]
  counterexample.
- **"BFS alternative?"** Treat amounts as nodes and coins as edges. BFS from 0 finds the fewest coins and can
  stop early, but it needs a visited bitset plus a queue, and its memory is worse on average than the DP row.
- **"The same shape in ML systems?"** Unbounded knapsack is how you pick tile sizes or kernel variants to
  cover a dimension at minimum cost, or pack layers into SRAM banks. Look for these DP tables inside
  operator schedulers and memory planners.
- **"Fit it in 4 KB of RAM with amount = 10^4?"** A uint16 row is 20 KB, so it doesn't fit. You'd need
  uint8 cells (only works if the answer is at most 254), or a ring of `max(coin) + 1` cells with the
  amount-outer loop, since `dp[a]` only depends on the last `max(c)` entries. The ring gives O(max coin)
  space, which is the rolling-window idea taken one step further.
- **"Reconstruct the coins."** Store `last_coin[a]` whenever `dp[a]` improves, then walk back from `amount`.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
#include <cstdio>
#include <random>

static int brute(const std::vector<int>& coins, int amount) {   // exhaustive, tiny inputs
    if (amount == 0) return 0;
    int best = INT_MAX;
    for (int c : coins)
        if (c <= amount) {
            int r = brute(coins, amount - c);
            if (r != INT_MAX) best = std::min(best, r + 1);
        }
    return best;
}

int main() {
    Solution s;
    std::vector<int> c1{1, 2, 5}, c2{2}, c3{1};
    assert(s.coinChange(c1, 11) == 3);            // 5 + 5 + 1
    assert(s.coinChange(c2, 3) == -1);
    assert(s.coinChange(c3, 0) == 0);
    std::vector<int> big{2147483647};             // coin larger than amount: loop never runs
    assert(s.coinChange(big, 2) == -1);

    std::uint16_t dp[10001];
    std::int32_t k1[] = {1, 2, 5}, k2[] = {186, 419, 83, 408};
    assert(coin_change(k1, 3, 11, dp) == 3);
    assert(coin_change(k2, 4, 6249, dp) == 20);   // classic LeetCode case; greedy fails here
    assert(coin_change(k1, 3, 10000, dp) == 2000);
    assert(coin_change(k1, 0, 0, dp) == 0 && coin_change(k1, 0, 7, dp) == -1);

    std::mt19937 rng(9);
    for (int iter = 0; iter < 300; ++iter) {
        std::vector<int> coins(1 + rng() % 3);
        for (int& c : coins) c = 3 + static_cast<int>(rng() % 8);
        int amount = static_cast<int>(rng() % 30);
        std::vector<std::int32_t> k(coins.begin(), coins.end());
        int want = brute(coins, amount);
        want = want == INT_MAX ? -1 : want;
        assert(s.coinChange(coins, amount) == want);
        assert(coin_change(k.data(), k.size(), static_cast<std::size_t>(amount), dp) == want);
    }
    puts("ok");
}
```
