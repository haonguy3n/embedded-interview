# D14. Ping-Pong Double Buffering with DMA (Tiled Convolution)

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
A feature map or weight tensor is too big for fast on-chip SRAM; it lives in external SDRAM, QSPI flash or a slow
memory region. Process it in tiles through two small SRAM buffers: while the CPU computes tile `i` from one buffer,
the DMA engine fills the other with tile `i + 1`. Handle the convolution **halo** (neighbouring tiles overlap by
`KH - 1` input rows), keep the synchronization correct, and prove the tiled output equals the untiled reference.

## Constraints / assumptions
- Valid 2-D convolution, int8 input and weights, int32 accumulators, row-major `H x W` input, `KH x KW` kernel.
  1-D FIR is the special case `W = KW = 1` (in the tests).
- Tiles are bands of `R` output rows. A band needs `R + KH - 1` contiguous input rows, so each tile is a single
  linear DMA transfer (for column tiles you would use a 2-D/strided DMA descriptor).
- One DMA channel, one transfer in flight. The "DMA" is simulated by a worker thread doing burst-sized `memcpy`s;
  completion is an atomic flag set with `release` (the transfer-complete ISR) and polled with `acquire`.
- Deterministic: results don't depend on timing because every data dependency goes through the flag.

## Approach
```
input rows in DRAM:  0 ........................................ H-1
tile 0  needs rows   [0 ........ R+KH-2]
tile 1  needs rows              [R ........ 2R+KH-2]          <- overlap of KH-1 rows = the halo
tile 2  needs rows                         [2R ....... 3R+KH-2]
SRAM:   buf[0] = ping, buf[1] = pong, each (R+KH-1) * W bytes
```
Pipeline (one DMA channel):
```
        | prologue | iter 0            | iter 1            | iter 2            |
DMA     | load T0  | load T1 -> pong   | load T2 -> ping   | load T3 -> pong   | ...
        |  -> ping |                   |                   |                   |
CPU     |   wait   | compute T0 (ping) | compute T1 (pong) | compute T2 (ping) | ...
```
Per-iteration state machine for tile `t` (buffer `b = t & 1`):
```
 WAIT_DMA(t) --flag set--> INVALIDATE(buf b) --> ISSUE_DMA(t+1 -> buf !b) --> COMPUTE(buf b) --> t+1
```
- **Order matters.** `issue(t+1)` targets `buf[!b]`, which held tile `t - 1` - safe only because `compute(t-1)`
  already finished. It is issued *before* `compute(t)` so the transfer overlaps the math.
- **Synchronization.** `busy.store(false, release)` after the last byte lands; `busy.load(acquire)` in `wait()`.
  That pair is what makes the tile's bytes visible to the CPU (on real hardware: DMA completion + cache invalidate +
  a `DSB` in the ISR path). The code also asserts the invariant "never compute on the active DMA target".
- **Halo.** Re-loading the `KH - 1` shared rows costs `(tiles - 1) * (KH - 1) * W` extra bytes (the test checks
  the exact count). The alternative is to `memmove` the last `KH - 1` rows of the current buffer to the head of the
  next one and DMA only `R` new rows - less bus traffic, but it serializes a CPU copy and complicates the ping-pong
  (a ring of rows, or three buffers, is the clean form of that).
- **Speedup.** Per tile, time goes from `load + compute` to `max(load, compute)` (after the prologue). Choose `R`
  so the transfer time is <= compute time and both buffers fit in the SRAM budget.

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d14.cpp && ./a.out
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=thread d14.cpp && ./a.out
#include <algorithm>
#include <atomic>
#include <cassert>
#include <condition_variable>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <mutex>
#include <thread>
#include <vector>

// ---------------------------------------------------------------- simulated DMA engine
// One channel. start() posts a job to a worker thread (the "hardware"); completion is an
// atomic flag set with release, like the transfer-complete ISR setting a flag.
class Dma {
public:
    Dma() : worker_([this] { run(); }) {}
    ~Dma() {
        { std::lock_guard lk(m_); quit_ = true; }
        cv_.notify_one();
        worker_.join();
    }
    void start(void* dst, const void* src, std::size_t n) {
        assert(!busy_.load(std::memory_order_acquire));     // one transfer in flight per channel
        {
            std::lock_guard lk(m_);
            dst_ = static_cast<std::uint8_t*>(dst); src_ = static_cast<const std::uint8_t*>(src); n_ = n;
            busy_.store(true, std::memory_order_relaxed);
            pending_ = true;
        }
        cv_.notify_one();
    }
    void wait() const {                                     // real code: WFI / RTOS notification
        while (busy_.load(std::memory_order_acquire)) std::this_thread::yield();
    }
    bool busy() const { return busy_.load(std::memory_order_acquire); }
    const void* active_dst() const { std::lock_guard lk(m_); return busy() ? dst_ : nullptr; }
    std::size_t bytes_moved() const { return moved_; }      // read only after wait()

private:
    void run() {
        for (;;) {
            std::unique_lock lk(m_);
            cv_.wait(lk, [&] { return pending_ || quit_; });
            if (quit_) return;
            pending_ = false;
            std::uint8_t* d = dst_; const std::uint8_t* s = src_; std::size_t n = n_;
            lk.unlock();
            for (std::size_t off = 0; off < n; off += 64) {   // burst-by-burst, slow on purpose
                std::memcpy(d + off, s + off, std::min<std::size_t>(64, n - off));
                std::this_thread::yield();
            }
            moved_ += n;
            busy_.store(false, std::memory_order_release);  // "TC interrupt": data visible to waiter
        }
    }
    mutable std::mutex m_;
    std::condition_variable cv_;
    std::uint8_t* dst_ = nullptr;
    const std::uint8_t* src_ = nullptr;
    std::size_t n_ = 0, moved_ = 0;
    bool pending_ = false, quit_ = false;
    std::atomic<bool> busy_{false};
    std::thread worker_;                                    // last: starts after members exist
};

// Cache maintenance hooks: no-ops on the host, SCB_*DCache_by_Addr on a Cortex-M7.
inline void dcache_invalidate(const void*, std::size_t) {}   // before CPU reads a DMA-written buffer
inline void dcache_clean(const void*, std::size_t) {}        // before DMA reads a CPU-written buffer

// ---------------------------------------------------------------- the kernel
struct Shape { int H, W, KH, KW; };   // valid 2-D convolution, int8 in/weights, int32 out

// Computes output rows [0, rows) from `in` (rows + KH - 1 input rows, row stride W).
void conv_rows(const std::int8_t* in, const std::int8_t* w, std::int32_t* out, int rows, const Shape& s) {
    const int OW = s.W - s.KW + 1;
    for (int r = 0; r < rows; ++r)
        for (int c = 0; c < OW; ++c) {
            std::int32_t acc = 0;
            for (int i = 0; i < s.KH; ++i)
                for (int j = 0; j < s.KW; ++j) acc += in[(r + i) * s.W + c + j] * w[i * s.KW + j];
            out[r * OW + c] = acc;
        }
}

// Ping-pong tiled version: `big_in` lives in "DRAM/flash"; only 2 bands of (R + KH - 1) rows
// live in "SRAM" (`scratch`, caller-provided, size 2 * band_bytes). R = output rows per tile.
std::size_t conv_pingpong(const std::int8_t* big_in, const std::int8_t* w, std::int32_t* out, const Shape& s,
                          int R, std::int8_t* scratch, Dma& dma) {
    const int OH = s.H - s.KH + 1, OW = s.W - s.KW + 1;
    const std::size_t band_bytes = std::size_t(R + s.KH - 1) * s.W;
    std::int8_t* buf[2] = {scratch, scratch + band_bytes};
    const int tiles = (OH + R - 1) / R;
    auto rows_of = [&](int t) { return std::min(R, OH - t * R); };
    auto issue = [&](int t) {           // tile t needs input rows [t*R, t*R + rows + KH - 1): the halo
        const std::size_t n = std::size_t(rows_of(t) + s.KH - 1) * s.W;
        dma.start(buf[t & 1], big_in + std::size_t(t) * R * s.W, n);
    };

    issue(0);                                          // prologue: fill ping
    for (int t = 0; t < tiles; ++t) {
        dma.wait();                                    // tile t has landed in buf[t & 1]
        dcache_invalidate(buf[t & 1], band_bytes);
        if (t + 1 < tiles) issue(t + 1);               // pong <- next tile; its old data (tile t-1) is consumed
        assert(dma.active_dst() != buf[t & 1]);        // invariant: never compute on the DMA target
        conv_rows(buf[t & 1], w, out + std::size_t(t) * R * OW, rows_of(t), s);
    }
    return dma.bytes_moved();
}

// ---------------------------------------------------------------- tests
int main() {
    struct Case { Shape s; int R; };
    const Case cases[] = {
        {{64, 48, 3, 3}, 8},     // R divides OH? OH = 62 -> last tile has 6 rows
        {{40, 33, 5, 5}, 7},     // odd sizes, bigger halo
        {{16, 16, 3, 3}, 32},    // R >= OH: single tile
        {{10, 20, 1, 1}, 3},     // 1x1 kernel: no halo at all
        {{200, 1, 7, 1}, 16},    // 1-D FIR along H (W = 1, KW = 1)
        {{9, 12, 9, 3}, 1},      // one output row, one-row tiles
    };
    Dma dma;
    std::size_t prev_moved = 0;
    for (const auto& [s, R] : cases) {
        std::vector<std::int8_t> in(std::size_t(s.H) * s.W), w(std::size_t(s.KH) * s.KW);
        std::uint32_t seed = static_cast<std::uint32_t>(s.H * 131 + s.W);
        for (auto& v : in) { seed = seed * 1664525u + 1013904223u; v = std::int8_t(seed >> 24); }
        for (auto& v : w) { seed = seed * 1664525u + 1013904223u; v = std::int8_t(seed >> 24); }
        const int OH = s.H - s.KH + 1, OW = s.W - s.KW + 1;

        std::vector<std::int32_t> ref(std::size_t(OH) * OW), got(ref.size(), 0x5A5A5A5A);
        conv_rows(in.data(), w.data(), ref.data(), OH, s);           // untiled reference

        std::vector<std::int8_t> sram(2 * std::size_t(R + s.KH - 1) * s.W);
        const std::size_t moved = conv_pingpong(in.data(), w.data(), got.data(), s, R, sram.data(), dma);
        assert(got == ref);

        // bytes moved = input + halo re-reads: (tiles - 1) * (KH - 1) extra rows
        const int tiles = (OH + R - 1) / R;
        assert(moved - prev_moved == (std::size_t(s.H) + std::size_t(tiles - 1) * (s.KH - 1)) * s.W);
        prev_moved = moved;
    }
    std::puts("ok");
}
```

## Complexity & bytes moved
- Compute: `OH * OW * KH * KW` MACs, unchanged by tiling.
- DMA bytes: `(H + (tiles - 1)(KH - 1)) * W`, i.e. an overhead factor of `(R + KH - 1) / R` - for a 3x3 conv and
  `R = 8`, 25% more reads than a single pass; `R = 32` gives 6%.
- SRAM: `2 * (R + KH - 1) * W` bytes. Example: `W = 320` int8 rows, `KH = 3`, `R = 16` ->
  `2 * 18 * 320 = 11,520 B`, a typical DTCM-friendly budget. Outputs here go straight to the large buffer; in a full design a second ping-pong pair
  streams outputs back out by DMA too (so 4 buffers, or 3 with a rotating scheme).

## Cache maintenance (Cortex-M7 and other cached cores)
DMA masters on most MCUs are not coherent with the CPU's D-cache:
- **DMA writes SRAM, CPU reads (our input tiles):** *invalidate* the buffer's lines after the transfer completes
  (`SCB_InvalidateDCache_by_Addr`) - otherwise the CPU reads stale cached bytes. Invalidating *before* starting the
  DMA as well protects against a dirty line being evicted on top of fresh DMA data.
- **CPU writes, DMA reads (outputs / TX):** *clean* (write back) the lines before starting the DMA
  (`SCB_CleanDCache_by_Addr`), or the DMA sends stale memory.
- Buffers must be **32-byte aligned and a multiple of 32 bytes** (the M7 line size): invalidating a line that
  shares bytes with another variable silently discards that variable's pending writes.
- Alternatives: place buffers in DTCM (never cached; reachable by DMA through the M7's AHBS port, but check the bus
  matrix - on STM32H7 only MDMA reaches it) or in an MPU region configured non-cacheable. Simpler, and for
  streaming data the cache rarely helps anyway.
- The hooks `dcache_invalidate` / `dcache_clean` in the code mark exactly where those calls go.

## Pitfalls
- Issuing `load(t+1)` into the buffer still being computed (off-by-one in `t & 1`): passes tests on a fast
  synchronous copy, corrupts data on real DMA. The assert on `active_dst()` catches it.
- A plain `bool` completion flag: the compiler can hoist the load out of the wait loop (infinite loop) or
  reorder buffer reads before it. Use `std::atomic` (or `volatile` flag + barrier on bare metal, see
  [D15](./d15-mmio-register-access.md)).
- Last tile shorter than `R`: size the transfer from the actual row count, or you read past the input.
- Forgetting the halo (loading only `R` rows per tile): the last `KH - 1` output rows of every tile are wrong -
  exactly the rows the "tiled == untiled" test catches.
- Starting a new DMA on a busy channel (overwrites the descriptor on real hardware); `start()` asserts it.

## Interview angle / follow-ups
- *How do you pick the tile size?* Largest `R` that fits the SRAM budget with both buffers (and outputs), then check
  `t_dma(R) <= t_compute(R)`; if DMA-bound, tiling cannot help - reduce bytes (int8 instead of int16, better reuse).
- *Why not triple buffering?* Use three when load, compute and store all need to overlap, or when DMA completion
  jitter is large; two suffice when the output goes elsewhere.
- *Weights too?* Same technique streams weights from QSPI flash layer by layer while activations stay in SRAM;
  XIP (execute-in-place) memory-mapped reads are simpler but stall the CPU on every cache miss.
- *NPUs?* Ethos-U and similar run exactly this pattern in their command stream (DMA "block" loads with halos
  computed by the compiler, e.g. Vela); knowing it explains the compiler's SRAM/"arena" requirements.
- *How to test on target?* Fill buffers with a canary, toggle a GPIO around compute and DMA to see overlap on a
  logic analyzer, and compare with the host reference bit-for-bit.
