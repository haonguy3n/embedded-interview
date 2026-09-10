# 225. Implement Stack using Queues

**Difficulty:** Easy · **Pattern:** Design / adapter over FIFO · **Link:** [LeetCode 225](https://leetcode.com/problems/implement-stack-using-queues/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Build a LIFO stack (`push`, `pop`, `top`, `empty`) where the only storage you may use is a FIFO queue
(push-to-back, peek/pop-front, size, empty). Example: push 1, push 2, `top()` gives 2, `pop()` gives 2,
`empty()` gives false.

## Key insight
- A queue hands out the oldest element; a stack needs the newest. Fix the order once, at insert time.
- After enqueuing `x`, rotate the `n-1` older elements from front to back. Now `x` is at the front and the
  queue front is always the stack top.
- One queue is enough. The two-queue textbook version just moves the same elements through a second buffer.
- You choose which op pays O(n): push (this version) or pop/top (lazy version). Pick push-costly if reads
  dominate.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <queue>

class MyStack {
public:
    MyStack() = default;

    // O(n): enqueue x, then rotate the n-1 older elements behind it so the
    // queue front is always the stack top. Every other op is then O(1).
    void push(int x) {
        q_.push(x);
        for (std::size_t i = 1; i < q_.size(); ++i) {
            q_.push(q_.front());
            q_.pop();
        }
    }

    int pop() {                       // precondition: !empty() (LeetCode guarantees it)
        int v = q_.front();
        q_.pop();
        return v;
    }

    int top() { return q_.front(); }
    bool empty() { return q_.empty(); }

private:
    std::queue<int> q_;
};
```

## Embedded variant
The queue-adapter is a puzzle, not a design. On a device the honest answer is "a stack is an array and an
index": fixed capacity, no allocation, O(1) worst case, and a return code on overflow.
```cpp
#include <array>
#include <cstddef>

// What you would actually ship: a stack is an array plus one index.
// Fixed capacity, no heap, O(1) worst case, overflow/underflow reported
// through the return value instead of UB or exceptions.
template <typename T, std::size_t N>
class FixedStack {
public:
    bool push(const T& v) noexcept {
        if (n_ == N) return false;
        buf_[n_++] = v;
        return true;
    }
    bool pop(T& out) noexcept {
        if (n_ == 0) return false;
        out = buf_[--n_];
        return true;
    }
    const T& top() const noexcept { return buf_[n_ - 1]; }   // precondition: !empty()
    bool empty() const noexcept { return n_ == 0; }
    std::size_t size() const noexcept { return n_; }
    static constexpr std::size_t capacity() noexcept { return N; }

private:
    std::array<T, N> buf_{};
    std::size_t n_ = 0;
};
```

## Complexity
- `push`: O(n) time. Each call moves n-1 elements, so building n entries costs O(n^2) element moves in total.
- `pop`, `top`, `empty`: O(1). Space: O(n).
- `std::queue` defaults to `std::deque`, which allocates in chunks, so pointers are chased on every rotation.
  `FixedStack` is a single contiguous array: O(1) worst case, zero allocations, one cache line for small N.

## Pitfalls
- The rotation loop runs `size() - 1` times. Starting it at 0 rotates `x` back to the rear.
- Calling `pop`/`top` on an empty stack: `std::queue::front()` on an empty queue is UB. LeetCode promises
  valid calls; production code must check it (see `FixedStack::pop` returning `bool`).
- `std::size_t` vs `int` in the loop counter: comparing against `size()` with `int` gives a `-Wsign-compare`
  warning.
- In `FixedStack`, `top()` on an empty stack reads `buf_[SIZE_MAX]`. Document the precondition or assert it.

## Interview angle (senior)
- **"Which op should be O(n)?"** Depends on the access mix. For a stack you query more than you push, pay at
  push time. The answer should come from the workload, not from habit.
- **"Why would you ever do this?"** When the only primitive you have is a FIFO (a hardware mailbox, a DMA
  descriptor ring, or a message queue from an RTOS). Even then, rotating costs real bus traffic, so you'd
  usually add a small local array instead.
- **"Worst-case latency?"** O(n) per push, so this is unsuitable for an ISR or a hard real-time loop.
  `FixedStack` gives an O(1) bound you can put in a WCET analysis.
- **"Where do stacks show up in inference runtimes?"** DFS over the op graph for topological order, scratch
  buffer arenas (a bump/stack allocator that frees in LIFO order), and liveness-based tensor memory planning.
- **"How does it fail when full?"** Return `false`/an error code, never throw: exceptions are often disabled
  (`-fno-exceptions`) on MCU toolchains.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>

int main() {
    MyStack s;
    assert(s.empty());
    s.push(1);
    s.push(2);
    assert(s.top() == 2);
    assert(s.pop() == 2);
    assert(!s.empty() && s.top() == 1);
    s.push(3);
    s.push(4);
    int order[] = {4, 3, 1};
    for (int want : order) assert(s.pop() == want);
    assert(s.empty());

    FixedStack<int, 2> f;
    int v = 0;
    assert(!f.pop(v));                    // underflow reported
    assert(f.push(7) && f.push(8));
    assert(!f.push(9));                   // overflow reported, not a buffer overrun
    assert(f.top() == 8 && f.size() == 2);
    assert(f.pop(v) && v == 8);
    assert(f.pop(v) && v == 7 && f.empty());
    puts("ok");
}
```
