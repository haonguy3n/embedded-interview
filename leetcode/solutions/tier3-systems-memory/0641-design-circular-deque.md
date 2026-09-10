# 641. Design Circular Deque

**Difficulty:** Medium · **Pattern:** Ring buffer (both ends) · **Link:** [LeetCode 641](https://leetcode.com/problems/design-circular-deque/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Implement a double-ended queue with fixed capacity `k` on a wrapping array. You can insert and delete at both
ends (returning false when full or empty) and peek either end (returning -1 when empty). Example (k=3):
insertLast 1, insertLast 2, insertFront 3 all succeed, insertFront 4 fails, and `getRear()` gives 2.

## Key insight
- Same state as the [circular queue](0622-design-circular-queue.md): `head` plus `count`. The back slot is
  derived from them as `(head + count - 1) % k`.
- `insertFront` moves `head` back one slot. Computing `(head + k - 1) % k` avoids an unsigned
  `0 - 1`.
- `deleteLast` is just `--count`, since nothing needs to move.
- With power-of-two N and free-running indices, the deque is just two counters `front_` and `back_`, with
  live data in `[front_, back_)`. Pushing to the front decrements `front_`, and wrapping below zero is fine.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <vector>

class MyCircularDeque {
public:
    explicit MyCircularDeque(int k) : buf_(static_cast<std::size_t>(k)) {}

    bool insertFront(int value) {
        if (isFull()) return false;
        head_ = (head_ + buf_.size() - 1) % buf_.size();   // step back without going negative
        buf_[head_] = value;
        ++count_;
        return true;
    }
    bool insertLast(int value) {
        if (isFull()) return false;
        buf_[(head_ + count_) % buf_.size()] = value;
        ++count_;
        return true;
    }
    bool deleteFront() {
        if (isEmpty()) return false;
        head_ = (head_ + 1) % buf_.size();
        --count_;
        return true;
    }
    bool deleteLast() {
        if (isEmpty()) return false;
        --count_;                                           // the back is implied by head + count
        return true;
    }
    int getFront() { return isEmpty() ? -1 : buf_[head_]; }
    int getRear() { return isEmpty() ? -1 : buf_[(head_ + count_ - 1) % buf_.size()]; }
    bool isEmpty() { return count_ == 0; }
    bool isFull() { return count_ == buf_.size(); }

private:
    std::vector<int> buf_;
    std::size_t head_ = 0;    // index of the front element
    std::size_t count_ = 0;
};
```

## Embedded variant
```cpp
#include <array>
#include <cstddef>
#include <cstdint>
#include <limits>
#include <type_traits>

// Fixed-capacity deque on a power-of-two ring with free-running indices.
// Live elements occupy logical positions [front_, back_). push_front simply
// decrements front_; unsigned wrap "below zero" is harmless because only
// (index & mask) and the difference back_ - front_ are ever used.
template <typename T, std::size_t N, typename Idx = std::size_t>
class RingDeque {
    static_assert(std::is_unsigned_v<Idx>);
    static_assert(N >= 2 && (N & (N - 1)) == 0, "N must be a power of two");
    static_assert(N <= std::numeric_limits<Idx>::max() / 2 + 1);
    static constexpr Idx kMask = static_cast<Idx>(N - 1);

public:
    bool push_back(const T& v) noexcept {
        if (full()) return false;
        buf_[back_ & kMask] = v;
        ++back_;
        return true;
    }
    bool push_front(const T& v) noexcept {
        if (full()) return false;
        --front_;
        buf_[front_ & kMask] = v;
        return true;
    }
    bool pop_back() noexcept {
        if (empty()) return false;
        --back_;
        return true;
    }
    bool pop_front() noexcept {
        if (empty()) return false;
        ++front_;
        return true;
    }
    // Preconditions: !empty() for front/back; i < size() for operator[].
    const T& front() const noexcept { return buf_[front_ & kMask]; }
    const T& back() const noexcept { return buf_[static_cast<Idx>(back_ - 1) & kMask]; }
    const T& operator[](std::size_t i) const noexcept {
        return buf_[static_cast<Idx>(front_ + i) & kMask];
    }
    std::size_t size() const noexcept { return static_cast<Idx>(back_ - front_); }
    bool empty() const noexcept { return front_ == back_; }
    bool full() const noexcept { return size() == N; }

private:
    std::array<T, N> buf_{};
    Idx front_ = 0;
    Idx back_ = 0;
};
```

## Complexity
- Every op O(1) worst case. Space: exactly N slots plus two indices.
- `operator[]` is O(1) random access (`front_ + i` masked). That's what makes a ring deque usable as a
  sliding window you index into, e.g. a conv1d / FIR history buffer or a KV-cache window.

## Pitfalls
- `(head - 1) % k` with unsigned `head == 0` gives `SIZE_MAX % k`, which is only correct when k is a power of
  two. With signed ints, `-1 % k == -1` gives a negative index. Use `(head + k - 1) % k`.
- `getRear` on empty: `head + count - 1` underflows, so check `isEmpty()` first.
- In the free-running variant, `back_ - 1` and `front_ + i` must be cast back to `Idx` before masking when
  `Idx` is narrower than `int`, because of integer promotion.
- Decrementing `front_` before the full check would corrupt state on failure. Check first, mutate second.

## Interview angle (senior)
- **"Where do deques show up in embedded AI?"** Sliding-window max/min (monotonic deque) for streaming
  feature extraction, the history buffer of causal convolutions in streaming keyword spotting, and
  "keep last N frames" buffers for temporal models. Most of these only push back and pop front, so they
  are really ring buffers with random access.
- **"Is this SPSC-safe like the queue?"** Not in general. Both ends can be written from either side, so
  `front_` and `back_` no longer have a single owner. A work-stealing deque (Chase-Lev) is the lock-free
  design where the owner uses one end and thieves the other, and it needs CAS on the steal side.
- **"Avoid the wrap branch for kernels?"** Allocate 2N and write each sample twice (at `i` and `i + N`), so
  any window of length at most N is contiguous and can go straight into a SIMD dot product. You trade 2x
  memory and 2x writes for branch-free reads.
- **"Why not `std::deque`?"** It allocates chunks from the heap, its iterators jump between chunks, and
  its capacity is unbounded. None of that is acceptable in a deterministic inference loop.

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
    MyCircularDeque d(3);
    assert(d.insertLast(1) && d.insertLast(2) && d.insertFront(3));
    assert(!d.insertFront(4));
    assert(d.getRear() == 2 && d.isFull());
    assert(d.deleteLast() && d.insertFront(4));
    assert(d.getFront() == 4 && d.getRear() == 1);

    MyCircularDeque e(1);
    assert(e.getFront() == -1 && !e.deleteFront() && !e.deleteLast());
    assert(e.insertFront(5) && e.getRear() == 5 && !e.insertLast(6));

    // Random cross-check against std::deque; uint8_t indices wrap in both
    // directions (push_front drives front_ below 0 immediately).
    std::mt19937 rng(11);
    MyCircularDeque lc(4);
    RingDeque<int, 4, std::uint8_t> rd8;
    RingDeque<int, 4> rd;
    std::deque<int> ref;
    for (int i = 0; i < 100000; ++i) {
        int v = static_cast<int>(rng() % 1000);
        bool can_push = ref.size() < 4, can_pop = !ref.empty();
        switch (rng() % 4) {
        case 0:
            assert(lc.insertFront(v) == can_push && rd8.push_front(v) == can_push &&
                   rd.push_front(v) == can_push);
            if (can_push) ref.push_front(v);
            break;
        case 1:
            assert(lc.insertLast(v) == can_push && rd8.push_back(v) == can_push &&
                   rd.push_back(v) == can_push);
            if (can_push) ref.push_back(v);
            break;
        case 2:
            assert(lc.deleteFront() == can_pop && rd8.pop_front() == can_pop &&
                   rd.pop_front() == can_pop);
            if (can_pop) ref.pop_front();
            break;
        default:
            assert(lc.deleteLast() == can_pop && rd8.pop_back() == can_pop &&
                   rd.pop_back() == can_pop);
            if (can_pop) ref.pop_back();
        }
        assert(rd8.size() == ref.size() && rd.size() == ref.size());
        for (std::size_t j = 0; j < ref.size(); ++j) assert(rd8[j] == ref[j] && rd[j] == ref[j]);
        if (!ref.empty()) {
            assert(lc.getFront() == ref.front() && lc.getRear() == ref.back());
            assert(rd8.front() == ref.front() && rd8.back() == ref.back());
        }
    }
    puts("ok");
}
```
