# 4. Median of Two Sorted Arrays

**Difficulty:** Hard · **Pattern:** Binary search on a partition (not on values) · **Link:** [LeetCode 4](https://leetcode.com/problems/median-of-two-sorted-arrays/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

> Listed under "skip" in the 48-hour sprint - included for completeness.

## Problem
Two arrays are each sorted ascending (either may be empty, not both). Return the median of all their elements
combined, in O(log(m + n)) time - merging is too slow. Example: `[1,3]` and `[2]` -> 2.0; `[1,2]` and `[3,4]` -> 2.5.

## Key insight
- The median splits the combined data into a left half and a right half with `max(left) <= min(right)`.
- Choose `i` elements from A for the left half; then `j = half - i` must come from B. The split is valid iff
  `A[i-1] <= B[j]` and `B[j-1] <= A[i]`.
- If `A[i-1] > B[j]`, `i` is too large; if `B[j-1] > A[i]`, `i` is too small - so binary search on `i`.
- Search over the **smaller** array: `i` ranges over `0..m` and `j` stays within `0..n` automatically, giving
  O(log min(m, n)).
- Median = `max(left)` for odd totals, else `(max(left) + min(right)) / 2`. Missing neighbours act as -inf/+inf.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <climits>
#include <cstddef>
#include <cstdint>
#include <vector>

class Solution {
public:
    double findMedianSortedArrays(std::vector<int>& nums1, std::vector<int>& nums2) {
        if (nums1.size() > nums2.size()) return findMedianSortedArrays(nums2, nums1);
        const std::vector<int>& A = nums1;     // the smaller array: binary search over it
        const std::vector<int>& B = nums2;
        const int m = static_cast<int>(A.size()), n = static_cast<int>(B.size());
        const int half = (m + n + 1) / 2;      // size of the left part (gets the extra one if odd)
        int lo = 0, hi = m;                    // i = how many elements of A go left
        while (lo <= hi) {
            const int i = lo + (hi - lo) / 2;
            const int j = half - i;            // 0 <= j <= n because m <= n
            // Sentinels make empty sides compare correctly. Use 64-bit so the
            // sentinels can never collide with real INT_MIN/INT_MAX values.
            const long long aL = i > 0 ? A[i - 1] : LLONG_MIN, aR = i < m ? A[i] : LLONG_MAX;
            const long long bL = j > 0 ? B[j - 1] : LLONG_MIN, bR = j < n ? B[j] : LLONG_MAX;
            if (aL > bR)      hi = i - 1;      // took too many from A
            else if (bL > aR) lo = i + 1;      // took too few from A
            else {                             // valid partition: max(left) <= min(right)
                const long long leftMax = std::max(aL, bL);
                if ((m + n) % 2) return static_cast<double>(leftMax);
                return (static_cast<double>(leftMax) + static_cast<double>(std::min(aR, bR))) / 2.0;
            }
        }
        return 0.0;                            // unreachable for sorted input with m + n >= 1
    }
};
```

## Embedded variant
```cpp
// Generalization: k-th smallest (0-based) of two sorted int32 arrays in
// O(log min(m, n)), raw pointers, no allocation. Use-case: exact quantiles
// (median, p99 latency, calibration percentiles) across two sorted shards
// without merging them. Requires k < m + n.
int32_t kth_of_two(const int32_t* a, size_t m, const int32_t* b, size_t n, size_t k) {
    if (m > n) return kth_of_two(b, n, a, m, k);
    const size_t take = k + 1;                       // size of the left part
    size_t lo = take > n ? take - n : 0;             // i must leave j = take - i <= n
    size_t hi = std::min(m, take);
    while (lo < hi) {                                // find smallest i with a[i] >= b[j-1]
        const size_t i = lo + (hi - lo) / 2;
        const size_t j = take - i;
        if (a[i] < b[j - 1]) lo = i + 1;             // i < m, j >= 1 hold inside the loop
        else hi = i;
    }
    const size_t i = lo, j = take - lo;
    if (i == 0) return b[j - 1];
    if (j == 0) return a[i - 1];
    return std::max(a[i - 1], b[j - 1]);             // the largest element of the left part
}
```

## Complexity
O(log min(m, n)) time, O(1) space. Each of the ~log2(min(m, n)) iterations does 4 scattered reads (cache misses
or flash wait states) - about 17 iterations for 10^5 elements, versus touching all m + n in a merge.

## Pitfalls
- Searching over the larger array lets `j` go negative or past `n` - swap so `m <= n` first.
- Sentinels: using `INT_MIN`/`INT_MAX` as -inf/+inf in `int` is wrong when the data contains those values (the
  test has `{INT_MAX, INT_MAX}` + `{INT_MIN}`); widen to 64-bit or branch on the boundary indices.
- `(a + b) / 2` in `int` overflows for large values and truncates; average in `double` (or `a/2 + b/2` with care).
- `half = (m + n + 1) / 2` puts the extra element on the left for odd totals so the answer is `max(left)`;
  mixing this with a `(m + n) / 2` convention is the classic off-by-one.
- Merge-based O(m + n) "median" is an acceptable first answer only if you immediately say why it misses the bound.

## Interview angle (senior)
- **The transferable idea:** binary search on the *structure of the answer* (a partition index) rather than on
  a value. Same trick: k-th smallest in two sorted arrays (variant), split points in parallel merge (merge-path),
  and splitting work evenly across cores when each holds a sorted shard.
- **Where it shows up in embedded AI:** calibration for int8 quantization often needs percentile clipping ranges
  (e.g. 99.99th percentile of activations). With per-core sorted histograms/shards, `kth_of_two` (or its
  k-way generalization) finds exact quantiles without merging megabytes of data.
- **Follow-up: k sorted arrays?** Binary search on the value range and count `<= v` in each array with
  `upper_bound` - O(k log n log V); or a heap-based k-way merge up to rank k - O(k log k).
- **Follow-up: streaming median?** Different problem: two heaps (max-heap left, min-heap right), O(log n) insert
  (LeetCode 295); on an MCU with bounded values use a histogram and walk it.
- **Floating point:** returning `double` is fine here; for integer-only targets return the two middle values
  (or the sum as int64) and let the caller decide rounding.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<int> a = {1, 3}, b = {2}, c = {1, 2}, d = {3, 4}, e, f = {1};
    assert(s.findMedianSortedArrays(a, b) == 2.0 && s.findMedianSortedArrays(c, d) == 2.5);
    assert(s.findMedianSortedArrays(e, f) == 1.0 && s.findMedianSortedArrays(f, e) == 1.0);
    std::vector<int> big = {INT_MAX, INT_MAX}, small = {INT_MIN};
    assert(s.findMedianSortedArrays(big, small) == static_cast<double>(INT_MAX));  // real value == old sentinel
    std::vector<int> x = {INT_MIN}, y = {INT_MAX};
    assert(s.findMedianSortedArrays(x, y) == -0.5);                // no int overflow in the average

    std::mt19937 rng(8);
    for (int t = 0; t < 3000; ++t) {
        const size_t m = rng() % 12, n = rng() % 12;
        if (m + n == 0) continue;
        std::vector<int> p(m), q(n);
        for (auto& v : p) v = static_cast<int>(rng() % 21) - 10;   // many duplicates
        for (auto& v : q) v = static_cast<int>(rng() % 21) - 10;
        std::sort(p.begin(), p.end());
        std::sort(q.begin(), q.end());
        std::vector<int> all(p);
        all.insert(all.end(), q.begin(), q.end());
        std::sort(all.begin(), all.end());
        const size_t N = all.size();
        const double want = N % 2 ? all[N / 2] : (all[N / 2 - 1] + all[N / 2]) / 2.0;
        assert(s.findMedianSortedArrays(p, q) == want);
        for (size_t k = 0; k < N; ++k)
            assert(kth_of_two(p.data(), m, q.data(), n, k) == all[k]);
    }
    puts("ok");
}
```
