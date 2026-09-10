# 766. Toeplitz Matrix

**Difficulty:** Easy · **Pattern:** Matrix diagonals / streaming check · **Link:** [LeetCode 766](https://leetcode.com/problems/toeplitz-matrix/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Decide whether every top-left to bottom-right diagonal of an `m x n` matrix holds a single repeated value.
Example: `[[1,2,3,4],[5,1,2,3],[9,5,1,2]]` -> true; `[[1,2],[2,2]]` -> false (diagonal `1, 2`).

## Key insight
- A matrix is Toeplitz iff `a[i][j] == a[i-1][j-1]` for every `i >= 1, j >= 1`. Checking only neighbors is enough -
  equality is transitive along each diagonal.
- Equivalently: each row is the previous row shifted right by one, with one new element entering on the left. So
  the check needs only **one previous row** of memory - which answers the classic follow-up "the matrix is on disk
  and only one row fits in memory".
- Why it matters for ML: a 1D convolution `y = w * x` written as a matrix-vector product `y = T x` has a Toeplitz
  `T` (each row is the kernel shifted by one). 2D conv gives a doubly-block-Toeplitz matrix. im2col materializes a
  related Toeplitz-structured matrix to reuse GEMM - trading memory (duplicated inputs) for kernel speed.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <vector>

class Solution {
public:
    bool isToeplitzMatrix(std::vector<std::vector<int>>& matrix) {
        for (size_t i = 1; i < matrix.size(); ++i)
            for (size_t j = 1; j < matrix[i].size(); ++j)
                if (matrix[i][j] != matrix[i - 1][j - 1]) return false;
        return true;
    }
};
```

## Embedded variant
Streaming check when rows arrive one at a time (from a flash file, a UART, or DMA chunks) and RAM holds a single row.
The comparison `cur[1..n) == prev[0..n-1)` is a `memcmp` of `n - 1` elements - vectorized by the C library.
Also: building the Toeplitz matrix of a 1D "valid" convolution, to show the conv-as-matmul link concretely.
```cpp
class ToeplitzStream {
    int32_t* prev_;    // caller-provided, n elements
    size_t n_;
    bool have_prev_ = false, ok_ = true;
public:
    ToeplitzStream(int32_t* scratch, size_t n) : prev_(scratch), n_(n) {}
    // Feed the next row (n elements). Returns the verdict so far; can stop early once false.
    bool push_row(const int32_t* row) {
        if (ok_ && have_prev_ && n_ > 1) ok_ = std::memcmp(row + 1, prev_, (n_ - 1) * sizeof(int32_t)) == 0;
        std::memcpy(prev_, row, n_ * sizeof(int32_t));
        have_prev_ = true;
        return ok_;
    }
};

// Valid 1D correlation of x (length n) with kernel w (length k) as y = T x, T is (n-k+1) x n, row-major.
// Row r holds w at columns [r, r+k): each row is the previous shifted right by one -> Toeplitz.
inline void conv1d_toeplitz(const int8_t* w, size_t k, size_t n, int8_t* T) {
    const size_t rows = n - k + 1;
    std::memset(T, 0, rows * n);
    for (size_t r = 0; r < rows; ++r)
        for (size_t t = 0; t < k; ++t) T[r * n + r + t] = w[t];
}
```

## Complexity
- O(mn) time, O(1) extra for the in-memory version; reads each element once plus the previous row (cache-resident).
- Streaming: O(n) memory (one row), O(n) per row. `memcmp` compares 16-32 bytes per instruction on SIMD targets.
- Toeplitz conv matrix: `(n-k+1) * n` bytes, almost all zeros - that waste is why conv is implemented directly or via
  im2col (dense `k`-wide rows) rather than by materializing `T`.

## Pitfalls
- Starting loops at 0 and reading `[i-1][j-1]` out of bounds.
- Single row or single column matrices are always Toeplitz (loops do nothing - make sure they do not crash).
- Streaming: compare `row[1..]` with `prev[0..n-1)`, not `row[0..]` - off-by-one shifts the wrong way and would test
  anti-diagonals (a Hankel matrix).
- Using `memcmp` on floats: `-0.0f` vs `0.0f` differ bitwise but compare equal; NaN is the reverse. Fine for ints.

## Interview angle (senior)
- Follow-ups straight from LeetCode: *only one row fits in memory* -> streaming above. *Only part of a row fits* ->
  process vertical strips: for strip `[j0, j0+L)` read that slice of every row and compare it with the previous
  row's slice `[j0-1, j0+L-1)` - two slices of `L` elements in RAM, one pass over the file per strip (seeks).
- Conv-as-matmul: `y = T x` with Toeplitz `T` explains why FFT convolution works (circulant matrices are diagonalized
  by the DFT) and why im2col + GEMM duplicates each input value up to `k` (1D) or `kh * kw` (2D) times - memory the
  edge device may not have. Direct / Winograd / indirect-GEMM kernels avoid the duplication.
- Toeplitz systems also appear in audio: Levinson-Durbin solves the autocorrelation (Toeplitz) system for LPC
  coefficients in O(n^2) instead of O(n^3).

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    std::vector<std::vector<int>> a{{1, 2, 3, 4}, {5, 1, 2, 3}, {9, 5, 1, 2}};
    std::vector<std::vector<int>> b{{1, 2}, {2, 2}};
    std::vector<std::vector<int>> row{{1, 2, 3}}, col{{1}, {2}, {3}};
    assert(s.isToeplitzMatrix(a) && !s.isToeplitzMatrix(b));
    assert(s.isToeplitzMatrix(row) && s.isToeplitzMatrix(col));

    int32_t scratch[4];
    ToeplitzStream ts(scratch, 4);
    const int32_t r0[4] = {1, 2, 3, 4}, r1[4] = {5, 1, 2, 3}, r2[4] = {9, 5, 1, 2}, bad[4] = {0, 9, 5, 2};
    assert(ts.push_row(r0) && ts.push_row(r1) && ts.push_row(r2));
    assert(!ts.push_row(bad) && !ts.push_row(r2));  // stays false
    int32_t one;
    ToeplitzStream narrow(&one, 1);
    assert(narrow.push_row(r0) && narrow.push_row(r1));

    // Conv-as-matmul: build T, check it is Toeplitz, and that T x equals direct correlation.
    const size_t n = 8, k = 3, rows = n - k + 1;
    const int8_t w[k] = {1, -2, 3};
    const int8_t x[n] = {5, -1, 7, 0, 2, -8, 4, 6};
    int8_t T[rows * n];
    conv1d_toeplitz(w, k, n, T);
    std::vector<std::vector<int>> Tm(rows, std::vector<int>(n));
    for (size_t r = 0; r < rows; ++r)
        for (size_t c = 0; c < n; ++c) Tm[r][c] = T[r * n + c];
    assert(s.isToeplitzMatrix(Tm));
    for (size_t r = 0; r < rows; ++r) {
        int32_t mv = 0, direct = 0;
        for (size_t c = 0; c < n; ++c) mv += int32_t{T[r * n + c]} * x[c];
        for (size_t t = 0; t < k; ++t) direct += int32_t{w[t]} * x[r + t];
        assert(mv == direct);
    }
    puts("ok");
}
```
