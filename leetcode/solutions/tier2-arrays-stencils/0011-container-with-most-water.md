# 11. Container With Most Water

**Difficulty:** Medium · **Pattern:** Two pointers (converging) · **Link:** [LeetCode 11](https://leetcode.com/problems/container-with-most-water/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Vertical walls of given heights stand at unit spacing. Pick two walls so that the rectangle between them, as tall
as the shorter wall and as wide as their distance, has maximum area; return that area.
Example: `[1, 8, 6, 2, 5, 4, 8, 3, 7]` -> `49` (walls of height 8 and 7, distance 7).

## Key insight
- Start with the widest pair (both ends). Area is limited by the **shorter** wall.
- Every other pair that keeps the shorter wall is narrower and cannot be taller than it, so none can win:
  discard the shorter wall and move that pointer inward. Each step eliminates one wall -> O(n).
- Proof sketch: the move never skips the optimal pair, because any pair containing the discarded wall is bounded by
  the area already measured.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <vector>

class Solution {
public:
    int maxArea(std::vector<int>& height) {  // size >= 2
        size_t i = 0, j = height.size() - 1;
        int best = 0;
        while (i < j) {
            const int h = std::min(height[i], height[j]);
            best = std::max(best, h * static_cast<int>(j - i));  // <= 10^4 * 10^5: fits int
            // The shorter wall limits every container that keeps it and is narrower, so discard it.
            if (height[i] < height[j]) ++i;
            else --j;
        }
        return best;
    }
};
```

## Embedded variant
```cpp
// Raw pointer + length, uint16 heights, 64-bit area (uint16 * width overflows uint32 beyond 65537
// columns). After evaluating a pair, skip every wall not taller than the current limiting height:
// such a wall with a narrower width can never beat the area just computed.
uint64_t max_area(const uint16_t* h, size_t n) {
    if (n < 2) return 0;
    size_t i = 0, j = n - 1;
    uint64_t best = 0;
    while (i < j) {
        const uint16_t m = std::min(h[i], h[j]);
        best = std::max<uint64_t>(best, uint64_t{m} * (j - i));
        while (i < j && h[i] <= m) ++i;
        while (i < j && h[j] <= m) --j;
    }
    return best;
}
```

## Complexity
- O(n) time, O(1) space. Two converging sequential streams - both are prefetcher-friendly (one ascending, one
  descending), each element read once.
- The skip loops in the variant reduce the number of multiplies/compares when many walls are short, but the
  worst case is unchanged.

## Pitfalls
- `height.size() - 1` on an empty vector wraps to SIZE_MAX - guard `n < 2` in any non-LeetCode setting.
- `h * width` with 16-bit heights overflows 32 bits once width exceeds 65537; choose the accumulator from bounds.
- Moving the taller wall instead of the shorter one breaks correctness (it can skip the optimum).
- Ties: moving either pointer is fine (the skip version moves both).

## Interview angle (senior)
- **Why it matters:** converging two-pointer scans are how you process data from both ends with O(1) memory
  (in-place partitioning, symmetric filters, palindromic checks on buffers) - no auxiliary arrays on a 64 KiB MCU.
- **"Prove it."** Interviewers at senior level expect the elimination argument, not just the code: for the current
  pair (i, j) with `h[i] < h[j]`, every pair (i, k) with `k < j` has area `<= h[i] * (k - i) < h[i] * (j - i)`.
- **"Branchless?"** The pointer move is a data-dependent branch; mispredictions on random data cost more than the
  arithmetic. Compute `step = h[i] < h[j]`, then `i += step; j -= !step` - compilers emit conditional moves.
- **"Contrast with trapping rain water (42)"** - same pointer motion, different accumulation (sum over all columns
  vs max over pairs).

## Quick test
```cpp
int main() {
    Solution s;
    std::vector<int> a{1, 8, 6, 2, 5, 4, 8, 3, 7};
    assert(s.maxArea(a) == 49);
    std::vector<int> b{1, 1};
    assert(s.maxArea(b) == 1);
    std::vector<int> z{0, 0, 0};
    assert(s.maxArea(z) == 0);
    assert(max_area(nullptr, 0) == 0);

    std::mt19937 rng(2);
    for (int t = 0; t < 2000; ++t) {
        const size_t n = 2 + rng() % 50;
        std::vector<int> v(n);
        std::vector<uint16_t> v16(n);
        for (size_t i = 0; i < n; ++i) v16[i] = static_cast<uint16_t>(v[i] = static_cast<int>(rng() % (t % 2 ? 10 : 10000)));
        long long ref = 0;
        for (size_t i = 0; i < n; ++i)
            for (size_t j = i + 1; j < n; ++j) ref = std::max<long long>(ref, 1LL * std::min(v[i], v[j]) * (long long)(j - i));
        assert(s.maxArea(v) == ref);
        assert(max_area(v16.data(), n) == static_cast<uint64_t>(ref));
    }
    std::vector<uint16_t> big(100000, 65535);  // area 65535 * 99999 needs more than 32 bits
    assert(max_area(big.data(), big.size()) == 65535ull * 99999ull);
    puts("ok");
}
```
