# D08. SPSC Lock-Free Ring Buffer

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Implement a bounded single-producer / single-consumer queue with no locks. The producer is an ISR or DMA-complete
callback pushing sensor frames or audio blocks; the consumer is the inference task draining them. `try_push` and
`try_pop` must be wait-free (bounded steps, never block), which is what an ISR requires.

## Constraints / assumptions
- Exactly one producer context and one consumer context. Two producers (two ISRs at different priorities) breaks it.
- Fixed capacity `N`, power of two, storage inline (no heap). `T` trivially copyable.
- `std::atomic<size_t>` must be lock-free (it is on every Cortex-M/A; `static_assert` it).
- Failure is reported (`false`) rather than blocking: the ISR decides whether to drop or count an overrun.

## Approach
- **Free-running indices.** `tail` counts pushes, `head` counts pops; both only increase and wrap naturally at
  `SIZE_MAX + 1`, which is a multiple of `N`. `tail - head` is the fill level even across wrap, so all `N` slots are
  usable (no "one empty slot" trick). Slot index = `i & (N - 1)`, a single AND instead of a divide.
- **Ownership.** Only the producer writes `tail`, only the consumer writes `head`. Each side reads its own index
  `relaxed` (nobody else changes it) and the other side's index with `acquire`.
- **Memory ordering, one line each:**
  - (B) producer `tail.store(release)`: the payload write to `buf[t]` cannot become visible after the new tail.
  - (C) consumer `tail.load(acquire)`: pairs with (B); once it sees `t + 1` it is guaranteed to see the payload.
  - (D) consumer `head.store(release)`: the read of `buf[h]` is finished before the slot is handed back.
  - (A) producer `head.load(acquire)`: pairs with (D); the producer cannot overwrite a slot the consumer is still reading.
  - Using `seq_cst` is correct but adds a full fence (`DMB` / `MFENCE`) per op for nothing.
- **Cached opposite index.** The producer keeps a private `head_cache_` and only reloads the shared `head` when the
  queue *looks* full; symmetric for the consumer. In steady state each op touches only its own cache line, so the
  lines stop ping-ponging between cores. This is the main throughput win on multicore (often 2-5x).
- **False sharing.** `tail_` (+ producer cache), `head_` (+ consumer cache), and the buffer each get
  `alignas(64)`. `std::hardware_destructive_interference_size` is the portable name, but GCC warns it can differ
  between `-mtune` targets (an ABI hazard in headers), so shipping code usually hard-codes the target's line size.
  On a cacheless Cortex-M0/M4 the padding is wasted RAM - drop it there.

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d08.cpp && ./a.out
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=thread d08.cpp && ./a.out
#include <atomic>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <thread>
#include <type_traits>

// 64 is right for Cortex-A / x86. std::hardware_destructive_interference_size exists
// (<new>) but GCC warns it is ABI-unstable (-Winterference-size), so pin it explicitly.
inline constexpr std::size_t kCacheLine = 64;

// Single-producer / single-consumer ring. Indices are free-running counters
// (never wrapped), so full = (tail - head == N) and empty = (tail == head); no slot wasted.
template <typename T, std::size_t N>
class SpscQueue {
    static_assert(N >= 2 && (N & (N - 1)) == 0, "capacity must be a power of two");
    static_assert(std::is_trivially_copyable_v<T>, "keep ISR-side copies trivial");
    static_assert(std::atomic<std::size_t>::is_always_lock_free);
    static constexpr std::size_t kMask = N - 1;

public:
    // Producer side only (ISR / DMA-complete callback / producer thread).
    bool try_push(const T& v) noexcept {
        const std::size_t t = tail_.load(std::memory_order_relaxed);  // we own tail
        if (t - head_cache_ == N) {                                   // looks full: refresh
            head_cache_ = head_.load(std::memory_order_acquire);      // (A) see consumer's frees
            if (t - head_cache_ == N) return false;
        }
        buf_[t & kMask] = v;                                  // write payload first...
        tail_.store(t + 1, std::memory_order_release);        // (B) ...then publish it
        return true;
    }

    // Consumer side only (task / consumer thread).
    bool try_pop(T& out) noexcept {
        const std::size_t h = head_.load(std::memory_order_relaxed);  // we own head
        if (h == tail_cache_) {                                       // looks empty: refresh
            tail_cache_ = tail_.load(std::memory_order_acquire);      // (C) pairs with (B)
            if (h == tail_cache_) return false;
        }
        out = buf_[h & kMask];                                // read payload first...
        head_.store(h + 1, std::memory_order_release);        // (D) ...then free the slot
        return true;
    }

    // Approximate from either side (a snapshot; may be stale immediately).
    std::size_t size_approx() const noexcept {
        return tail_.load(std::memory_order_acquire) - head_.load(std::memory_order_acquire);
    }
    static constexpr std::size_t capacity() noexcept { return N; }

private:
    // Each group lives on its own cache line: producer-written, consumer-written, payload.
    alignas(kCacheLine) std::atomic<std::size_t> tail_{0};  // written by producer
    std::size_t head_cache_{0};                             // producer-private copy of head
    alignas(kCacheLine) std::atomic<std::size_t> head_{0};  // written by consumer
    std::size_t tail_cache_{0};                             // consumer-private copy of tail
    alignas(kCacheLine) T buf_[N];
};

// ---------------------------------------------------------------- tests
static void single_thread_edges() {
    SpscQueue<std::uint32_t, 4> q;
    std::uint32_t v = 0;
    assert(!q.try_pop(v));                              // empty
    for (std::uint32_t i = 0; i < 4; ++i) assert(q.try_push(i));
    assert(!q.try_push(99));                            // full: all N slots usable
    assert(q.size_approx() == 4);
    for (std::uint32_t i = 0; i < 4; ++i) { assert(q.try_pop(v)); assert(v == i); }
    assert(!q.try_pop(v));
    // wrap the index many times
    for (std::uint32_t i = 0; i < 1000; ++i) {
        assert(q.try_push(i)); assert(q.try_push(i + 1));
        assert(q.try_pop(v) && v == i); assert(q.try_pop(v) && v == i + 1);
    }
}

struct Sample { std::uint32_t seq; std::uint32_t check; };  // check = ~seq detects torn reads

static void two_threads(std::uint32_t count) {
    static SpscQueue<Sample, 1024> q;  // static: 8 KiB+ payload off the stack
    std::thread producer([&] {
        for (std::uint32_t i = 0; i < count;) {
            if (q.try_push(Sample{i, ~i})) ++i;
            else std::this_thread::yield();
        }
    });
    std::uint32_t expect = 0;
    Sample s{};
    while (expect < count) {
        if (q.try_pop(s)) {
            assert(s.seq == expect && s.check == ~expect);  // in order, no loss, no tearing
            ++expect;
        } else {
            std::this_thread::yield();
        }
    }
    producer.join();
    assert(!q.try_pop(s));
}

int main() {
    single_thread_edges();
    two_threads(2'000'000);
    std::puts("ok");
}
```

## Complexity & bytes moved
- O(1) per op, wait-free on both sides. Memory: `N * sizeof(T)` + 3 cache lines of padding (192 B on A-class; drop
  the padding on an MCU without D-cache and it is `N * sizeof(T) + 16` B).
- Steady state per op: one payload copy + one relaxed load + one release store on the own line. The opposite line
  is pulled only when the cached index says full/empty.

## Single-core MCU (Cortex-M, ISR producer)
- There is no cache coherence problem, but there is still a **compiler** reordering problem: without ordering the
  compiler may sink the `buf[t] = v` store below the `tail` store, or hoist the task's `tail` read out of its loop.
  `std::atomic` with acquire/release is exactly a compiler barrier here; on ARMv7-M GCC compiles a relaxed load to a plain
  `LDR`, an acquire load to `LDR; DMB` and a release store to `DMB; STR`. The `DMB` is not strictly needed between
  an ISR and a task on one core (exception entry/exit orders the CPU's own accesses); relaxed atomics plus
  `std::atomic_signal_fence` give a compiler-only barrier if you must shave those cycles.
- **`volatile` is insufficient**: it orders volatile accesses against each other, but not against the ordinary
  write to `buf`, and it gives no atomicity or happens-before. Making the buffer volatile too "works" but
  pessimises every access and is still not a data-race-free program by the standard.
- **Disabling interrupts** (`__disable_irq` / PRIMASK) around a push/pop is the classic alternative. It is simpler
  and fine for MPMC, but adds interrupt latency jitter and does not work with a second core or a DMA engine. SPSC
  lock-free needs no critical section at all.
- 32-bit Cortex-M: `size_t` is 32 bits, naturally aligned `LDR/STR` are single-copy atomic, so no `LDREX/STREX`.
  A 64-bit index would not be lock-free on M4 - check `is_always_lock_free`.

## Multicore with caches (A-class, M7 + M4 dual-core, host)
- Acquire/release now emits real barriers (`LDAR/STLR` on AArch64, `DMB ISH` on ARMv7). Coherence handles data
  movement; ordering is still yours.
- If the producer is a **DMA engine** (not a CPU), it is not coherent on most MCUs: the CPU must invalidate the
  D-cache over the filled buffer before reading it (see [D14](./d14-ping-pong-double-buffer.md)), and the index
  update comes from the DMA-complete ISR, not the DMA itself.
- Cross-core queues between asymmetric cores (e.g. STM32H7 M7/M4) put the ring in shared non-cacheable SRAM or use
  the hardware semaphore/mailbox for notification.

## Pitfalls
- Non-power-of-two `N` with free-running indices breaks at wrap (`SIZE_MAX + 1` is not a multiple of `N`).
- Comparing `t - head == N` with signed types, or storing wrapped indices and then needing a spare slot.
- Two producers: both read the same `tail`, both write the same slot. SPSC means *one* of each - document it.
- Calling `size_approx()` and then acting on it - it is stale the moment it returns.
- Large `T` copied in an ISR: keep `T` small (a pointer/index to a DMA buffer, not the whole frame).
- Trusting a stress test on x86: TSO hardware hides most acquire/release mistakes at runtime, so "it passed" says
  little about ARM. TSan helps because it checks the C++ happens-before model (it flags a `relaxed` where `acquire`
  was needed), but only on paths that executed. Reason about the orderings first, then test.

## Interview angle / follow-ups
- *Why not `seq_cst`?* SPSC has exactly two synchronisation edges (B->C, D->A); acquire/release covers both, and
  `seq_cst` store costs a full fence. Senior answer: name the pairs.
- *Where is the linearisation point?* The `tail` store for push, the `head` store for pop.
- *How would you make it block?* Keep the lock-free fast path and add notification: RTOS task notification / semaphore
  given from the ISR when the queue goes non-empty, or `std::atomic::wait/notify` on hosts.
- *Zero-copy variant?* Expose `acquire_write_slot()` / `commit()` so DMA writes straight into the ring, then the
  consumer gets a span; that is how audio/camera pipelines avoid the copy.
- *MPMC?* Needs per-slot sequence numbers (Vyukov bounded queue) or CAS on indices; much harder, rarely needed on MCUs.
- Testing: 2 threads, 2M sequenced items with a `~seq` checksum to catch torn/reordered payloads, under both
  ASan/UBSan and TSan (`-fsanitize=thread`, separately).
