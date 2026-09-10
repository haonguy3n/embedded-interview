# C07. Circular Queue with Selectable Overflow Policies

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

Related: [622. Design Circular Queue](../tier3-systems-memory/0622-design-circular-queue.md) ·
[D05. Ring buffer drill](../drills/d05-ring-buffer.md) · [D08. SPSC lock-free queue](../drills/d08-spsc-lockfree-queue.md)

## Task
Build a fixed-capacity ring buffer template whose behavior on a full queue is chosen at compile time:

- **DropNewest** - reject the incoming item (sensor sample queue where history matters, e.g. an event log).
- **OverwriteOldest** - evict the oldest item so the queue always holds the most recent `N` (audio/camera frames:
  stale data is worthless to inference).
- **Block** - the producer waits up to a timeout for space (thread-to-thread pipelines where loss is unacceptable).

Every overflow outcome must be counted so the device can report it in telemetry ("we dropped 3% of frames").

## Clarifying questions to ask first
- Who is the producer: an ISR, a DMA callback, or a thread? (An ISR can never block and must not take a mutex.)
- One producer and one consumer, or many? (SPSC admits a lock-free design; MPMC here gets a mutex.)
- What is `T`: a small POD, or a large frame? (Large frames: queue pointers/indices into a buffer pool, not copies.)
- Is capacity known at compile time? Power of two allowed?
- On shutdown, should blocked producers/consumers be woken? (Yes - need `close()`.)
- Do counters need to be read atomically as a set, or is an approximate snapshot OK?

## Constraints / assumptions
- Capacity `N` is a template parameter; storage is inline `std::array` - no heap, placement-friendly in a static.
- `T` is copyable and default-constructible (see Pitfalls for the uninitialized-storage variant).
- Thread contexts only; the mutex protects everything (stats included) so the invariant
  `pushed == popped + overwritten + size()` holds in every snapshot.
- Policy is a template parameter, so `if constexpr` removes the unused branches: a DropNewest queue contains
  no condition-variable wait code at all.

## Approach
- **head + count** representation instead of head/tail: all `N` slots are usable and full vs empty is unambiguous.
  Write index is `wrap(head + count)`.
- `wrap()` uses a mask when `N` is a power of two, else a single compare-and-subtract (since `head + count < 2N`) -
  never a runtime `%` on the hot path.
- **OverwriteOldest** advances `head` (drops the oldest) then writes normally.
- **Block** uses `condition_variable::wait_for` with a predicate (handles spurious wakeups). Notifies happen after
  unlocking, so the woken thread does not immediately block on the mutex.
- `close()` sets a flag and `notify_all`s both condition variables; waits include `closed_` in their predicates.
- `PushResult` tells the caller exactly what happened, and `QueueStats` accumulates it, including a high-water mark
  which is what you use to size `N` from field data.

## Code
```cpp
#include <array>
#include <cassert>
#include <chrono>
#include <condition_variable>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <mutex>
#include <optional>
#include <thread>

enum class Overflow { DropNewest, OverwriteOldest, Block };
enum class PushResult { Ok, DroppedNewest, OverwroteOldest, TimedOut, Closed };

// Telemetry: invariant pushed == popped + overwritten + size() at all times.
struct QueueStats {
    std::uint64_t pushed = 0;          // items accepted into the queue
    std::uint64_t popped = 0;
    std::uint64_t dropped_newest = 0;  // DropNewest: incoming item rejected
    std::uint64_t overwritten = 0;     // OverwriteOldest: oldest item destroyed
    std::uint64_t blocked = 0;         // Block: producer found queue full and waited
    std::uint64_t timeouts = 0;        // Block: gave up after timeout
    std::size_t high_water = 0;        // max occupancy ever observed
};

template <typename T, std::size_t N, Overflow P>
class RingQueue {
    static_assert(N > 0, "capacity must be positive");

public:
    using Timeout = std::chrono::microseconds;

    // timeout is only meaningful for Overflow::Block (0 = try once).
    PushResult push(const T& v, Timeout timeout = Timeout{0}) {
        std::unique_lock lk(m_);
        if (closed_) return PushResult::Closed;
        PushResult r = PushResult::Ok;
        if (count_ == N) {
            if constexpr (P == Overflow::DropNewest) {
                ++st_.dropped_newest;
                return PushResult::DroppedNewest;
            } else if constexpr (P == Overflow::OverwriteOldest) {
                head_ = wrap(head_ + 1);  // discard oldest; newest data wins
                --count_;
                ++st_.overwritten;
                r = PushResult::OverwroteOldest;
            } else {
                ++st_.blocked;
                // Predicate form handles spurious wakeups and re-checks after wakeup.
                if (!not_full_.wait_for(lk, timeout, [&] { return count_ < N || closed_; })) {
                    ++st_.timeouts;
                    return PushResult::TimedOut;
                }
                if (closed_) return PushResult::Closed;
            }
        }
        buf_[wrap(head_ + count_)] = v;
        ++count_;
        ++st_.pushed;
        if (count_ > st_.high_water) st_.high_water = count_;
        lk.unlock();                // notify outside the lock: woken thread doesn't block on m_
        not_empty_.notify_one();
        return r;
    }

    std::optional<T> try_pop() { return pop_for(Timeout{0}); }

    // Returns nullopt on timeout, or when closed and drained.
    std::optional<T> pop_for(Timeout timeout) {
        std::unique_lock lk(m_);
        if (!not_empty_.wait_for(lk, timeout, [&] { return count_ > 0 || closed_; }))
            return std::nullopt;
        if (count_ == 0) return std::nullopt;  // closed and empty
        T v = buf_[head_];
        head_ = wrap(head_ + 1);
        --count_;
        ++st_.popped;
        lk.unlock();
        if constexpr (P == Overflow::Block) not_full_.notify_one();
        return v;
    }

    // Wakes every waiter; later pushes fail, pops drain what remains.
    void close() {
        { std::lock_guard lk(m_); closed_ = true; }
        not_full_.notify_all();
        not_empty_.notify_all();
    }

    std::size_t size() const { std::lock_guard lk(m_); return count_; }
    QueueStats stats() const { std::lock_guard lk(m_); return st_; }  // consistent snapshot
    static constexpr std::size_t capacity() { return N; }

private:
    // Power-of-two N compiles to a mask; otherwise one compare (head_ + count_ < 2N).
    static constexpr std::size_t wrap(std::size_t i) {
        if constexpr ((N & (N - 1)) == 0) return i & (N - 1);
        else return i >= N ? i - N : i;
    }

    std::array<T, N> buf_{};
    std::size_t head_ = 0;   // index of oldest element
    std::size_t count_ = 0;  // occupancy (disambiguates full vs empty, all N slots usable)
    bool closed_ = false;
    QueueStats st_{};
    mutable std::mutex m_;
    std::condition_variable not_empty_, not_full_;
};

template <typename Q>
static void check_invariant(const Q& q) {
    QueueStats s = q.stats();
    assert(s.pushed == s.popped + s.overwritten + q.size());
}

int main() {
    using namespace std::chrono;

    {   // DropNewest: newest items rejected, oldest preserved.
        RingQueue<int, 4, Overflow::DropNewest> q;
        for (int i = 0; i < 4; ++i) assert(q.push(i) == PushResult::Ok);
        assert(q.push(4) == PushResult::DroppedNewest);
        assert(q.push(5) == PushResult::DroppedNewest);
        check_invariant(q);
        for (int i = 0; i < 4; ++i) assert(*q.try_pop() == i);
        assert(!q.try_pop());
        QueueStats s = q.stats();
        assert(s.pushed == 4 && s.popped == 4 && s.dropped_newest == 2 && s.high_water == 4);
        // Wrap-around after draining (non-power-of-two capacity path tested below).
        for (int i = 10; i < 13; ++i) assert(q.push(i) == PushResult::Ok);
        for (int i = 10; i < 13; ++i) assert(*q.try_pop() == i);
    }
    {   // OverwriteOldest, N=3 (non power of two): keeps the latest 3.
        RingQueue<int, 3, Overflow::OverwriteOldest> q;
        for (int i = 0; i < 3; ++i) assert(q.push(i) == PushResult::Ok);
        assert(q.push(3) == PushResult::OverwroteOldest);
        assert(q.push(4) == PushResult::OverwroteOldest);
        assert(q.push(5) == PushResult::OverwroteOldest);
        assert(q.push(6) == PushResult::OverwroteOldest);
        check_invariant(q);
        assert(*q.try_pop() == 4);
        assert(q.push(7) == PushResult::Ok);  // one free slot now
        assert(*q.try_pop() == 5 && *q.try_pop() == 6 && *q.try_pop() == 7);
        assert(!q.try_pop());
        QueueStats s = q.stats();
        assert(s.pushed == 8 && s.overwritten == 4 && s.popped == 4 && s.dropped_newest == 0);
        check_invariant(q);
    }
    {   // Capacity 1 edge case.
        RingQueue<int, 1, Overflow::OverwriteOldest> q;
        assert(q.push(1) == PushResult::Ok);
        assert(q.push(2) == PushResult::OverwroteOldest);
        assert(*q.try_pop() == 2 && !q.try_pop());
    }
    {   // Block, single thread: full queue times out after roughly the timeout.
        RingQueue<int, 2, Overflow::Block> q;
        assert(q.push(1) == PushResult::Ok && q.push(2) == PushResult::Ok);
        auto t0 = steady_clock::now();
        assert(q.push(3, milliseconds(5)) == PushResult::TimedOut);
        assert(steady_clock::now() - t0 >= milliseconds(5));
        assert(q.push(3) == PushResult::TimedOut);  // zero timeout = try once
        QueueStats s = q.stats();
        assert(s.blocked == 2 && s.timeouts == 2 && s.pushed == 2);
        assert(*q.try_pop() == 1 && q.push(3) == PushResult::Ok);  // space frees up
    }
    {   // Block, producer/consumer threads: lossless, in order, producer really blocks.
        RingQueue<std::uint32_t, 8, Overflow::Block> q;
        constexpr std::uint32_t kItems = 20000;
        std::thread prod([&] {
            for (std::uint32_t i = 0; i < kItems; ++i)
                assert(q.push(i, seconds(5)) == PushResult::Ok);
        });
        std::uint32_t expect = 0;
        while (expect < kItems) {
            auto v = q.pop_for(seconds(5));
            assert(v && *v == expect);
            ++expect;
        }
        prod.join();
        QueueStats s = q.stats();
        assert(s.pushed == kItems && s.popped == kItems && s.timeouts == 0);
        assert(s.high_water <= 8);
        check_invariant(q);
    }
    {   // close() wakes a producer blocked on a full queue and a consumer on an empty one.
        RingQueue<int, 1, Overflow::Block> full;
        assert(full.push(1) == PushResult::Ok);
        std::thread t([&] { assert(full.push(2, seconds(10)) == PushResult::Closed); });
        std::this_thread::sleep_for(milliseconds(10));
        full.close();
        t.join();
        assert(*full.try_pop() == 1);   // drains remaining item after close
        assert(!full.try_pop());

        RingQueue<int, 4, Overflow::Block> empty;
        std::thread c([&] { assert(!empty.pop_for(seconds(10))); });
        std::this_thread::sleep_for(milliseconds(10));
        empty.close();
        c.join();
    }
    std::puts("c07 ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined c07.cpp -pthread` and again with
`-fsanitize=thread` (no asan).

## Complexity & bytes moved
- push / pop: O(1). Each moves `sizeof(T)` bytes once (copy in, copy out) plus a few words of index/stat updates.
- Memory: `N * sizeof(T)` + ~2 words of indices + 56 bytes of stats + mutex + 2 condvars (on a Linux box ~40+48+48
  bytes; on an RTOS a mutex + two semaphores/event flags).
- Lock cost: one uncontended lock/unlock per operation (~20-50 ns on a desktop, an SVC or critical section on an RTOS).
  For 16 kHz audio pushed in 256-sample blocks that is ~60 ops/s - irrelevant. For per-sample pushes it is not, which
  is why you batch into blocks.

## Pitfalls
- **Blocking in an ISR.** The Block policy (and any mutex) is illegal in interrupt context. ISR producers use
  DropNewest or OverwriteOldest on a lock-free SPSC queue (D08), and count drops with a plain counter owned by the ISR.
- **OverwriteOldest with a concurrent consumer mid-read.** Here it is safe because pop copies under the lock. In a
  lock-free SPSC variant the producer cannot move `head` (consumer-owned) - overwrite needs a different scheme
  (sequence numbers per slot, or the consumer detects lapping via free-running counters).
- **`wait_for` without predicate** returns on spurious wakeups; and `wait_for` returning false only means the
  predicate was still false at timeout - re-check the state, as the predicate form does.
- **Full vs empty ambiguity** with plain head/tail wastes one slot or needs a flag; head+count or free-running counters
  (D08) avoid it.
- **`std::array<T, N>` default-constructs N elements.** For non-default-constructible or expensive `T`, use
  `alignas(T) std::byte storage[N * sizeof(T)]` with placement-new and explicit destruction on pop/overwrite.
- **Counters wrapping.** 32-bit counters at 1 kHz wrap in ~50 days - uptime of an always-on device. Use 64-bit, or
  report deltas and let the backend accumulate.
- **Stats read without the lock** can show `popped > pushed` momentarily; take a snapshot under the same lock
  (or use seqlock/atomics and accept approximate values).
- **Assert with side effects** - `assert(q.push(x) == Ok)` disappears under `NDEBUG`. Fine in tests, fatal in product code.

## Follow-ups a senior interviewer asks
- **Why a policy template parameter instead of a runtime enum?** Zero cost: dead branches (and the condvars' code
  paths) are removed, and the type documents the contract - `RingQueue<Frame, 4, OverwriteOldest>` tells a reviewer
  what happens under overload. Runtime enum is better if the policy must change via config/OTA; cost is one
  predictable branch.
- **Which policy for camera frames feeding a 15 fps model?** OverwriteOldest with small `N` (2-3). Inference should
  always see the freshest frame; queuing old frames only adds latency. The `overwritten` counter tells you the model
  is too slow for the sensor rate.
- **Which policy for a keyword-spotting audio stream?** Not Overwrite in the middle of a stream - gaps corrupt
  features. Size the buffer so the consumer never falls behind (worst-case inference time / block period + margin),
  use DropNewest in the ISR, and treat any `dropped_newest > 0` as an error to log and resynchronize.
- **Priority inversion with Block?** A high-priority producer waiting on a low-priority consumer that gets preempted by a
  medium task. Use RTOS mutexes with priority inheritance, or avoid blocking across priorities entirely.
- **How do you pick `N`?** From the high-water mark under worst-case load in HIL tests, plus margin: roughly
  `N >= producer_rate * worst_consumer_stall`. Ship telemetry for `high_water` to validate in the field.
- **Make it lock-free?** SPSC with DropNewest: yes, acquire/release on two indices (D08). OverwriteOldest lock-free
  needs per-slot sequence numbers (Vyukov-style) or the consumer tolerating torn reads with a validation counter.
  Block fundamentally needs an OS wait primitive, though the fast path can stay lock-free with a futex/semaphore
  only on the empty/full edges.
- **Large `T` (a 96x96 frame)?** Do not copy through the queue. Keep a pool of frame buffers and pass indices or
  pointers; the ring then moves 1-4 bytes per item and the DMA writes directly into pooled buffers (zero copy).
- **What should `close()` guarantee?** Producers fail fast with `Closed`; consumers drain remaining items, then get
  `nullopt`. That gives clean shutdown on model reload/OTA without a deadlocked thread.
