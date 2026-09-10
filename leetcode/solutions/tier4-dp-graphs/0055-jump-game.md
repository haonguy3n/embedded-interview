# 55. Jump Game

**Difficulty:** Medium · **Pattern:** Greedy (running max reach) · **Link:** [LeetCode 55](https://leetcode.com/problems/jump-game/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You stand at index 0 of an array; `nums[i]` is the longest jump you may take from index `i` (any shorter jump is
also allowed). Decide whether the last index is reachable. Example: `[2,3,1,1,4]` -> true, `[3,2,1,0,4]` -> false
(everything funnels into the 0 at index 3).

## Key insight
- Reachable indices always form a **prefix** `[0, reach]`: if you can land on `j`, you can land on every index
  before it (some jump along the way passes over it with a shorter length).
- So scan left to right, keep `reach = max(reach, i + nums[i])` for every `i <= reach`; if `i` ever exceeds
  `reach`, you are stuck. One pass, O(1) state.
- Equivalent backward view: keep the leftmost "good" index that can reach the end; index `i` is good if it can
  jump to the current good index. Answer: is index 0 good?

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <vector>

class Solution {
public:
    bool canJump(std::vector<int>& nums) {
        const int n = static_cast<int>(nums.size());
        int reach = 0;                                   // farthest index reachable so far
        for (int i = 0; i < n && i <= reach; ++i) {
            reach = std::max(reach, i + nums[i]);        // i + nums[i] <= 1e4 + 1e5: no overflow
            if (reach >= n - 1) return true;
        }
        return false;
    }
};
```

## Embedded variant
```cpp
// Raw pointer + length, unsigned byte-sized jump lengths (e.g. a skip table), and
// the backward "last good index" form: walk from the end, keeping the leftmost
// index known to reach the goal. Same O(n), but it needs no max() and no widening
// of i + nums[i] beyond size_t, and returns true for n == 0 by convention.
bool can_reach_end(const uint8_t* jumps, size_t n) {
    if (n == 0) return true;
    size_t good = n - 1;                             // leftmost index that can reach the end
    for (size_t i = n - 1; i-- > 0;)                 // i = n-2 .. 0, safe unsigned countdown
        if (jumps[i] >= good - i) good = i;          // good - i cannot underflow: good > i
    return good == 0;
}
```

## Complexity
O(n) time, O(1) space, single sequential pass - one load and a compare per element; the forward form can exit early.

## Pitfalls
- Continuing the loop past `reach` (treating unreachable indices as launch points) gives false positives.
- Single element -> true (already at the end), even if it is 0.
- `i + nums[i]` can overflow with generic 32-bit inputs; LeetCode bounds make it safe, the backward form avoids it.
- Unsigned countdown loops: `for (size_t i = n - 2; i >= 0; --i)` never terminates (and `n - 2` underflows for
  n = 1). Use `for (size_t i = n - 1; i-- > 0;)`.
- The O(n^2) DP ("can I reach j from any earlier reachable i") is correct but unnecessary; mention it and move on.

## Interview angle (senior)
- **Why greedy is correct:** the reachable set is an interval, so a single number summarizes it - state the
  invariant, it is what interviewers want to hear.
- **Follow-up: minimum number of jumps** -> 45 (Jump Game II): the same scan split into BFS levels.
- **Follow-up: jumps in both directions / to equal values** (Jump Game III/IV): the interval argument breaks; it
  becomes a real BFS on a graph with an explicit visited set.
- **Embedded mapping:** skip lists / index tables in compressed streams ("from this block you can seek up to N
  blocks ahead") - can a decoder reach a keyframe without scanning everything? Same monotone-reach reasoning.
- Branch-light: the forward loop body is `reach = max(reach, i + a[i])`, which compiles to `cmov`/`max` - no
  data-dependent branches except the exit.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<int> a = {2, 3, 1, 1, 4}, b = {3, 2, 1, 0, 4}, c = {0}, d = {0, 1}, e = {1, 0, 1};
    assert(s.canJump(a) && !s.canJump(b) && s.canJump(c) && !s.canJump(d) && !s.canJump(e));
    std::vector<int> f = {2, 0, 0}, g = {100000, 0, 0, 0};
    assert(s.canJump(f) && s.canJump(g));

    const uint8_t z[] = {3, 2, 1, 0, 4};
    assert(!can_reach_end(z, 5) && can_reach_end(z, 0) && can_reach_end(z, 1));

    // Cross-check both forms against brute-force reachability DP.
    std::mt19937 rng(5);
    for (int t = 0; t < 2000; ++t) {
        const size_t n = 1 + rng() % 30;
        std::vector<int> v(n);
        std::vector<uint8_t> u(n);
        for (size_t i = 0; i < n; ++i) u[i] = static_cast<uint8_t>(v[i] = static_cast<int>(rng() % 4));
        std::vector<bool> ok(n, false);
        ok[0] = true;
        for (size_t i = 0; i < n; ++i)
            if (ok[i])
                for (size_t j = i + 1; j <= i + static_cast<size_t>(v[i]) && j < n; ++j) ok[j] = true;
        assert(s.canJump(v) == ok[n - 1] && can_reach_end(u.data(), n) == ok[n - 1]);
    }
    puts("ok");
}
```
