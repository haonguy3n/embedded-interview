# 1115. Print FooBar Alternately

**Difficulty:** Medium · **Pattern:** Concurrency - ping-pong handoff (two semaphores) · **Link:** [LeetCode 1115](https://leetcode.com/problems/print-foobar-alternately/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
One thread calls `foo()` and another calls `bar()` on the same object; each loops `n` times invoking its
print callback. Make the combined output exactly `"foobar"` repeated `n` times, whichever thread starts
first.

## Key insight
- A single "token" alternates between the two threads. Two binary semaphores model it directly: `fooTurn`
  starts at 1 (foo goes first), `barTurn` at 0. Each side takes its own semaphore and gives the other's.
- Because there is only ever one token in the system, the two semaphores can never both be 1 and the
  prints can never overlap or reorder.
- The condvar version is the same state machine with an explicit `fooTurn` flag.

## Solution (C++, LeetCode signature)
```cpp
#include <functional>
#include <semaphore>

class FooBar {
private:
    int n;
    // Ping-pong: exactly one token circulates. foo owns it first.
    std::binary_semaphore fooTurn{1}, barTurn{0};

public:
    FooBar(int n) { this->n = n; }

    void foo(std::function<void()> printFoo) {
        for (int i = 0; i < n; i++) {
            fooTurn.acquire();
            printFoo();
            barTurn.release();     // hand the token to bar
        }
    }

    void bar(std::function<void()> printBar) {
        for (int i = 0; i < n; i++) {
            barTurn.acquire();
            printBar();
            fooTurn.release();     // hand it back
        }
    }
};
```

## Embedded variant
The same state machine as a mutex + condvar with an explicit turn flag (pthreads, or an RTOS without
semaphore primitives in the C++ layer):
```cpp
#include <condition_variable>
#include <mutex>

// Variant: mutex + condition variable with an explicit turn flag. Works pre-C++20 and
// maps to a pthread / RTOS mutex + condvar pair.
class FooBarCv {
    int n;
    std::mutex m;
    std::condition_variable cv;
    bool fooTurn = true;

    void step(bool mine, const std::function<void()>& print) {
        for (int i = 0; i < n; i++) {
            std::unique_lock<std::mutex> lk(m);
            cv.wait(lk, [&] { return fooTurn == mine; });
            print();               // printing under the lock is fine here: it is the critical step
            fooTurn = !mine;
            lk.unlock();
            cv.notify_one();       // exactly one other waiter exists
        }
    }

public:
    FooBarCv(int n) : n(n) {}
    void foo(std::function<void()> printFoo) { step(true, printFoo); }
    void bar(std::function<void()> printBar) { step(false, printBar); }
};
```

## Complexity
- O(n) total; each step is one semaphore give + one take (two context switches per `foobar` pair on a
  single core).
- Throughput is bounded by context-switch latency (~1-5 us on Linux, sub-microsecond on a Cortex-M RTOS),
  which is why real pipelines hand off *buffers*, not single items.

## Pitfalls
- Initializing both semaphores to 0 deadlocks; both to 1 lets foo and bar print concurrently.
- Condvar version without a predicate: a notify sent before the other thread waits is lost -> deadlock.
- `notify_one` is only correct because there is exactly one waiter per condition; with more consumers use
  `notify_all` or one condvar per role.
- `std::binary_semaphore` releasing twice in a row (e.g. a bug that gives twice) is UB (exceeds max 1);
  in an RTOS the second give just fails silently - asserts on the return value catch it.

## Interview angle (senior)
- **ISR -> task handoff:** the same ping-pong appears as double buffering (ping-pong DMA): the DMA
  half-transfer / transfer-complete ISR gives a semaphore (or task notification) saying "buffer A is full",
  the processing task takes it, runs inference/feature extraction on A while DMA fills B. The ISR only
  gives - it never waits for the task, so if the task falls behind you detect an overrun instead of
  blocking in interrupt context.
- **Why not a flag polled in a loop?** Wastes power (no WFI/sleep), and the polling task can starve the
  signaller under a priority-based scheduler.
- **Priority inversion:** a signalling semaphore has no owner, so no priority inheritance; if the consumer
  task is high priority and the producer is starved by a medium task, the handoff stalls. Keep producers of
  real-time signals in ISRs or at matching priority.
- **Follow-up: N threads in round robin?** N semaphores in a ring (thread i takes `s[i]`, gives
  `s[(i+1)%N]`), or one mutex + condvar with `turn = (turn + 1) % N` and `notify_all`.
- **Follow-up: hand off data, not just a turn?** Use a queue (FreeRTOS `xQueueSend/Receive`, or a
  lock-free SPSC ring); the semaphore becomes implicit in the queue's count.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
// g++ -std=c++20 -Wall -Wextra -fsanitize=thread test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <mutex>
#include <string>
#include <thread>

template <class F>
void check(int n, bool barFirst) {
    F fb(n);
    std::mutex out_m;
    std::string out;
    auto log = [&](const char* s) { std::lock_guard<std::mutex> lk(out_m); out += s; };
    std::thread a, b;
    auto startFoo = [&] { a = std::thread([&] { fb.foo([&] { log("foo"); }); }); };
    auto startBar = [&] { b = std::thread([&] { fb.bar([&] { log("bar"); }); }); };
    if (barFirst) { startBar(); startFoo(); } else { startFoo(); startBar(); }
    a.join(); b.join();
    std::string want;
    for (int i = 0; i < n; ++i) want += "foobar";
    assert(out == want);
}

int main() {
    for (int n : {1, 2, 7, 1000}) {
        for (bool bf : {false, true}) {
            check<FooBar>(n, bf);
            check<FooBarCv>(n, bf);
        }
    }
    for (int rep = 0; rep < 200; ++rep) { check<FooBar>(5, rep & 1); check<FooBarCv>(5, rep & 1); }
    puts("ok");
}
```
