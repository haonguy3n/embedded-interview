# 283. Move Zeroes

**Difficulty:** Easy · **Pattern:** Two pointers / stable compaction · **Link:** [LeetCode 283](https://leetcode.com/problems/move-zeroes/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Rearrange an integer array in place so every zero ends up at the back, while the non-zero values keep their original
relative order. No copy of the array is allowed.
Example: `[0, 1, 0, 3, 12]` -> `[1, 3, 12, 0, 0]`.

## Key insight
- This is stable compaction: copy each non-zero value down to a write index `w`, then zero-fill `[w, n)`.
- `w <= r` at all times, so in-place writes never overwrite unread input.
- Variant with swaps (`swap(a[w++], a[r])`) does it in one pass but costs more writes when there are few zeros.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    void moveZeroes(std::vector<int>& nums) {
        std::size_t w = 0;
        for (std::size_t r = 0; r < nums.size(); ++r)
            if (nums[r] != 0) nums[w++] = nums[r];
        std::fill(nums.begin() + static_cast<std::ptrdiff_t>(w), nums.end(), 0);
    }
};
```

## Embedded variant
Raw pointer + length, int8 data (a quantized tensor), no allocation. Two kernels:
1. In-place, branch-free compaction that returns the non-zero count.
2. Sparse-tensor compaction: emit (value, index) pairs into caller-owned fixed buffers - the COO format a sparse
   int8 layer or a pruned-weight packer consumes. The output capacity is explicit and overflow is reported.
```cpp
#include <cstring>

// Branch-free: always store, advance by the 0/1 flag. Returns number of non-zeros.
inline std::size_t move_zeroes_i8(std::int8_t* a, std::size_t n) {
    std::size_t w = 0;
    for (std::size_t r = 0; r < n; ++r) {
        const std::int8_t v = a[r];
        a[w] = v;            // w <= r: safe in place
        w += (v != 0);
    }
    if (w < n) std::memset(a + w, 0, n - w);
    return w;
}

// Dense int8 -> sparse (values, indices). Returns nnz, or SIZE_MAX if cap is too small (outputs then hold the
// first cap entries). Indices are uint16_t: tensors up to 65536 elements, half the bytes of uint32 indices.
inline std::size_t compact_nonzero_i8(const std::int8_t* in, std::size_t n,
                                      std::int8_t* vals, std::uint16_t* idx, std::size_t cap) {
    if (n > 65536) return SIZE_MAX;
    std::size_t k = 0;
    for (std::size_t i = 0; i < n; ++i) {
        if (in[i] == 0) continue;
        if (k == cap) return SIZE_MAX;
        vals[k] = in[i];
        idx[k] = static_cast<std::uint16_t>(i);
        ++k;
    }
    return k;
}
```

## Complexity
- O(n) time, O(1) extra space for the in-place form. One read pass plus one store stream plus a `memset` tail.
- Sparse form: output bytes = 3 * nnz (1 value + 2 index). It only saves memory when density < 1/3 for int8 data;
  at 50% sparsity COO int8 is *larger* than dense. Bitmask formats (1 bit per element + packed values) break even
  much earlier: n/8 + nnz bytes.

## Pitfalls
- Swap-based single pass is correct but does up to 2x the writes; on flash-backed or write-combining memory that matters.
- `nums.begin() + w` with `size_t` w: cast to `ptrdiff_t` to keep `-Wsign-conversion` builds clean.
- Must be stable - `std::partition` is not; `std::stable_partition` is, but may allocate a temporary buffer.
- Sparse packing: decide the overflow contract up front (fail, truncate, or fall back to dense).
- `-0.0f` compares equal to `0.0f` if this is ever done on float data; NaN compares unequal and is kept.

## Interview angle (senior)
- Zero compaction is how structured/unstructured pruning becomes real savings: ReLU outputs and pruned weights are
  often 50-90% zero, and NPUs (and CMSIS-NN style kernels) consume compressed forms to skip MACs and DMA bytes.
- Follow-up: *when is sparse worth it?* Only when the format overhead plus irregular access is cheaper than dense MACs.
  On SIMD cores dense int8 is so fast that < ~70-80% sparsity often loses; structured 2:4 sparsity exists precisely to
  keep the access pattern regular.
- Follow-up: *can this vectorize?* Yes: compare to zero, get a mask, use a compress/pack instruction (AVX-512 `vpcompressb`,
  SVE `COMPACT`) or a shuffle LUT indexed by the mask.
- Follow-up: *interrupt-safe?* In-place compaction of a buffer DMA is still writing into is a race - compact only
  completed halves (ping-pong buffers).

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
int main() {
    Solution s;
    std::vector<int> a{0, 1, 0, 3, 12}, b{0}, c{1, 2, 3}, d{0, 0, -1};
    s.moveZeroes(a); assert((a == std::vector<int>{1, 3, 12, 0, 0}));
    s.moveZeroes(b); assert((b == std::vector<int>{0}));
    s.moveZeroes(c); assert((c == std::vector<int>{1, 2, 3}));
    s.moveZeroes(d); assert((d == std::vector<int>{-1, 0, 0}));

    std::int8_t t[] = {0, -128, 0, 0, 127, 5, 0};
    assert(move_zeroes_i8(t, 7) == 3);
    const std::int8_t want[] = {-128, 127, 5, 0, 0, 0, 0};
    assert(std::memcmp(t, want, 7) == 0);
    assert(move_zeroes_i8(t, 0) == 0);

    const std::int8_t dense[] = {0, 3, 0, 0, -7, 0, 1};
    std::int8_t v[4]; std::uint16_t ix[4];
    assert(compact_nonzero_i8(dense, 7, v, ix, 4) == 3);
    assert(v[0] == 3 && ix[0] == 1 && v[1] == -7 && ix[1] == 4 && v[2] == 1 && ix[2] == 6);
    assert(compact_nonzero_i8(dense, 7, v, ix, 2) == SIZE_MAX);  // capacity overflow reported
    puts("ok");
}
```
