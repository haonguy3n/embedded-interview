# Capstone 5: Similarity search - cosine top-k, AoS vs SoA, fp32 vs int8

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md)

## Task
A device stores a fixed table of `N` embeddings of dimension `D` (e.g. face or keyword-spotting enrollment
vectors, N = 10k, D = 128). Given a query embedding, return the `k` most similar rows by cosine similarity.
Discuss memory layout (AoS vs SoA), make the inner loop vectorize, add an int8 version, and implement top-k
with a small fixed-size heap. Measure the variants.

## Clarifying questions to ask first
- `N`, `D`, `k`? Is the table static (flash) or updated at runtime (enroll/delete)?
- One query at a time (latency) or batches of queries (throughput -> GEMM)?
- Exact top-k required, or is approximate (quantized, pruned) acceptable? What recall target?
- Is there metadata filtering ("only label == X")? Which fields are scanned without computing a dot?
- Memory budget: does the fp32 table (`4*N*D` B = 5 MB here) even fit? int8 is 1.25 MB.
- Are stored embeddings already L2-normalized by the model? Are zero vectors possible?

## Constraints / assumptions
- Table built once; queries are the hot path. No allocation per query; `k` is a compile-time constant.
- Cosine similarity `a.b / (|a||b|)`: normalize every row once at build time and the query once per query,
  so the hot loop is a pure dot product (no sqrt, no divide per row).
- Ties broken by lower index for deterministic output.

## Approach
1. **Pre-normalize** rows and query -> cosine == dot. Saves `N` square roots and divisions per query, and
   bounds every component to `[-1, 1]`, which makes int8 quantization trivial (one global scale `1/127`).
2. **Layouts**
   - **Row-major** (each embedding contiguous; "AoS" of vectors): one query vs all rows = `N` independent dot
     products, each a unit-stride stream of `D` floats. Accumulators live in registers; the table is read exactly
     once, sequentially - ideal for hardware prefetch.
   - **Dimension-major / SoA** (`table[dim][row]`): vectorize *across rows*: `scores[r] += q[j] * col_j[r]`.
     Also unit stride, but it needs an array of partial scores that is loaded and stored `D` times; blocked to
     256 rows so it stays in L1. Wins when `D` is tiny or when SIMD horizontal reductions are expensive.
   - **AoS records** (`{id, label, float v[D]}`): fine for the dot (the vector is still contiguous), but scanning a
     single metadata field strides over 520-byte records - every cache line fetched delivers 2 useful bytes.
     Keep metadata in separate columns (SoA) and embeddings row-major: the **hybrid** is what you ship.
3. **Vectorizable dot products.** A float reduction with one accumulator is a serial dependency chain; the
   compiler may not reorder it without `-ffast-math`. Use 8 independent accumulators (the fixed-size inner loop
   becomes one SIMD register). int8 -> int32 sums are associative, so the plain loop vectorizes (PMADDWD /
   VNNI on x86, SDOT on Arm).
4. **int8 embeddings**: `q = round(127 * v)`; score = int32 dot (`D * 127^2` max, no overflow for `D < 133k`).
   All rows share one scale, so ranking happens directly on int32 - dequantize only the final `k` scores.
5. **Top-k**: fixed-capacity min-heap of size `k`, root = worst kept item. Most candidates are rejected with a
   single compare against the root; accepted ones cost `O(log k)`. Final insertion sort of `k` items.

## Code
```cpp
// simsearch.cpp - cosine top-k over a fixed N x D embedding table: row-major vs
// dimension-major (SoA) layouts, fp32 and int8, fixed-size min-heap for top-k.
// g++ -std=c++20 -Wall -Wextra -O3 -march=native simsearch.cpp && ./a.out
#include <algorithm>
#include <array>
#include <cassert>
#include <chrono>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <random>
#include <utility>
#include <vector>

// ---------------------------------------------------------------------------
// Fixed-capacity top-k: min-heap of the best K so far; root = worst kept item.
// No allocation; O(log K) per accepted candidate, O(1) reject in the common case.
// ---------------------------------------------------------------------------
template <typename Score, int K>
struct TopK {
    struct Item { Score score; int idx; };
    std::array<Item, K> h{};
    int n = 0;
    // "a < b" for the heap == a is BETTER than b  ->  heap max (root) is the WORST item.
    static bool better(const Item& a, const Item& b) {
        return a.score > b.score || (a.score == b.score && a.idx < b.idx);
    }
    void push(Score s, int idx) {
        const Item it{s, idx};
        if (n < K) {
            h[n++] = it;
            std::push_heap(h.begin(), h.begin() + n, better);
        } else if (better(it, h[0])) {  // beats the current worst
            std::pop_heap(h.begin(), h.end(), better);
            h[K - 1] = it;
            std::push_heap(h.begin(), h.end(), better);
        }
    }
    // Best-first result (destroys heap order; call once). Insertion sort: K is tiny.
    std::array<Item, K> sorted() {
        for (int i = 1; i < n; ++i)
            for (int j = i; j > 0 && better(h[j], h[j - 1]); --j) std::swap(h[j], h[j - 1]);
        return h;
    }
};

// ---------------------------------------------------------------------------
// Dot products. fp32: several independent accumulators so the compiler can use
// SIMD WITHOUT -ffast-math (a single-accumulator float sum is a serial chain it
// may not reorder). int8: integer adds are associative, so the plain loop vectorizes.
// ---------------------------------------------------------------------------
inline float dot_f32(const float* a, const float* b, int d) {
    float acc[8] = {};
    int i = 0;
    for (; i + 8 <= d; i += 8)
        for (int l = 0; l < 8; ++l) acc[l] += a[i + l] * b[i + l];
    float s = 0.0f;
    for (; i < d; ++i) s += a[i] * b[i];
    for (float v : acc) s += v;
    return s;
}

inline int32_t dot_s8(const int8_t* a, const int8_t* b, int d) {
    int32_t s = 0;
    for (int i = 0; i < d; ++i) s += int32_t{a[i]} * int32_t{b[i]};
    return s;
}

void normalize(float* v, int d) {
    const float nrm = std::sqrt(dot_f32(v, v, d));
    const float inv = nrm > 0.0f ? 1.0f / nrm : 0.0f;  // zero vector stays zero
    for (int i = 0; i < d; ++i) v[i] *= inv;
}

// ---------------------------------------------------------------------------
// Layout 1: row-major (each embedding contiguous). One query vs all rows = N
// independent dot products, each a unit-stride stream of D floats.
// ---------------------------------------------------------------------------
template <int K>
auto search_rowmajor(const float* table, int n, int d, const float* q) {
    TopK<float, K> top;
    for (int r = 0; r < n; ++r) top.push(dot_f32(table + static_cast<size_t>(r) * d, q, d), r);
    return top.sorted();
}

// ---------------------------------------------------------------------------
// Layout 2: dimension-major / SoA (table[dim][row]). Vectorize ACROSS rows:
// scores[r] += q[j] * col_j[r]. Needs a score block; blocked so it stays in L1.
// ---------------------------------------------------------------------------
template <int K>
auto search_dimmajor(const float* table_t, int n, int d, const float* q) {
    constexpr int B = 256;  // 1 KiB of partial scores
    float scores[B];
    TopK<float, K> top;
    for (int r0 = 0; r0 < n; r0 += B) {
        const int nb = std::min(B, n - r0);
        std::fill(scores, scores + nb, 0.0f);
        for (int j = 0; j < d; ++j) {
            const float qj = q[j];
            const float* col = table_t + static_cast<size_t>(j) * n + r0;
            for (int r = 0; r < nb; ++r) scores[r] += qj * col[r];  // unit stride, vectorizes
        }
        for (int r = 0; r < nb; ++r) top.push(scores[r], r0 + r);
    }
    return top.sorted();
}

// ---------------------------------------------------------------------------
// int8: rows are unit-norm, so every component is in [-1, 1]; one global scale
// 1/127 works and keeps scores comparable across rows (ranking in pure int32).
// ---------------------------------------------------------------------------
inline int8_t q8(float v) {
    return static_cast<int8_t>(std::clamp(std::lround(v * 127.0f), -127L, 127L));
}

template <int K>
auto search_s8(const int8_t* table, int n, int d, const int8_t* q) {
    TopK<int32_t, K> top;
    for (int r = 0; r < n; ++r) top.push(dot_s8(table + static_cast<size_t>(r) * d, q, d), r);
    return top.sorted();  // cosine ~= score / 127^2
}

// AoS record with metadata interleaved - what "naive" code often ships.
constexpr int kD = 128;
struct RecordAoS {
    uint32_t id;
    uint16_t label;
    float v[kD];
};

// ---------------------------------------------------------------------------
// Tests + timing
// ---------------------------------------------------------------------------
template <typename F>
static double time_ms(F&& f, int reps) {
    const auto t0 = std::chrono::steady_clock::now();
    for (int i = 0; i < reps; ++i) f();
    const auto t1 = std::chrono::steady_clock::now();
    return std::chrono::duration<double, std::milli>(t1 - t0).count() / reps;
}

int main() {
    // TopK unit test.
    {
        TopK<int, 3> t;
        for (int v : {5, 1, 9, 7, 3, 9, 8}) t.push(v, v * 10);
        auto s = t.sorted();
        assert(t.n == 3 && s[0].score == 9 && s[1].score == 9 && s[2].score == 8);
        assert(s[0].idx == 90);
        TopK<int, 4> few;  // fewer items than K
        few.push(2, 0); few.push(4, 1);
        auto f = few.sorted();
        assert(few.n == 2 && f[0].idx == 1 && f[1].idx == 0);
    }
    constexpr int N = 10000, K = 10, D = kD;
    std::mt19937 rng(123);
    std::normal_distribution<float> G(0.0f, 1.0f);

    std::vector<float> rm(static_cast<size_t>(N) * D);  // row-major
    for (auto& v : rm) v = G(rng);
    rm[5] = 0.0f;
    for (int r = 0; r < N; ++r) normalize(&rm[static_cast<size_t>(r) * D], D);
    std::vector<float> dm(static_cast<size_t>(N) * D);  // dimension-major copy
    for (int r = 0; r < N; ++r)
        for (int j = 0; j < D; ++j) dm[static_cast<size_t>(j) * N + r] = rm[static_cast<size_t>(r) * D + j];
    std::vector<int8_t> t8(rm.size());
    for (size_t i = 0; i < rm.size(); ++i) t8[i] = q8(rm[i]);
    std::vector<RecordAoS> aos(N);
    std::vector<uint16_t> labels(N);  // SoA metadata column
    for (int r = 0; r < N; ++r) {
        aos[r].id = r;
        aos[r].label = labels[r] = static_cast<uint16_t>(r % 50);
        std::copy_n(&rm[static_cast<size_t>(r) * D], D, aos[r].v);
    }

    // Query = row 4242 + noise, normalized once.
    constexpr int kTarget = 4242;
    std::vector<float> q(D);
    for (int j = 0; j < D; ++j) q[j] = rm[static_cast<size_t>(kTarget) * D + j] + 0.02f * G(rng);
    normalize(q.data(), D);
    std::vector<int8_t> q8v(D);
    for (int j = 0; j < D; ++j) q8v[j] = q8(q[j]);

    // Reference: all scores in double, full sort.
    std::vector<std::pair<double, int>> ref(N);
    for (int r = 0; r < N; ++r) {
        double s = 0;
        for (int j = 0; j < D; ++j) s += double(rm[static_cast<size_t>(r) * D + j]) * q[j];
        ref[r] = {s, r};
    }
    std::sort(ref.begin(), ref.end(), [](auto& a, auto& b) { return a.first > b.first; });

    const auto a = search_rowmajor<K>(rm.data(), N, D, q.data());
    const auto b = search_dimmajor<K>(dm.data(), N, D, q.data());
    const auto c = search_s8<K>(t8.data(), N, D, q8v.data());
    assert(a[0].idx == kTarget && b[0].idx == kTarget && c[0].idx == kTarget);
    for (int i = 0; i < K; ++i) {  // compare scores, not indices (near-ties may swap)
        assert(std::fabs(a[i].score - ref[i].first) < 1e-5);
        assert(std::fabs(b[i].score - ref[i].first) < 1e-5);
    }
    assert(std::fabs(c[0].score / (127.0 * 127.0) - ref[0].first) < 0.02);
    int recall = 0;  // int8 top-K vs exact top-K
    for (int i = 0; i < K; ++i)
        for (int j = 0; j < K; ++j) recall += c[i].idx == ref[j].second;
    std::printf("int8 recall@%d vs fp32: %d/%d\n", K, recall, K);
    assert(recall >= K / 2);
    assert(dot_f32(&rm[5 * D], &rm[5 * D], D) > 0.999f);  // normalized row

    // Timing: report only (machine- and flag-dependent; meaningless under sanitizers).
    volatile int sink = 0;
    const int reps = 20;
    std::printf("N=%d D=%d, ms per query:\n", N, D);
    std::printf("  fp32 row-major      %.3f\n", time_ms([&] { sink = sink + search_rowmajor<K>(rm.data(), N, D, q.data())[0].idx; }, reps));
    std::printf("  fp32 dim-major/SoA  %.3f\n", time_ms([&] { sink = sink + search_dimmajor<K>(dm.data(), N, D, q.data())[0].idx; }, reps));
    std::printf("  int8 row-major      %.3f\n", time_ms([&] { sink = sink + search_s8<K>(t8.data(), N, D, q8v.data())[0].idx; }, reps));
    std::printf("  fp32 AoS records    %.3f\n", time_ms([&] {
        TopK<float, K> t;
        for (int r = 0; r < N; ++r) t.push(dot_f32(aos[r].v, q.data(), D), r);
        sink = sink + t.sorted()[0].idx; }, reps));
    // Scanning ONE field: AoS strides over 520-byte records, SoA reads a dense 2-byte column.
    int cnt_aos = 0, cnt_soa = 0;
    std::printf("  label filter AoS    %.3f\n", time_ms([&] { cnt_aos = 0; for (auto& r : aos) cnt_aos += r.label == 7; }, reps));
    std::printf("  label filter SoA    %.3f\n", time_ms([&] { cnt_soa = 0; for (auto l : labels) cnt_soa += l == 7; }, reps));
    assert(cnt_aos == N / 50 && cnt_soa == N / 50);
    std::puts("ok");
}
```

Sample output on a 2-vCPU x86 box (`-O3 -march=native`; numbers are noisy and machine-specific, the program
reports but never asserts timing):
```
int8 recall@10 vs fp32: 8/10
N=10000 D=128, ms per query:
  fp32 row-major      0.260
  fp32 dim-major/SoA  0.271
  int8 row-major      0.130
  fp32 AoS records    0.237
  label filter AoS    0.005
  label filter SoA    0.002
```
At `-O2`, GCC 13 uses its "very cheap" vectorizer cost model, which skips loops with a runtime trip count:
the dimension-major loop and the int8 dot then run scalar and became 4-10x slower in the same run, while the
fixed-8-accumulator fp32 dot stays vectorized. Lesson: check the flags and the assembly (`-fopt-info-vec`),
or give the compiler compile-time trip counts (templated `D`).

## Complexity & bytes moved
- Time: `N*D` MACs + `N` heap compares (`O(N log k)` worst case, `~O(N)` typical).
- Bytes per query: fp32 table `4*N*D` = 5.1 MB; int8 table `N*D` = 1.28 MB; query stays in L1/registers.
  At batch 1 this is **memory bound** (2 FLOP per 4 bytes for fp32): on a phone with ~10 GB/s effective,
  5 MB is ~0.5 ms minimum - int8 cuts the floor by 4x, which is where its speedup comes from once the table
  exceeds the cache.
- Dimension-major adds `2 * 4 * N * D` bytes of L1 score traffic (load + store per MAC) - cheap in L1, but why it
  rarely beats row-major with register accumulators.
- Extra memory: heap `k * 8` bytes, score block 1 KiB. No per-query allocation.

## Pitfalls
- Normalizing inside the loop (sqrt + divide per row) instead of once at build time.
- Zero vectors: normalization divides by 0 -> NaN that poisons comparisons. Guard (done) or reject at enroll.
- Float reductions that silently do not vectorize (single accumulator, no `-ffast-math`), or loops not
  vectorized at `-O2` on GCC. Verify with `-fopt-info-vec-missed` or by reading the assembly.
- int8 dot accumulated in int16 (overflows after 2 terms of 127*127) - always int32.
- Per-row int8 scales break direct int32 ranking (then you must multiply by each row's scale - still cheap).
- Heap with the wrong polarity: keeping the best `k` needs a heap whose root is the *worst* kept item
  (a min-heap on score); a max-heap would evict the best candidates.
- `std::priority_queue<>` uses a `std::vector` (heap allocation) - use a fixed `std::array` for real-time code.
- Comparing top-k indices across fp32 variants: near-ties may legitimately swap - compare scores with tolerance.

## Follow-ups a senior interviewer asks (with answers)
- **Which layout do you ship?** Row-major contiguous embeddings, 16/64-byte aligned rows (pad `D` to a multiple
  of the SIMD width), metadata in separate SoA columns. The access pattern is "one query against every row",
  and row-major gives a single sequential stream with register accumulators. Dimension-major only if `D` is tiny
  (e.g. 8) so rows are shorter than a vector register, or for batched queries on hardware that prefers it.
- **Many queries at once?** It becomes a GEMM `Q[M x D] * T^T[D x N]` - tile it so a block of table rows stays in
  cache while all queries sweep it; now compute bound instead of bandwidth bound.
- **N = 10 million?** Exhaustive scan is too slow: IVF (cluster centroids, search only nearest lists), product
  quantization (PQ: 8-32 bytes per vector, LUT-based distance), HNSW graphs. FAISS combines IVF + PQ.
- **Recall loss from int8?** Measured 8/10 here with random data where the top-10 scores are nearly tied (random
  128-D vectors are nearly orthogonal); real embeddings have more separated neighbors. Standard trick: int8
  scan for top `4k`, then re-rank those with fp32 (a few extra dot products, recall back to ~100%).
- **Why a heap and not `nth_element` over all scores?** `nth_element` needs an `N`-float score buffer (40 KB here)
  and a second pass; the heap is streaming with `k` entries and rejects most rows with one compare.
  For large `k` (hundreds), `nth_element` on a buffer can win.
- **MCU without cache (flash XIP)?** Store the table in flash in int8; sequential row-major reads suit the flash
  prefetch buffer; use SMLAD after sign-extending pairs (or Helium VMLADAV on M55).
- **Binary embeddings?** 1 bit per dim, Hamming distance via XOR + popcount: 32x smaller than fp32, often used as a
  first-stage filter.
