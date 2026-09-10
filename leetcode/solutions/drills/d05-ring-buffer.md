# D05. Fixed-capacity ring buffer (no heap)

**Type:** Custom drill (no LeetCode equivalent) · **Pattern:** Circular FIFO / power-of-two masking

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Write `template <typename T, size_t N> class RingBuffer` with `push`, `pop`, `size`, `full`, `empty`: a FIFO of
at most `N` elements, stored inline, never allocating. Typical use: audio/IMU samples from an ISR or DMA callback
feeding a windowed inference loop. Example: push 0..7 into `RingBuffer<int, 8>`; the 9th push fails; pops
return 0..7 in order.

## Constraints / assumptions
- `N` is a power of two (`static_assert`), so `index % N` becomes `index & (N - 1)` - one AND, no divide
  (Cortex-M0 has no hardware divider at all).
- No dynamic allocation, no exceptions: `push` / `pop` return `bool`.
- Single-threaded here. For one producer (ISR) and one consumer (main loop) without locks, see
  [D08 SPSC lock-free queue](./d08-spsc-lockfree-queue.md) - same indices, plus atomics and memory ordering.

## Approach
- **Free-running indices.** `head_` (writes) and `tail_` (reads) only ever increment; they are never reduced
  mod N. Slot = `index & mask`, `size = head_ - tail_`, `empty = (head_ == tail_)`, `full = (size == N)`.
- **Why wraparound is safe:** `size_t` arithmetic is modulo 2^w. When `head_` overflows from `SIZE_MAX` to 0,
  `head_ - tail_` is still the true count (e.g. `2 - (SIZE_MAX - 3) == 6` mod 2^64), and because `N` divides
  2^w the slot sequence `index & mask` continues seamlessly across the overflow. The test starts the indices at
  `SIZE_MAX - 3` to prove it. (With a non-power-of-two N, `index % N` would jump at the overflow - another reason
  for the `static_assert`.)
- **No wasted slot.** The classic "wrapped indices in [0, N)" design cannot tell full from empty when
  `head == tail`, so it sacrifices one slot or keeps a separate count. Free-running indices get all N slots.
- **Storage.** `T buf_[N]{}` is simplest but requires a default-constructible `T` and constructs N objects up
  front. `RingBufferRaw` uses `alignas(T) std::byte[N * sizeof(T)]`, placement-new on push, explicit destructor
  call on pop, `std::launder` to access the object; only live elements exist, and the destructor drains.

## Code
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <deque>
#include <new>
#include <optional>
#include <random>
#include <utility>

// Fixed-capacity FIFO, no heap. head_/tail_ are free-running counters: they are never wrapped
// to [0, N); the slot is (index & (N-1)). size() = head_ - tail_ is correct even after head_
// overflows SIZE_MAX, because unsigned arithmetic is mod 2^w (w = bits of size_t) and N divides 2^w.
template <typename T, std::size_t N>
class RingBuffer {
    static_assert(N > 0 && (N & (N - 1)) == 0, "N must be a power of two (mask instead of modulo)");
public:
    RingBuffer() = default;
    explicit RingBuffer(std::size_t start) : head_(start), tail_(start) {}  // test hook: wraparound

    bool push(const T& v) {
        if (full()) return false;
        buf_[head_ & kMask] = v;
        ++head_;
        return true;
    }
    bool pop(T& out) {
        if (empty()) return false;
        out = std::move(buf_[tail_ & kMask]);
        ++tail_;
        return true;
    }
    std::size_t size() const { return head_ - tail_; }
    bool empty() const { return head_ == tail_; }
    bool full() const { return size() == N; }        // all N slots usable - no "wasted slot"
    static constexpr std::size_t capacity() { return N; }

private:
    static constexpr std::size_t kMask = N - 1;
    T buf_[N]{};                  // requires default-constructible T; N objects constructed up front
    std::size_t head_ = 0;        // next write
    std::size_t tail_ = 0;        // next read
};

// Variant for non-default-constructible / expensive T: raw aligned bytes, objects constructed
// with placement new on push and destroyed on pop. Only live elements exist.
template <typename T, std::size_t N>
class RingBufferRaw {
    static_assert(N > 0 && (N & (N - 1)) == 0, "N must be a power of two");
public:
    RingBufferRaw() = default;
    RingBufferRaw(const RingBufferRaw&) = delete;             // keep it simple: no copy/move
    RingBufferRaw& operator=(const RingBufferRaw&) = delete;
    ~RingBufferRaw() { while (pop()) {} }

    template <class... Args> bool emplace(Args&&... args) {
        if (full()) return false;
        ::new (addr(head_)) T(std::forward<Args>(args)...);
        ++head_;
        return true;
    }
    std::optional<T> pop() {
        if (empty()) return std::nullopt;
        T* p = std::launder(static_cast<T*>(addr(tail_)));  // object created by placement new
        std::optional<T> v(std::move(*p));
        p->~T();
        ++tail_;
        return v;
    }
    std::size_t size() const { return head_ - tail_; }
    bool empty() const { return head_ == tail_; }
    bool full() const { return size() == N; }

private:
    void* addr(std::size_t i) { return storage_ + (i & (N - 1)) * sizeof(T); }
    alignas(T) std::byte storage_[N * sizeof(T)];
    std::size_t head_ = 0, tail_ = 0;
};

// ---------------------------------------------------------------- tests
struct Tracked {              // not default-constructible; counts live objects
    static inline int live = 0;
    int v;
    explicit Tracked(int x) : v(x) { ++live; }
    Tracked(const Tracked& o) : v(o.v) { ++live; }
    Tracked(Tracked&& o) noexcept : v(o.v) { ++live; }
    ~Tracked() { --live; }
};

template <class RB> void model_test(RB& rb, std::uint64_t seed) {
    std::deque<int> ref;
    std::mt19937_64 rng(seed);
    for (int step = 0; step < 200'000; ++step) {
        if (rng() % 2) {
            bool ok = rb.push(step);
            assert(ok == (ref.size() < rb.capacity()));
            if (ok) ref.push_back(step);
        } else {
            int out = -1;
            bool ok = rb.pop(out);
            assert(ok == !ref.empty());
            if (ok) { assert(out == ref.front()); ref.pop_front(); }
        }
        assert(rb.size() == ref.size() && rb.empty() == ref.empty());
        assert(rb.full() == (ref.size() == rb.capacity()));
    }
}

int main() {
    RingBuffer<int, 8> a;
    int x;
    assert(a.empty() && !a.pop(x));
    for (int i = 0; i < 8; ++i) assert(a.push(i));
    assert(a.full() && !a.push(99) && a.size() == 8);
    for (int i = 0; i < 8; ++i) { assert(a.pop(x) && x == i); }
    assert(a.empty());
    model_test(a, 1);

    // Indices start 3 below SIZE_MAX so head_ overflows to 0 mid-test; FIFO must be unaffected.
    RingBuffer<int, 8> w(SIZE_MAX - 3);
    for (int i = 0; i < 8; ++i) assert(w.push(i));
    assert(w.full() && w.size() == 8);
    for (int i = 0; i < 8; ++i) { assert(w.pop(x) && x == i); }
    model_test(w, 2);

    {
        RingBufferRaw<Tracked, 4> r;          // Tracked has no default ctor: raw array would not compile
        assert(Tracked::live == 0);           // no objects until pushed
        for (int i = 0; i < 4; ++i) assert(r.emplace(i));
        assert(!r.emplace(9) && Tracked::live == 4);
        auto v = r.pop();
        assert(v && v->v == 0 && Tracked::live == 4);   // 3 in buffer + the optional
        assert(r.emplace(4));
        for (int i = 1; i <= 3; ++i) assert(r.pop()->v == i);
    }                                         // destructor destroys the remaining element
    assert(Tracked::live == 0);
    std::puts("ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d05.cpp` - fill/drain, 200k random ops
against `std::deque` (twice, once across the index overflow), and live-object accounting for the raw variant.

## Complexity & bytes moved
O(1) push/pop: one AND, one store/load, one increment. Memory: `N * sizeof(T) + 2 * sizeof(size_t)`, no
per-element overhead. For DSP windows, choose N as a power of two >= window + hop so the consumer can read a
full window while the producer keeps writing.

## Pitfalls
- `index % N` with a runtime or non-power-of-two N: a divide per op, and wrong across index overflow.
- Wrapping the indices yourself (`head = (head + 1) & mask`) and then testing `head == tail` for both full and
  empty - ambiguous.
- `std::aligned_storage` is deprecated in C++23; use `alignas(T) std::byte[]`.
- Reading a placement-new'ed object through the `reinterpret_cast`ed buffer pointer without `std::launder` is
  technically UB; forgetting to destroy elements left in the raw buffer leaks resources held by `T`.
- Returning `T&` from `pop` / `front` into a slot the producer may overwrite (dangling once concurrent).
- Using `int` indices: signed overflow is UB; the trick relies on unsigned wraparound.

## Interview angle / follow-ups
- *Make it ISR-safe.* SPSC: producer writes only `head_`, consumer only `tail_`; make them `std::atomic<size_t>`,
  publish with release, read the other side with acquire; pad them to separate cache lines on multi-core
  ([D08](./d08-spsc-lockfree-queue.md)). On a single-core MCU, `volatile` is not enough - you need ordering.
- *Overwrite-oldest mode* (for sensor history): when full, advance `tail_` too - but that makes the producer
  write `tail_`, breaking SPSC; common fix is a sequence counter or let the consumer detect overrun.
- *Batch / DMA friendly*: expose contiguous spans (`[tail & mask, min(N, ...))`) so a DMA or memcpy can copy two
  segments instead of element-by-element.
- *Why not `std::queue`?* `std::deque` allocates in chunks; nondeterministic timing and heap use are off-limits
  in an ISR or a certified build.
