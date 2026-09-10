# 45. Jump Game II

**Difficulty:** Medium · **Pattern:** Greedy = implicit BFS by levels · **Link:** [LeetCode 45](https://leetcode.com/problems/jump-game-ii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Same setup as Jump Game (`nums[i]` = maximum jump length from `i`), but the last index is guaranteed reachable;
return the fewest jumps needed to get there from index 0. Example: `[2,3,1,1,4]` -> 2 (0 -> 1 -> 4).

## Key insight
- Think BFS on the implicit graph `i -> i+1 .. i+nums[i]`. Because reachable sets are intervals (see 55), each BFS
  level is a **contiguous window** `[levelStart, levelEnd]` - no queue needed.
- Scan the current window while tracking `farthest = max(i + nums[i])`; when `i` hits `levelEnd`, the next level
  is `(levelEnd, farthest]`, and the jump count goes up by one.
- Stop the scan at `n - 2`: jumping *from* the last index would add a spurious jump.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <vector>

class Solution {
public:
    int jump(std::vector<int>& nums) {
        const int n = static_cast<int>(nums.size());
        int jumps = 0;
        int levelEnd = 0;      // last index reachable with `jumps` jumps (current BFS level)
        int farthest = 0;      // farthest index reachable with `jumps + 1` jumps (next level)
        for (int i = 0; i < n - 1; ++i) {        // never "jump from" the last index
            farthest = std::max(farthest, i + nums[i]);
            if (i == levelEnd) {                 // finished scanning this level
                ++jumps;
                levelEnd = farthest;
                if (levelEnd >= n - 1) break;
            }
        }
        return jumps;
    }
};
```

## Embedded variant
Handles unreachable input (no guarantee in real data) and reconstructs a witness path with no extra memory beyond
the output.
```cpp
// No reachability guarantee (real data): returns -1 if the end is unreachable.
// Optionally records the chosen launch indices (one per jump) into `path`
// (capacity >= n-1): the index in each level that produced the next frontier.
int min_jumps(const uint8_t* jumps, int n, int* path) {
    if (n <= 1) return 0;
    int count = 0, levelEnd = 0, farthest = 0, best = 0;
    for (int i = 0; i < n - 1; ++i) {
        if (i + jumps[i] > farthest) { farthest = i + jumps[i]; best = i; }
        if (i == levelEnd) {
            if (farthest == levelEnd) return -1; // next level empty: stuck (so i never passes levelEnd)
            if (path) path[count] = best;
            ++count;
            levelEnd = farthest;
            if (levelEnd >= n - 1) break;
        }
    }
    return count;
}
```

## Complexity
O(n) time, O(1) space, one sequential pass. Contrast: explicit BFS is O(n + edges) = O(n * maxJump) with an O(n)
queue; the O(n^2) DP is the naive baseline.

## Pitfalls
- Looping to `i < n` (instead of `n - 1`): when `levelEnd == n - 1` exactly, you count one jump too many.
- `n == 1` -> 0 jumps.
- Without the reachability guarantee, a zero-width next level (`farthest == levelEnd`) must return -1, otherwise the
  loop keeps counting jumps that go nowhere.
- Updating `levelEnd` before folding in `nums[i]` for the boundary index itself - fold first, then close the level.
- Greedy "always take the longest jump" is wrong (`[2,3,1,1,4]`: 0->2 lands on a 1). The right greedy picks the
  launch point in the window that reaches farthest, which is what the level scan does.

## Interview angle (senior)
- **Name the pattern:** "BFS where the frontier is an interval, so I represent it with two integers." That
  generalizes: whenever BFS levels are contiguous ranges (monotone reach), drop the queue - O(1) memory.
- **Proof sketch:** after `j` jumps the reachable set is exactly `[0, levelEnd_j]`; the window scan computes
  `levelEnd_{j+1}` as the max reach over that set. Minimality follows from BFS level order.
- **Follow-up: weighted jumps / cost per jump** -> DP or Dijkstra; the interval trick no longer applies.
- **Follow-up: return the path** -> the variant: record the arg-max launch index per level; each is reachable from
  the previous one because it lies within the previous launch point's reach.
- **Embedded mapping:** minimum number of seeks/hops through a skip index, minimum re-tiling steps when each tile
  config covers a variable span - interval coverage greedy (also see "minimum taps to water a garden",
  "video stitching": the same algorithm on intervals).

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<int> a = {2, 3, 1, 1, 4}, b = {2, 3, 0, 1, 4}, c = {0}, d = {1, 2}, e = {1, 1, 1, 1};
    assert(s.jump(a) == 2 && s.jump(b) == 2 && s.jump(c) == 0 && s.jump(d) == 1 && s.jump(e) == 3);
    std::vector<int> f = {10, 0, 0, 0};
    assert(s.jump(f) == 1);

    const uint8_t g[] = {3, 2, 1, 0, 4};
    assert(min_jumps(g, 5, nullptr) == -1);
    int path[8];
    const uint8_t h[] = {2, 3, 1, 1, 4};
    assert(min_jumps(h, 5, path) == 2 && path[0] == 0 && path[1] == 1);

    // Cross-check against O(n^2) BFS/DP (INT_MAX = unreachable).
    std::mt19937 rng(9);
    for (int t = 0; t < 2000; ++t) {
        const int n = 1 + static_cast<int>(rng() % 30);
        std::vector<int> v(n);
        std::vector<uint8_t> u(n);
        for (int i = 0; i < n; ++i) u[i] = static_cast<uint8_t>(v[i] = static_cast<int>(rng() % 4));
        std::vector<int> dp(n, INT_MAX);
        dp[0] = 0;
        for (int i = 0; i < n; ++i)
            if (dp[i] != INT_MAX)
                for (int j = i + 1; j <= i + v[i] && j < n; ++j) dp[j] = std::min(dp[j], dp[i] + 1);
        std::vector<int> p(n);
        const int got = min_jumps(u.data(), n, p.data());
        assert(got == (dp[n - 1] == INT_MAX ? -1 : dp[n - 1]));
        if (got >= 0) {
            assert(s.jump(v) == got);            // LeetCode version only valid when reachable
            if (got > 0) assert(p[0] == 0);      // replay: each launch reachable from the previous
            for (int j = 1; j < got; ++j) assert(p[j] > p[j - 1] && p[j] <= p[j - 1] + v[p[j - 1]]);
            if (got > 0) assert(p[got - 1] + v[p[got - 1]] >= n - 1);
        }
    }
    puts("ok");
}
```
