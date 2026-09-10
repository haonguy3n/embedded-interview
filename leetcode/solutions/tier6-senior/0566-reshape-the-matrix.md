# 566. Reshape the Matrix

**Difficulty:** Easy · **Pattern:** Index arithmetic / row-major layout · **Link:** [LeetCode 566](https://leetcode.com/problems/reshape-the-matrix/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given an `m x n` matrix and a target shape `r x c`, return the same elements in the same row-major reading order laid
out as `r` rows of `c`. If `m * n != r * c` the reshape is impossible; return the original matrix.
Example: `[[1,2],[3,4]]` to `1 x 4` -> `[[1,2,3,4]]`; to `2 x 4` -> unchanged.

## Key insight
- Row-major order defines a flat index `f = i * n + j`. The output element `(f / c, f % c)` gets it. One loop over
  `f` in `[0, m*n)` does everything.
- In a real tensor library this is not a copy at all: a contiguous buffer reshaped to a compatible shape is the same
  bytes with new `shape`/`strides` metadata - a zero-cost **view**. LeetCode's `vector<vector<int>>` forces a copy
  because each row is a separate allocation.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <numeric>
#include <vector>

class Solution {
public:
    std::vector<std::vector<int>> matrixReshape(std::vector<std::vector<int>>& mat, int r, int c) {
        const int m = static_cast<int>(mat.size()), n = static_cast<int>(mat[0].size());
        if (static_cast<long long>(r) * c != static_cast<long long>(m) * n) return mat;
        std::vector<std::vector<int>> out(r, std::vector<int>(c));
        for (int f = 0; f < m * n; ++f) out[f / c][f % c] = mat[f / n][f % n];
        return out;
    }
};
```

## Embedded variant
A minimal 2D tensor view over a flat buffer (like the metadata an inference runtime keeps per tensor). `reshape`
succeeds without copying only if the view is contiguous in row-major order; a transposed (strided) view cannot be
reshaped in place and must be materialized first. This is the `view()` vs `reshape()` / `.contiguous()` distinction
in PyTorch, and why runtimes insert explicit copy/transpose ops when layouts disagree.
```cpp
struct View2D {
    int8_t* data;
    int32_t rows, cols;
    int32_t row_stride, col_stride;  // in elements
    bool contiguous() const { return col_stride == 1 && (rows <= 1 || row_stride == cols); }
    int8_t& at(int32_t i, int32_t j) const { return data[i * row_stride + j * col_stride]; }
};

// Zero-copy reshape. Returns false (and leaves *out untouched) if sizes mismatch or the view is not contiguous.
inline bool reshape_view(const View2D& v, int32_t r, int32_t c, View2D* out) {
    if (static_cast<int64_t>(r) * c != static_cast<int64_t>(v.rows) * v.cols) return false;
    if (!v.contiguous()) return false;
    *out = View2D{v.data, r, c, c, 1};
    return true;
}

// Materialize any (possibly strided) view into a dense row-major buffer of rows*cols elements.
inline View2D make_contiguous(const View2D& v, int8_t* dst) {
    int8_t* p = dst;
    for (int32_t i = 0; i < v.rows; ++i)
        for (int32_t j = 0; j < v.cols; ++j) *p++ = v.at(i, j);
    return View2D{dst, v.rows, v.cols, v.cols, 1};
}

inline View2D transpose_view(const View2D& v) {  // zero-copy: swap shape and strides
    return View2D{v.data, v.cols, v.rows, v.col_stride, v.row_stride};
}
```

## Complexity
- LeetCode: O(mn) time and O(mn) output; one `/` and one `%` pair per element per side - could be replaced by two
  incrementing counters to avoid divisions (useful on MCUs without a hardware divider).
- View reshape: O(1), zero bytes moved. Materializing a strided view: O(mn) with strided reads (cache-unfriendly for
  large column strides - see 867 for tiling).

## Pitfalls
- Check `r * c == m * n` in a wider type if dimensions can be large (here they are small, but the habit matters for
  tensor shapes that multiply to more than 2^31 elements).
- Return the original matrix (not an empty one) when the reshape is invalid.
- `f / c` and `f % c` use the *output* column count; `f / n`, `f % n` the *input* one - easy to swap.
- A view is aliasing: writing through the reshaped view modifies the original. That is the point, but document it.
- `contiguous()` must treat `rows == 1` as contiguous regardless of `row_stride` (a single row has no row step).

## Interview angle (senior)
- Reshape vs transpose: reshape keeps memory order and only reinterprets it; transpose changes the logical order, so
  it is a stride swap (free) until someone needs contiguous data, then it is a full copy.
- Follow-up: *NCHW to NHWC?* That is a permute, not a reshape - it moves bytes. Runtimes (TFLite, CMSIS-NN) pick one
  layout (NHWC for int8 kernels on Arm) and convert once at model conversion time, not at inference.
- Follow-up: *when is flatten before a fully connected layer free?* When the preceding tensor is contiguous; the
  flatten op becomes a no-op in the memory planner (buffer aliasing), saving a copy and an arena slot.
- Follow-up: *alignment?* A reshaped view keeps the base pointer, so SIMD alignment of rows is preserved only if the
  new row length times element size is a multiple of the vector width - otherwise pad rows (stride > cols).

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 2}, {3, 4}};
    assert((s.matrixReshape(a, 1, 4) == std::vector<std::vector<int>>{{1, 2, 3, 4}}));
    assert((s.matrixReshape(a, 2, 4) == a));
    assert((s.matrixReshape(a, 4, 1) == std::vector<std::vector<int>>{{1}, {2}, {3}, {4}}));
    std::vector<std::vector<int>> b{{1, 2, 3}, {4, 5, 6}};
    assert((s.matrixReshape(b, 3, 2) == std::vector<std::vector<int>>{{1, 2}, {3, 4}, {5, 6}}));
    assert((s.matrixReshape(b, 2, 3) == b));

    int8_t buf[6];
    std::iota(buf, buf + 6, 1);  // 1..6 as a 2x3 row-major tensor
    View2D v{buf, 2, 3, 3, 1}, r{};
    assert(reshape_view(v, 3, 2, &r) && r.data == buf && r.at(2, 0) == 5 && r.at(1, 1) == 4);
    assert(!reshape_view(v, 4, 2, &r));
    View2D t = transpose_view(v);  // 3x2: [[1,4],[2,5],[3,6]]
    assert(t.at(0, 1) == 4 && t.at(2, 0) == 3 && !t.contiguous());
    assert(!reshape_view(t, 1, 6, &r));  // strided: needs a copy
    int8_t dense[6];
    View2D tc = make_contiguous(t, dense);
    View2D flat{};
    assert(reshape_view(tc, 1, 6, &flat));
    const int8_t expect[6] = {1, 4, 2, 5, 3, 6};
    for (int j = 0; j < 6; ++j) assert(flat.at(0, j) == expect[j]);
    View2D row{buf, 1, 6, 999, 1};  // single row: row_stride irrelevant
    assert(row.contiguous());
    puts("ok");
}
```
