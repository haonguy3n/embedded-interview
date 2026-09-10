# 215. Kth Largest Element in an Array

**Difficulty:** Medium · **Pattern:** Selection (quickselect / heap / counting) · **Link:** [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Return the value that would sit at position `k` if the array were sorted in descending order (duplicates count
separately, so this is not "k-th distinct"). Ideally do better than a full sort.
Example: `[3,2,3,1,2,4,5,5,6]`, k = 4 -> 4.

## Key insight
- **Quickselect:** partition around a pivot like quicksort, then recurse only into the side containing index
  `n - k`. Average O(n) because each step discards a constant fraction.
- **Pivot choice:** a fixed pivot (first/last) is O(n^2) on sorted input; random pivot (or median-of-3 of random
  samples) makes that astronomically unlikely. **3-way partition** is the other half of robustness: without it,
  an all-equal array is quadratic regardless of pivot choice.
- **`std::nth_element`** is the production answer: introselect (quickselect that falls back to a guaranteed
  O(n log n)/O(n) strategy when recursion gets too deep).
- **Min-heap of size k** when you cannot modify the input or the data streams: O(n log k), O(k) memory.
- **Histogram** when the domain is tiny (int8 logits): O(n + 256), no swaps at all.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <functional>
#include <random>
#include <utility>
#include <vector>

class Solution {
    std::minstd_rand rng_{std::random_device{}()};   // random pivots defeat crafted inputs
public:
    int findKthLargest(std::vector<int>& nums, int k) {
        const int target = static_cast<int>(nums.size()) - k;   // k-th largest = index n-k ascending
        int lo = 0, hi = static_cast<int>(nums.size()) - 1;
        while (true) {
            const int pivot = nums[lo + static_cast<int>(rng_() % static_cast<unsigned>(hi - lo + 1))];
            // 3-way (Dutch flag) partition: [lo,lt) < p, [lt,gt] == p, (gt,hi] > p.
            // Equal keys collapse in one pass, so all-duplicates input is O(n), not O(n^2).
            int lt = lo, i = lo, gt = hi;
            while (i <= gt) {
                if (nums[i] < pivot)      std::swap(nums[lt++], nums[i++]);
                else if (nums[i] > pivot) std::swap(nums[i], nums[gt--]);
                else                      ++i;
            }
            if (target < lt)      hi = lt - 1;
            else if (target > gt) lo = gt + 1;
            else                  return pivot;
        }
    }
    // Production one-liner: introselect (quickselect + worst-case fallback), O(n) average.
    int viaNthElement(std::vector<int>& nums, int k) {
        std::nth_element(nums.begin(), nums.begin() + (k - 1), nums.end(), std::greater<int>());
        return nums[k - 1];
    }
};
```

## Embedded variant
Top-k over logits, the way a decoder's top-k sampling step needs it: values **and** indices, input untouched.
```cpp
// (A) Streaming top-k over logits: fixed caller buffer of k slots used as a MIN-heap
// (root = smallest of the current top-k). Input is never modified, one pass,
// O(n log k), no allocation. Output sorted largest-first. Returns min(n, k).
template <typename T>
struct Cand { T val; uint32_t idx; };

template <typename T>
size_t topk(const T* x, size_t n, size_t k, Cand<T>* heap) {
    auto cmp = [](const Cand<T>& a, const Cand<T>& b) { return a.val > b.val; };  // min-heap
    size_t sz = 0;
    for (size_t i = 0; i < n; ++i) {
        if (sz < k) {
            heap[sz++] = {x[i], static_cast<uint32_t>(i)};
            std::push_heap(heap, heap + sz, cmp);
        } else if (k && x[i] > heap[0].val) {        // beats the weakest survivor
            std::pop_heap(heap, heap + sz, cmp);
            heap[sz - 1] = {x[i], static_cast<uint32_t>(i)};
            std::push_heap(heap, heap + sz, cmp);
        }
    }
    std::sort_heap(heap, heap + sz, cmp);            // "ascending by cmp" = descending by val
    return sz;
}

// (B) int8 logits: k-th largest by histogram. O(n + 256), 1 KB of counters, no
// partitioning, no data-dependent swaps. Requires 1 <= k <= n.
int8_t kth_largest_int8(const int8_t* x, size_t n, size_t k) {
    uint32_t hist[256] = {};
    for (size_t i = 0; i < n; ++i) ++hist[x[i] + 128];
    size_t seen = 0;
    for (int b = 255; b >= 0; --b)
        if ((seen += hist[b]) >= k) return static_cast<int8_t>(b - 128);
    return INT8_MIN;                                  // unreachable when k <= n
}
```

## Complexity
| Method | Time | Extra space | Mutates input | Notes |
|---|---|---|---|---|
| Quickselect (random, 3-way) | O(n) avg, O(n^2) worst | O(1) | yes | ~2-3n compares expected |
| `std::nth_element` | O(n) avg, worst bounded (introselect) | O(1) | yes | libstdc++ falls back to heap-select |
| Min-heap size k | O(n log k) | O(k) | no | streaming, one pass, best when k << n |
| Histogram (int8) | O(n + 256) | 1 KB | no | branch-free counting pass |
| Sort | O(n log n) | O(1)-O(n) | yes | baseline |

Memory traffic: quickselect touches the array ~2-3 times on average (each partition streams the live range);
the heap and histogram read it exactly once - on a vocab of 32k-150k logits that single pass is what matters.

## Pitfalls
- Off-by-one mapping: k-th **largest** is index `n - k` in ascending order (or `k - 1` with `std::greater`).
- 2-way Lomuto partition + duplicates = O(n^2): LeetCode includes a large all-equal test that times it out.
- Recursive quickselect on adversarial input can recurse O(n) deep; the loop form here uses O(1) stack.
- Heap direction: for "top-k largest" keep a **min**-heap of size k (evict the smallest survivor). A max-heap of
  all n elements works but costs O(n) memory and O(n + k log n).
- `std::priority_queue` has no reserve and allocates; `std::push_heap` over a fixed buffer does not.
- Histogram: index with `x + 128` (int8 is signed; `hist[x]` with negative x is out-of-bounds UB).

## Interview angle (senior)
- **Top-k sampling / beam search / NMS pre-filter:** selecting the k best logits or detection scores every
  decode step. With a 50k-entry vocab and k = 40, the heap does one streaming pass with ~log2(40) = 5-level sifts
  only for the rare elements that enter; a full sort is ~log2(n) = 16x more compares and reorders the buffer.
- **int8 quantized logits:** the order of dequantized values equals the order of int8 values (positive scale), so
  select on the raw int8s - no dequantization needed. Histogram gives the threshold; then one more pass collects
  indices with `x > t`, plus enough `x == t` to reach exactly k (define the tie policy explicitly).
- **Worst case question:** "What is quickselect's worst case and how do you prevent it?" O(n^2); randomize the
  pivot, use 3-way partitioning, and/or cap the depth and fall back to median-of-medians (O(n) worst) or
  heap-select - which is exactly what introselect/`nth_element` does.
- **Parallel/NPU:** per-thread local top-k heaps, then merge (k * threads candidates). On GPUs, radix-select
  (histogram on the top bits, then refine) - the int8 histogram is its one-pass special case.
- **Determinism:** random pivots give nondeterministic *timing* but the same answer; if bit-exact timing is
  required (hard real-time), prefer the histogram or heap with their fixed bounds.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <functional>

int main() {
    Solution s;
    std::vector<int> a = {3, 2, 1, 5, 6, 4}, b = {3, 2, 3, 1, 2, 4, 5, 5, 6}, c = {7};
    assert(s.findKthLargest(a, 2) == 5 && s.findKthLargest(b, 4) == 4 && s.findKthLargest(c, 1) == 7);
    std::vector<int> dup(100000, 1);                       // quadratic for 2-way Lomuto
    assert(s.findKthLargest(dup, 50000) == 1);
    std::vector<int> asc(100000);
    for (int i = 0; i < 100000; ++i) asc[i] = i - 50000;   // sorted input
    assert(s.findKthLargest(asc, 1) == 49999 && s.findKthLargest(asc, 100000) == -50000);

    std::mt19937 rng(1);
    for (int t = 0; t < 500; ++t) {
        const size_t n = 1 + rng() % 200;
        const size_t k = 1 + rng() % n;
        std::vector<int8_t> v8(n);
        std::vector<int> v(n);
        for (size_t i = 0; i < n; ++i) v[i] = v8[i] = static_cast<int8_t>(rng() % 256 - 128);
        std::vector<int> sorted = v;
        std::sort(sorted.begin(), sorted.end(), std::greater<int>());
        const int want = sorted[k - 1];
        std::vector<int> w1 = v, w2 = v;
        assert(s.findKthLargest(w1, static_cast<int>(k)) == want);
        assert(s.viaNthElement(w2, static_cast<int>(k)) == want);
        assert(kth_largest_int8(v8.data(), n, k) == want);
        std::vector<Cand<int8_t>> heap(k);
        assert(topk(v8.data(), n, k, heap.data()) == k);
        for (size_t j = 0; j < k; ++j) {
            assert(heap[j].val == sorted[j]);                        // values, largest first
            assert(v8[heap[j].idx] == heap[j].val);                  // indices point at them
        }
    }
    const float logits[] = {0.1f, 2.5f, -1.0f, 2.4f};
    Cand<float> top[8];
    assert(topk(logits, 4, 8, top) == 4 && top[0].idx == 1 && top[1].idx == 3);  // k > n
    assert(topk(logits, 4, 0, top) == 0);                                        // k == 0
    puts("ok");
}
```
