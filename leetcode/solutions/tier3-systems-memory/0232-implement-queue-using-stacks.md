# 232. Implement Queue using Stacks

**Difficulty:** Easy · **Pattern:** Design / amortized analysis · **Link:** [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Build a FIFO queue (`push`, `pop`, `peek`, `empty`) using only LIFO stacks. The follow-up asks for
amortized O(1) per operation. Example: push 1, push 2, `peek()` gives 1, `pop()` gives 1, `empty()` gives false.

## Key insight
- Two stacks: `in_` takes every push, `out_` serves every pop/peek.
- Only when `out_` is empty, pour all of `in_` into `out_`. Pouring reverses the order, so the oldest
  element ends up on top.
- Never pour while `out_` is non-empty. That would bury older elements under newer ones.
- Amortized argument: every element is pushed onto `in_` once, moved to `out_` once, and popped once.
  That's 3 O(1) steps per element over its lifetime, whatever the interleaving.

## Solution (C++, LeetCode signature)
```cpp
#include <stack>

class MyQueue {
public:
    MyQueue() = default;

    void push(int x) { in_.push(x); }            // O(1)

    int pop() {                                  // amortized O(1); precondition: !empty()
        int v = peek();
        out_.pop();
        return v;
    }

    int peek() {
        // Refill only when out_ is empty: reversing in_ into out_ turns
        // oldest-at-bottom into oldest-on-top. Each element moves at most once.
        if (out_.empty()) {
            while (!in_.empty()) {
                out_.push(in_.top());
                in_.pop();
            }
        }
        return out_.top();
    }

    bool empty() { return in_.empty() && out_.empty(); }

private:
    std::stack<int> in_;    // newest on top
    std::stack<int> out_;   // oldest on top
};
```

## Embedded variant
Fixed capacity and no heap. The `nin_ + nout_ <= N` invariant is what makes two arrays of size N safe.
The worst case per call is still O(N), which is why a device would normally use a
[ring buffer](0622-design-circular-queue.md) instead.
```cpp
#include <array>
#include <cstddef>

// Bounded, heap-free two-stack queue. Total occupancy <= N guarantees each
// array fits. Still amortized: the refill in front() can move up to N items
// in one call, which is the latency spike a real-time system must budget.
template <typename T, std::size_t N>
class TwoStackQueue {
public:
    bool push(const T& v) noexcept {
        if (nin_ + nout_ == N) return false;
        in_[nin_++] = v;
        return true;
    }
    bool pop(T& out) noexcept {
        if (empty()) return false;
        refill();
        out = out_[--nout_];
        return true;
    }
    const T& front() noexcept {                  // precondition: !empty()
        refill();
        return out_[nout_ - 1];
    }
    bool empty() const noexcept { return nin_ + nout_ == 0; }
    std::size_t size() const noexcept { return nin_ + nout_; }

private:
    void refill() noexcept {
        if (nout_ != 0) return;
        while (nin_ != 0) out_[nout_++] = in_[--nin_];
    }
    std::array<T, N> in_{}, out_{};
    std::size_t nin_ = 0, nout_ = 0;
};
```

## Complexity
- `push`: O(1). `pop`/`peek`: amortized O(1), worst case O(n) for the call that triggers the refill.
- Space: O(n). Each element is copied exactly once between stacks, so total memory traffic is about 3 writes
  per element.
- `std::stack` defaults to `std::deque` (chunked allocations). The array variant does no allocation and
  keeps the data contiguous.

## Pitfalls
- Refilling `out_` when it is not empty breaks FIFO order. This is the most common bug.
- Put the refill in `peek()` and have `pop()` call it, so the logic lives in one place.
- `empty()` must check both stacks.
- Amortized is not the same as worst case. A single `pop` can cost O(n). Don't promise O(1) worst case.
- Bounded variant: checking `nin_ == N` alone is wrong. The limit is on total occupancy, or `out_` could
  later overflow during a refill.

## Interview angle (senior)
- **"Prove amortized O(1)."** Use the accounting method: charge 3 units per push (one for the push, one
  prepaid for the move, one prepaid for the pop). The balance never goes negative. Or use a potential
  function Phi = 2 * |in_|.
- **"Would you put this in an audio or sensor ISR path?"** No. Amortized bounds hide an O(n) spike, and hard
  real-time cares about the worst case. Use a ring buffer: O(1) worst case, contiguous, and with free-running
  indices it is lock-free for SPSC.
- **"Where does amortization matter in inference?"** `std::vector` growth (doubling = amortized O(1) with
  spikes), lazy KV-cache compaction, and batching queues. The senior answer is to pre-size everything at
  init so that steady-state inference does zero allocations and has predictable latency.
- **"Thread safety?"** Both ends touch `out_` during a refill, so it is not SPSC-friendly without a lock. A
  ring buffer with single-writer indices is.
- **Related:** a "queue with O(1) max" (sliding-window max) uses the same two-stack trick with a running max
  per stack. It's useful for streaming max-pooling over sensor windows.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <deque>
#include <random>

int main() {
    MyQueue q;
    q.push(1);
    q.push(2);
    assert(q.peek() == 1);
    assert(q.pop() == 1);
    assert(!q.empty());
    q.push(3);                              // lands in in_ while out_ still holds 2
    assert(q.pop() == 2 && q.pop() == 3);
    assert(q.empty());

    // Randomized cross-check of both versions against std::deque.
    std::mt19937 rng(42);
    MyQueue a;
    TwoStackQueue<int, 8> b;
    std::deque<int> ref;
    for (int i = 0; i < 20000; ++i) {
        if (rng() % 2 && ref.size() < 8) {
            int v = static_cast<int>(rng() % 1000);
            a.push(v);
            assert(b.push(v));
            ref.push_back(v);
        } else if (!ref.empty()) {
            assert(a.peek() == ref.front() && b.front() == ref.front());
            int got = 0;
            assert(b.pop(got) && got == ref.front());
            assert(a.pop() == ref.front());
            ref.pop_front();
        }
        assert(a.empty() == ref.empty() && b.size() == ref.size());
    }

    TwoStackQueue<int, 2> f;
    int v = 0;
    assert(!f.pop(v));
    assert(f.push(1) && f.push(2) && !f.push(3));   // full is reported
    puts("ok");
}
```
