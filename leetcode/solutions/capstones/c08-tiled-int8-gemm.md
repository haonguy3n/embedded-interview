# C08. Tiled int8 GEMM with a 4x4 Register Micro-Kernel

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Compute `C = A * B` with `A` (MxK) and `B` (KxN) int8 and `C` int32. Write it four ways and prove they agree:
naive `ijk`, loop-reordered `ikj`, cache-blocked with packed panels, and a 4x4 register-blocked micro-kernel
driving the blocked version. Print (do not assert) rough timings, then discuss why each step helps and how it maps
onto real int8 hardware (NEON SDOT, Helium, CMSIS-NN, NPUs).

This is the kernel underneath fully connected layers, 1x1 convolutions, im2col convolutions and attention.

## Clarifying questions to ask first
- Layouts: row-major both? Is `B` (the weights) constant so it can be **pre-packed offline**? (Usually yes.)
- Zero points: symmetric int8 weights (zp = 0) and asymmetric activations? That changes the inner loop (see follow-ups).
- Is output requantized to int8 in the same pass (fused epilogue), or is int32 `C` the product?
- Target: cached core (Cortex-A / M7 with D-cache) or cacheless MCU with TCM + DMA? Tile sizing differs.
- Maximum `K`? Determines whether int32 accumulation is provably safe.
- Is a scratch workspace allowed, and how big? (Packing needs `MC*KC + KC*NC` bytes.)

## Constraints / assumptions
- Row-major, int8 inputs in [-128, 127], int32 output, no requantization (keeps the core visible).
- Workspace is caller-provided and fixed-size (20 KB here) - static on an MCU, no heap in the kernel.
- Arbitrary `M, N, K` including sizes not divisible by the tile sizes; packing zero-pads edges.
- `K <= 131071` so int32 cannot overflow (proved below).

## Approach
1. **Naive ijk** - the dot-product form. Inner loop walks `B` down a column: stride `N` bytes per MAC, so once `B`
   is bigger than cache every MAC touches a new cache line.
2. **ikj** - hoist `A[i][k]` and stream row `k` of `B` into row `i` of `C`. All inner accesses are unit-stride;
   the compiler vectorizes it as an axpy. Still re-reads all of `B` for every row of `A`.
3. **Blocked + packed (GotoBLAS/BLIS structure)**:
   - Loop `jc` over `NC`-wide column panels, `pc` over `KC`-deep slices. Pack `B[pc:pc+KC, jc:jc+NC]` once into
     NR-wide micro-panels (`k`-major, NR bytes per `k`): this panel is reused by every row of `A`.
   - Loop `ic` over `MC`-tall row blocks; pack `A[ic:ic+MC, pc:pc+KC]` into MR-tall micro-panels.
   - For each (MR x NR) micro-tile, call the micro-kernel over the packed data: pure sequential reads.
4. **4x4 micro-kernel** - 16 int32 accumulators live in registers for the entire `kc` loop. Per `k` it loads 4
   bytes of A and 4 bytes of B and performs 16 MACs (an outer product). C is touched once per `KC` slice, not per
   MAC. Zero-padding in the packers means the kernel has no edge branches in its hot loop; only the final store
   is clipped to `mr x nr`.

## Code
```cpp
#include <algorithm>
#include <cassert>
#include <chrono>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <limits>
#include <random>
#include <vector>

// All matrices row-major. A: MxK, B: KxN, C: MxN (int32).

// 1) Naive ijk: inner loop walks B down a column -> stride-N access, one cache line per MAC.
void gemm_naive(const int8_t* A, const int8_t* B, int32_t* C, int M, int N, int K) {
    for (int i = 0; i < M; ++i)
        for (int j = 0; j < N; ++j) {
            int32_t acc = 0;
            for (int k = 0; k < K; ++k) acc += int32_t(A[i * K + k]) * B[k * N + j];
            C[i * N + j] = acc;
        }
}

// 2) ikj: inner loop streams a row of B and a row of C contiguously (vectorizable axpy).
void gemm_ikj(const int8_t* A, const int8_t* B, int32_t* C, int M, int N, int K) {
    std::fill(C, C + std::size_t(M) * N, 0);
    for (int i = 0; i < M; ++i)
        for (int k = 0; k < K; ++k) {
            const int32_t a = A[i * K + k];
            const int8_t* b = B + std::size_t(k) * N;
            int32_t* c = C + std::size_t(i) * N;
            for (int j = 0; j < N; ++j) c[j] += a * b[j];
        }
}

// 3) Blocked + packed + 4x4 register micro-kernel (GotoBLAS/BLIS structure).
constexpr int MR = 4, NR = 4;     // micro-tile held in 16 int32 accumulators
constexpr int KC = 128;           // depth of a packed panel
constexpr int MC = 32;            // rows of A packed per block   (MC*KC = 4 KB)
constexpr int NC = 128;           // cols of B packed per panel   (KC*NC = 16 KB)
static_assert(MC % MR == 0 && NC % NR == 0);

struct GemmWorkspace {            // caller-owned, static on an MCU (no heap)
    alignas(16) int8_t a[MC * KC];
    alignas(16) int8_t b[KC * NC];
};

// Pack B[kc x nc] into NR-wide micro-panels: for each panel, for each k, NR consecutive bytes.
// Zero-pads the ragged right edge so the micro-kernel never branches.
static void pack_B(const int8_t* B, int ldb, int kc, int nc, int8_t* Bp) {
    for (int j0 = 0; j0 < nc; j0 += NR)
        for (int k = 0; k < kc; ++k)
            for (int j = 0; j < NR; ++j)
                *Bp++ = (j0 + j < nc) ? B[k * ldb + j0 + j] : int8_t(0);
}

// Pack A[mc x kc] into MR-tall micro-panels: for each panel, for each k, MR consecutive bytes.
static void pack_A(const int8_t* A, int lda, int mc, int kc, int8_t* Ap) {
    for (int i0 = 0; i0 < mc; i0 += MR)
        for (int k = 0; k < kc; ++k)
            for (int i = 0; i < MR; ++i)
                *Ap++ = (i0 + i < mc) ? A[(i0 + i) * lda + k] : int8_t(0);
}

// C[mr x nr] += Ap(MR x kc) * Bp(kc x NR). Per k: load 4 A + 4 B bytes, do 16 MACs.
// This outer-product loop is exactly what SDOT/SMMLA/VMLADAV kernels vectorize.
static void micro_4x4(int kc, const int8_t* a, const int8_t* b, int32_t* C, int ldc, int mr, int nr) {
    int32_t acc[MR][NR] = {};
    for (int k = 0; k < kc; ++k, a += MR, b += NR)
        for (int i = 0; i < MR; ++i)
            for (int j = 0; j < NR; ++j) acc[i][j] += int32_t(a[i]) * b[j];
    for (int i = 0; i < mr; ++i)
        for (int j = 0; j < nr; ++j) C[i * ldc + j] += acc[i][j];
}

void gemm_tiled(const int8_t* A, const int8_t* B, int32_t* C, int M, int N, int K, GemmWorkspace& ws) {
    std::fill(C, C + std::size_t(M) * N, 0);
    for (int jc = 0; jc < N; jc += NC) {
        const int nc = std::min(NC, N - jc);
        for (int pc = 0; pc < K; pc += KC) {
            const int kc = std::min(KC, K - pc);
            pack_B(B + std::size_t(pc) * N + jc, N, kc, nc, ws.b);   // reused by all M rows
            for (int ic = 0; ic < M; ic += MC) {
                const int mc = std::min(MC, M - ic);
                pack_A(A + std::size_t(ic) * K + pc, K, mc, kc, ws.a);  // reused by all nc cols
                for (int jr = 0; jr < nc; jr += NR)
                    for (int ir = 0; ir < mc; ir += MR)
                        micro_4x4(kc, ws.a + ir * kc, ws.b + jr * kc,
                                  C + std::size_t(ic + ir) * N + jc + jr, N,
                                  std::min(MR, mc - ir), std::min(NR, nc - jr));
            }
        }
    }
}

// Worst-case |a*b| is (-128)*(-128) = 16384 = 2^14, so K <= 2^31/2^14 - 1 = 131071 is always safe.
constexpr long long kMaxSafeK = std::numeric_limits<int32_t>::max() / (128LL * 128);
static_assert(kMaxSafeK == 131071);

static bool run_case(int M, int N, int K, std::mt19937& rng, bool extreme, GemmWorkspace& ws) {
    std::uniform_int_distribution<int> d(-128, 127);
    std::vector<int8_t> A(std::size_t(M) * K), B(std::size_t(K) * N);
    for (auto& v : A) v = extreme ? int8_t(-128) : int8_t(d(rng));
    for (auto& v : B) v = extreme ? int8_t(-128) : int8_t(d(rng));
    std::vector<int32_t> C0(std::size_t(M) * N), C1(C0.size(), -1), C2(C0.size(), -1);
    gemm_naive(A.data(), B.data(), C0.data(), M, N, K);
    gemm_ikj(A.data(), B.data(), C1.data(), M, N, K);
    gemm_tiled(A.data(), B.data(), C2.data(), M, N, K, ws);
    if (extreme) assert(C0[0] == 16384 * K);
    return C0 == C1 && C0 == C2;
}

template <typename F>
static double time_ms(F&& f) {
    auto t0 = std::chrono::steady_clock::now();
    f();
    return std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count();
}

int main() {
    static GemmWorkspace ws;   // 20 KB, static like it would be on the target
    std::mt19937 rng(42);
    const int shapes[][3] = {{1, 1, 1}, {4, 4, 4}, {5, 7, 3}, {3, 1, 9}, {37, 53, 29},
                             {64, 64, 300}, {130, 131, 257}, {33, 129, 128}};
    for (auto& s : shapes) assert(run_case(s[0], s[1], s[2], rng, false, ws));
    assert(run_case(9, 6, 2000, rng, true, ws));   // all -128: max-magnitude products

    // Timing (informational only; build with -O2 and no sanitizers for meaningful numbers).
    const int M = 256, N = 256, K = 256;
    std::uniform_int_distribution<int> d(-128, 127);
    std::vector<int8_t> A(M * K), B(K * N);
    for (auto& v : A) v = int8_t(d(rng));
    for (auto& v : B) v = int8_t(d(rng));
    std::vector<int32_t> C0(M * N), C1(M * N), C2(M * N);
    const double macs = double(M) * N * K;
    double t0 = time_ms([&] { gemm_naive(A.data(), B.data(), C0.data(), M, N, K); });
    double t1 = time_ms([&] { gemm_ikj(A.data(), B.data(), C1.data(), M, N, K); });
    double t2 = time_ms([&] { gemm_tiled(A.data(), B.data(), C2.data(), M, N, K, ws); });
    assert(C0 == C1 && C0 == C2);
    std::printf("%dx%dx%d  naive %.2f ms (%.0f MMAC/s)  ikj %.2f ms (%.0f)  tiled %.2f ms (%.0f)\n",
                M, N, K, t0, macs / t0 / 1e3, t1, macs / t1 / 1e3, t2, macs / t2 / 1e3);
    std::puts("c08 ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined c08.cpp`. For timings use `-O3`, no sanitizers.

Sample output (x86 Xeon 2.1 GHz, g++ 13 `-O3`, one run - illustrative only):
```
256x256x256  naive 16.44 ms (1020 MMAC/s)  ikj 1.98 ms (8473)  tiled 2.32 ms (7217)
```
Honest reading: on a desktop with 4 MB L2 the whole problem fits in cache and the compiler auto-vectorizes `ikj`
with wide AVX, so the plain-C++ 4x4 kernel only ties it. The tiled structure wins when (a) the micro-kernel is
hand-vectorized (SDOT/Helium) and sized to the register file, and (b) operands do not fit in the fast memory -
exactly the MCU case, where "cache" is 256 KB-2 MB of SRAM/TCM and weights live in flash. Measure, do not assume.

## Complexity & bytes moved
- **Compute:** `M*N*K` MACs for every variant (256^3 = 16.8 M). **Minimum traffic:** `MK + KN + 4MN` bytes
  (64 KB + 64 KB + 256 KB). Ideal arithmetic intensity ~ 43 MAC/byte - GEMM is compute-bound if you let it be.
- **Naive ijk:** `B` is re-read `M` times with stride `N`. Out of cache that is up to one 64 B line per MAC:
  effective intensity well below 1 MAC/byte -> memory-bound.
- **ikj:** `B` re-read `M` times sequentially (`M*K*N` bytes streamed) and each C row re-read/written `K` times:
  ~5 bytes of traffic per MAC from L1/L2, fine only while `B` and a C row stay cached.
- **Blocked:** `B` is read from main memory once per `ic` block instead of per row: traffic ~ `KN * ceil(M/MC)`;
  A ~ `MK * ceil(N/NC)`; C ~ `4MN * ceil(K/KC)` read+write. The micro-kernel's L1/register intensity is
  `MR*NR / (MR+NR)` = 16/8 = **2 MAC per byte loaded**; 8x8 would give 4, which is why real kernels use the
  largest tile the register file holds (Cortex-A: 32 x 128-bit NEON registers -> 8x12 or 16x4 int32 tiles).
- **Roofline:** attainable MAC/s = `min(peak MAC/s, bandwidth * intensity)`. Estimate for a Cortex-M55 at 400 MHz with
  Helium (~8 int8 MAC/cycle -> ~3.2 GMAC/s peak) reading weights from XIP flash at ~200 MB/s: a FC layer (GEMV,
  `M = 1`, intensity ~1 MAC/weight byte) tops out near 0.2 GMAC/s - flash-bound. A conv layer via GEMM with
  `M` = thousands of pixels reuses each weight thousands of times and can approach compute peak.
- **Choosing tile sizes:** keep one B micro-panel (`KC*NR`) plus one A micro-panel (`MR*KC`) in L1 (for KC=128:
  1 KB total, trivially), the packed A block `MC*KC` in L1/L2 (4 KB), and the B panel `KC*NC` in L2 or SRAM
  (16 KB). On a cacheless MCU the same rule becomes "what fits in DTCM": e.g. 64 KB DTCM -> double-buffer two
  16 KB B panels (DMA the next from flash while computing the current) plus the A block and a C tile.
- **Workspace:** 20 KB here, compile-time constant.

## Why int32 can overflow for huge K
- Worst product is `(-128) * (-128) = 16384 = 2^14`, so `|acc| <= K * 2^14`. Safe iff `K * 2^14 <= 2^31 - 1`,
  i.e. **K <= 131071** (the `static_assert` above).
- With TFLite-style symmetric weights in [-127, 127]: `K * 127 * 128 <= 2^31 - 1` -> K <= 132104. Same order.
- With asymmetric activations computed as `(a - zp)` in [-255, 255] times weights in [-127, 127]: 32385 per term ->
  K <= 66311. Still fine for any realistic layer (K = 3*3*512 = 4608 is large).
- **int16 activations x int8 weights** (the 16x8 scheme): 32768 * 127 per term -> K <= 516. That is why 16x8
  kernels use **int64** accumulators/bias. Bias (int32) added on top also eats headroom.
- Alternative if you must: accumulate in int32 over chunks of K and spill to int64 between chunks.

## Mapping the micro-kernel to real hardware
- **NEON SDOT (Armv8.2 dotprod):** `SDOT v.4S, a.16B, b.4B[lane]` does 4 int32 lanes x 4-way int8 dot = 16 MACs per
  instruction. Packing changes to k-groups of 4 (`[k/4][MR][4]`), and the 4x4 outer product becomes a handful of
  SDOTs with the A panel broadcast by lane. `SMMLA` (i8mm) goes further: a 2x8 by 8x2 block -> 2x2 int32 in one
  instruction (32 MACs).
- **Helium (M-profile MVE):** `VMLADAVA.S8 Rda, Qn, Qm` multiplies 16 int8 pairs and accumulates into a *scalar*
  int32 - the dot-product form, so both operands want to be contiguous along K. CMSIS-NN therefore stores weights
  as N x K ("mat_mult_nt_t": B transposed) and computes a few rows x columns at a time with scalar accumulators.
  Same idea as our kernel: a register tile, reuse of each loaded vector across several outputs.
- **Cortex-M4/M7 (DSP ext, no MVE):** CMSIS-NN widens int8 pairs to int16 (`SXTB16`) and uses `SMLAD` (2 MACs per
  instruction) in a 2x2 output-tile kernel - a register-blocked micro-kernel with MR = NR = 2.
- **NPU (Ethos-U55/U65):** the hardware is a fixed MAC array (32-256 MAC/cycle); the compiler (Vela) does the
  blocking, packs/compresses weights offline, and streams them via DMA - the "pack B once offline" step made physical.

## Pitfalls
- `int8_t * int8_t` promotes to `int` - fine, but storing into `int16_t` before summing overflows at -128*-128.
- Forgetting to zero `C` before `+=` accumulation across `KC` slices (or zero-init once, then add per slice).
- Packing reads past the matrix edge without zero padding -> garbage in edge tiles; ASan catches the read.
- Tile sizes not multiples of MR/NR -> micro-kernel writes outside its tile; `static_assert` the relationship.
- `M*N` as `int` overflows for big matrices; index with `size_t` for the offsets.
- Timing a debug/sanitizer build, or letting the compiler delete unused results - always check the output.

## Follow-ups a senior interviewer asks
- **Zero points?** With activation zp `za` and weight zp 0: `sum (a - za) * b = sum a*b - za * colsum(B)`.
  `colsum(B)` is computed once at pack time (weights are constant) and folded into the bias, so the hot loop stays
  a pure int8 dot product. Nonzero weight zp adds a `zb * rowsum(A)` term per row - one reason weights are symmetric.
- **Fusing the epilogue?** Requantize (per-channel multiplier/shift, add output zp, clamp for ReLU) while the int32
  tile is still in registers; writing int32 C to memory and reading it back costs 8 bytes per output.
- **GEMV (M = 1, batch 1 inference on MCU)?** No reuse of B, intensity ~1 MAC/byte: bound by weight bandwidth. Wins
  come from keeping weights in faster memory, weight compression, or batching several requests/time steps.
- **Why pack at all?** Converts strided access to sequential, guarantees alignment for vector loads, removes edge
  branches, and on MCUs lets DMA bring a contiguous panel into TCM. For constant weights the pack is done offline.
- **Parallelize across cores?** Split the `jc` or `ic` loop; each thread owns its A pack and a slice of C - no
  write sharing. Avoid splitting K (would need a reduction of int32 partial sums).
