# 622. Design Circular Queue

**Difficulty:** Medium · **Pattern:** Ring buffer · **Link:** [LeetCode 622](https://leetcode.com/problems/design-circular-queue/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Implement a bounded FIFO of capacity `k` on a fixed array that wraps around. `enQueue` and `deQueue` return
false when full or empty. `Front` and `Rear` return -1 when empty. Example (k=3): enqueue 1, 2, 3 succeed,
enqueue 4 fails, `Rear()` gives 3. After one dequeue, enqueue 4 succeeds and `Rear()` gives 4.

## Key insight
- Store `head` (oldest element) and `count`. The write slot is `(head + count) % k`, and `Rear` is at
  `(head + count - 1) % k`.
- The core ring-buffer problem: if you keep only `head` and `tail` in `[0, k)`, then `head == tail` means both
  empty and full. You need one extra bit of information, and every design is a different way of storing it
  (see the table below).
- On a device: choose N as a power of two, replace `%` with `& (N-1)`, and let the indices run freely without
  ever reducing them. Then `size = head - tail` and the full/empty ambiguity goes away.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <vector>

class MyCircularQueue {
public:
    explicit MyCircularQueue(int k) : buf_(static_cast<std::size_t>(k)) {}

    bool enQueue(int value) {
        if (isFull()) return false;
        buf_[(head_ + count_) % buf_.size()] = value;   // tail slot derived from head + count
        ++count_;
        return true;
    }

    bool deQueue() {
        if (isEmpty()) return false;
        head_ = (head_ + 1) % buf_.size();
        --count_;
        return true;
    }

    int Front() { return isEmpty() ? -1 : buf_[head_]; }
    int Rear() { return isEmpty() ? -1 : buf_[(head_ + count_ - 1) % buf_.size()]; }
    bool isEmpty() { return count_ == 0; }
    bool isFull() { return count_ == buf_.size(); }

private:
    std::vector<int> buf_;
    std::size_t head_ = 0;    // index of the oldest element
    std::size_t count_ = 0;   // disambiguates full vs empty (head == tail in both)
};
```

## Embedded variant
This is the ring buffer used for UART RX, audio frames, sensor samples, and the SPSC queue between the
DMA-ISR and the inference thread.
```cpp
#include <array>
#include <cstddef>
#include <cstdint>
#include <limits>
#include <type_traits>

// Fixed-capacity ring buffer: no heap, power-of-two N, mask instead of modulo,
// free-running indices. head_ counts writes, tail_ counts reads; neither is
// ever reduced mod N. size = head_ - tail_ in unsigned arithmetic, which stays
// correct across wrap-around because 2^bits is a multiple of N.
// Idx is a template parameter only so the test can force wrap-around with uint8_t.
template <typename T, std::size_t N, typename Idx = std::size_t>
class RingBuffer {
    static_assert(std::is_unsigned_v<Idx>, "indices must wrap (unsigned)");
    static_assert(N >= 2 && (N & (N - 1)) == 0, "N must be a power of two");
    static_assert(N <= std::numeric_limits<Idx>::max() / 2 + 1, "size must fit in Idx");
    static constexpr Idx kMask = static_cast<Idx>(N - 1);

public:
    bool push(const T& v) noexcept {
        if (full()) return false;
        buf_[head_ & kMask] = v;
        ++head_;                           // unsigned wrap is well-defined
        return true;
    }
    bool pop(T& out) noexcept {
        if (empty()) return false;
        out = buf_[tail_ & kMask];
        ++tail_;
        return true;
    }
    // Preconditions: !empty().
    const T& front() const noexcept { return buf_[tail_ & kMask]; }
    const T& back() const noexcept { return buf_[static_cast<Idx>(head_ - 1) & kMask]; }

    std::size_t size() const noexcept { return static_cast<Idx>(head_ - tail_); }
    bool empty() const noexcept { return head_ == tail_; }
    bool full() const noexcept { return size() == N; }
    static constexpr std::size_t capacity() noexcept { return N; }

private:
    std::array<T, N> buf_{};
    Idx head_ = 0;   // next write position (producer-owned)
    Idx tail_ = 0;   // next read position (consumer-owned)
};
```

### Full/empty disambiguation: the options
| Scheme | Full test | Empty test | Cost | SPSC lock-free? |
|---|---|---|---|---|
| `head` + `count` (LeetCode above) | `count == N` | `count == 0` | 1 extra word | No: both sides write `count` (needs atomic RMW) |
| Waste one slot | `(head+1)%N == tail` | `head == tail` | usable capacity N-1 | Yes: each index has a single writer |
| Separate `full` flag | `full` | `!full && head == tail` | 1 flag, extra branches | No: flag written by both sides |
| **Free-running indices** (variant) | `head - tail == N` | `head == tail` | none, but N must be 2^k (or reduce indices mod 2N) | **Yes**: each index single-writer, all N slots usable |

Why power of two for free-running: the index wraps at 2^bits. `idx & mask` stays continuous across that wrap
only if N divides 2^bits. With a non-power-of-two N you can keep indices in `[0, 2N)` and use
`size = (head - tail + 2N) % 2N`, which costs a compare/subtract per op.

## Complexity
- All ops O(1) worst case. Space: exactly N slots plus two indices (no wasted slot).
- `& mask` is one cycle. `%` by a runtime `k` is a hardware divide (20-40+ cycles on Cortex-M, and some cores
  have no divider at all). Memory access is sequential with wrap, so it's prefetch- and DMA-friendly.
- `sizeof(RingBuffer<int8_t, 64, uint8_t>) == 66`: the metadata costs 2 bytes.

## Pitfalls
- `Rear` with `head + count - 1` when `count == 0` underflows. Guard it with `isEmpty()` first.
- Capacity 0 in LeetCode (not allowed by constraints) would make `% 0` a division by zero.
- Free-running with a non-power-of-two N silently corrupts data at the 2^bits wrap. That's why it's a
  `static_assert`, not a comment.
- Using a signed index type: signed overflow is UB. Indices must be unsigned.
- Narrow `Idx` (uint8_t): `head_ - tail_` promotes to `int` and can be negative, so cast back to `Idx`
  before comparing (the `static_cast<Idx>` in `size()`).
- `std::array<T, N>` inside the object: a large N belongs in static storage, not on a 4 KB task stack.

## Interview angle (senior)
- **"Make it SPSC lock-free."** Make `head_` and `tail_` `std::atomic<Idx>`. The producer writes the slot, then
  `head_.store(h+1, release)`. The consumer does `head_.load(acquire)` before reading the slot, then
  `tail_.store(t+1, release)`, and the producer loads `tail_` with acquire to test for full. Each index has
  exactly one writer, so no CAS is needed. Put `head_` and `tail_` on separate cache lines
  (`alignas(64)`) to avoid false sharing on multicore. On a single-core MCU with an ISR as producer, you still
  need at least a compiler barrier (the atomics give you that).
- **"Why not keep a count?"** Both producer and consumer would modify it, which needs an atomic RMW or a
  critical section. Free-running indices avoid that.
- **"DMA writes into it."** Use circular DMA into the buffer, read the hardware write pointer (NDTR on STM32)
  as `head`, and handle half-transfer/transfer-complete interrupts. Pay attention to cache maintenance
  (invalidate before reading) on Cortex-M7.
- **"Batch reads?"** Expose a contiguous span `[tail, min(head, end))` so the consumer can `memcpy` a frame or
  run a kernel directly on it. A wrapped read is at most two spans. Some designs mirror the buffer with the MMU
  (double-mapped pages) so every read is contiguous.
- **"Overflow policy?"** Drop newest (return false), overwrite oldest (advance `tail`, which is fine for
  audio or sensor "latest window" buffers but no longer SPSC-safe), or apply back-pressure. State the policy.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <deque>
#include <random>

int main() {
    // LeetCode example, k = 3.
    MyCircularQueue q(3);
    assert(q.enQueue(1) && q.enQueue(2) && q.enQueue(3));
    assert(!q.enQueue(4));
    assert(q.Rear() == 3 && q.isFull());
    assert(q.deQueue() && q.enQueue(4));
    assert(q.Rear() == 4 && q.Front() == 2);

    MyCircularQueue one(1);                       // capacity 1 edge case
    assert(one.Front() == -1 && one.Rear() == -1 && !one.deQueue());
    assert(one.enQueue(9) && one.isFull() && one.Front() == 9 && one.Rear() == 9);

    // Random cross-check. uint8_t indices wrap every 256 ops, so 100k ops
    // exercise the free-running wrap hundreds of times.
    std::mt19937 rng(7);
    MyCircularQueue lc(8);
    RingBuffer<int, 8, std::uint8_t> rb8;
    RingBuffer<int, 8> rb;
    std::deque<int> ref;
    for (int i = 0; i < 100000; ++i) {
        int v = static_cast<int>(rng() % 1000);
        if (rng() % 2) {
            bool ok = ref.size() < 8;
            if (ok) ref.push_back(v);
            assert(lc.enQueue(v) == ok && rb8.push(v) == ok && rb.push(v) == ok);
        } else {
            int a = -1, b = -1;
            bool ok = !ref.empty();
            assert(lc.deQueue() == ok && rb8.pop(a) == ok && rb.pop(b) == ok);
            if (ok) {
                assert(a == ref.front() && b == ref.front());
                ref.pop_front();
            }
        }
        assert(rb8.size() == ref.size() && rb.size() == ref.size());
        assert(rb8.full() == (ref.size() == 8) && lc.isFull() == (ref.size() == 8));
        if (!ref.empty()) {
            assert(rb8.front() == ref.front() && rb8.back() == ref.back());
            assert(lc.Front() == ref.front() && lc.Rear() == ref.back());
        }
    }
    static_assert(sizeof(RingBuffer<std::int8_t, 64, std::uint8_t>) == 66);
    puts("ok");
}
```
