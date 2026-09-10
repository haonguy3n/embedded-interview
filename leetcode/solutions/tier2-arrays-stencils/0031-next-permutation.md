# 31. Next Permutation

**Difficulty:** Medium · **Pattern:** In-place array manipulation (pivot + swap + reverse) · **Link:** [LeetCode 31](https://leetcode.com/problems/next-permutation/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Rearrange an integer array into the lexicographically next larger ordering of its elements, in place with constant
extra memory; if it is already the largest ordering, wrap around to the smallest (sorted ascending).
Example: `[1,2,3] -> [1,3,2]`, `[3,2,1] -> [1,2,3]`, `[1,1,5] -> [1,5,1]`.

## Key insight
- Scan from the right for the longest **non-increasing suffix**. It is already the largest arrangement of its
  elements, so the change must happen just before it, at the **pivot** `i` where `a[i] < a[i+1]`.
- Swap the pivot with the **rightmost element greater than it** in the suffix (smallest increase possible). The
  suffix stays non-increasing after the swap.
- **Reverse** the suffix to make it ascending - the smallest arrangement of those elements.
- No pivot (whole array non-increasing) -> just reverse everything (wrap-around). This is exactly `std::next_permutation`.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <utility>
#include <vector>
using namespace std;

class Solution {
public:
    void nextPermutation(vector<int>& a) {
        const int n = static_cast<int>(a.size());
        if (n < 2) return;                                // also avoids begin() + (-1) below
        int i = n - 2;
        while (i >= 0 && a[i] >= a[i + 1]) --i;           // pivot: first a[i] < a[i+1] from the right
        if (i >= 0) {
            int j = n - 1;
            while (a[j] <= a[i]) --j;                     // rightmost element > pivot (exists)
            swap(a[i], a[j]);
        }
        reverse(a.begin() + (i + 1), a.end());            // suffix -> ascending
    }
};
```

## Embedded variant
Raw pointer + length, no allocation, returns whether we wrapped (handy for exhaustive-search loops such as trying
every operator ordering / channel permutation, where you need to know when you've seen them all).

```cpp
// Returns false if the input was the last permutation (array is then reset to ascending).
template <typename T>
bool next_perm(T* a, std::size_t n) {
    if (n < 2) return false;
    std::size_t i = n - 1;
    while (i > 0 && !(a[i - 1] < a[i])) --i;             // i = start of non-increasing suffix
    if (i == 0) { std::reverse(a, a + n); return false; }
    std::size_t j = n - 1;
    while (!(a[i - 1] < a[j])) --j;                        // pivot is a[i-1]
    std::swap(a[i - 1], a[j]);
    std::reverse(a + i, a + n);
    return true;
}
```

## Complexity
- Time O(n) worst case, **amortized O(1)** per call when iterating all permutations (the suffix is usually short).
- Space O(1). Memory access is a backwards scan of the tail plus an in-place reverse - purely local.

## Pitfalls
- Using `>` instead of `>=` in the pivot scan (and `<` instead of `<=` in the successor scan) breaks on duplicates:
  `[1,5,1]` must go to `[5,1,1]`, not loop or produce a smaller arrangement.
- Empty input: `size_t i = n - 2` underflows, and with `int i = -2` the final `begin() + (i + 1)` is UB (UBSan
  catches it). Guard `n < 2`, or use the `i = n-1, compare a[i-1]` form above.
- Sorting the suffix instead of reversing it: correct but O(n log n) and misses why the suffix is already ordered.
- Only `operator<` is needed; the embedded version is written that way so it works for any strict-weak-ordered type.

## Interview angle (senior)
- Tests whether you can **reason about invariants** rather than generate-and-sort: "the suffix is non-increasing,
  so reverse == sort". Crisp explanation beats code.
- Constant-memory enumeration matters when you can't store all n! candidates: auto-tuners that try tile orders /
  loop orders, brute-force operator scheduling for tiny graphs to minimise peak activation memory, testing all
  channel permutations for a pruning pattern. Each step is O(1) amortized and needs zero heap.
- *"Previous permutation?"* Mirror every comparison.
- *"k-th permutation directly?"* Factorial number system (LC 60) - O(n^2) or O(n log n) with a Fenwick tree.
- *"Is it restartable / reentrant?"* Yes - the state is the array itself; no hidden iterator state.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
int main() {
    Solution s;
    vector<int> a{1, 2, 3};
    s.nextPermutation(a); assert((a == vector<int>{1, 3, 2}));
    vector<int> b{3, 2, 1};
    s.nextPermutation(b); assert((b == vector<int>{1, 2, 3}));
    vector<int> c{1, 1, 5};
    s.nextPermutation(c); assert((c == vector<int>{1, 5, 1}));
    s.nextPermutation(c); assert((c == vector<int>{5, 1, 1}));
    s.nextPermutation(c); assert((c == vector<int>{1, 1, 5}));
    vector<int> one{7}, empty;
    s.nextPermutation(one); assert(one[0] == 7);
    s.nextPermutation(empty); assert(empty.empty());

    // agree with std::next_permutation over the full cycle, with duplicates
    vector<int> x{1, 2, 2, 3, 3}, y = x;
    int8_t z[5] = {1, 2, 2, 3, 3};
    int count = 0;
    do {
        bool more = std::next_permutation(y.begin(), y.end());
        s.nextPermutation(x);
        bool more2 = next_perm(z, 5);
        assert(x == y && more == more2);
        for (int k = 0; k < 5; ++k) assert(z[k] == y[k]);
        ++count;
        if (!more) break;
    } while (true);
    assert(count == 30);                                   // 5! / (2! * 2!)
    puts("ok");
}
```
