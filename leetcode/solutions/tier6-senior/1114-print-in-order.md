# 1114. Print in Order

**Difficulty:** Easy · **Pattern:** Concurrency - one-shot ordering (condvar / semaphore / atomic) · **Link:** [LeetCode 1114](https://leetcode.com/problems/print-in-order/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
One `Foo` object is shared by three threads; thread A calls `first()`, B calls `second()`, C calls
`third()`, and the threads may start in any order. Each method receives a callback that prints its name.
Guarantee the output is always first, then second, then third.

## Key insight
- This is a pure *happens-before* problem: `second` must not run its callback until `first` has finished
  its callback, and likewise for `third`.
- Three equivalent tools: a mutex-protected stage counter + condition variable; two semaphores that start
  at 0 ("signal when done"); or one atomic stage with release/acquire ordering and C++20 `wait`/`notify`.
- The callbacks run *outside* the lock where possible - never hold a lock while calling unknown code.

## Solution (C++, LeetCode signature)
```cpp
#include <condition_variable>
#include <functional>
#include <mutex>

class Foo {
    std::mutex m;
    std::condition_variable cv;
    int stage = 1;                 // which call may print next: 1, 2, 3

public:
    Foo() {}

    void first(std::function<void()> printFirst) {
        printFirst();
        {
            std::lock_guard<std::mutex> lk(m);
            stage = 2;
        }
        cv.notify_all();           // notify after unlocking: woken thread can take the lock at once
    }

    void second(std::function<void()> printSecond) {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&] { return stage == 2; });   // predicate form handles spurious wakeups
        lk.unlock();
        printSecond();
        lk.lock();
        stage = 3;
        lk.unlock();
        cv.notify_all();
    }

    void third(std::function<void()> printThird) {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&] { return stage == 3; });
        lk.unlock();
        printThird();
    }
};
```

## Embedded variant
The RTOS mapping is the semaphore version (FreeRTOS `xSemaphoreGive/Take`, Zephyr `k_sem_give/take`) or
event flags; the atomic version is what a lock-free runtime or a bare-metal loop would use.
```cpp
#include <atomic>
#include <semaphore>

// Variant A: C++20 binary semaphores - the direct RTOS translation (two "event" semaphores
// created empty; the ISR/task that finishes a stage gives, the next stage takes).
class FooSem {
    std::binary_semaphore firstDone{0}, secondDone{0};

public:
    void first(std::function<void()> printFirst)   { printFirst(); firstDone.release(); }
    void second(std::function<void()> printSecond) { firstDone.acquire(); printSecond(); secondDone.release(); }
    void third(std::function<void()> printThird)   { secondDone.acquire(); printThird(); }
};

// Variant B: one atomic stage word with C++20 wait/notify (futex-backed, no mutex).
// release on the store / acquire on the load makes everything printed before the store
// visible to the thread that observes the new stage.
class FooAtomic {
    std::atomic<int> stage{1};

    void await(int s) {
        for (int cur = stage.load(std::memory_order_acquire); cur != s;
             cur = stage.load(std::memory_order_acquire))
            stage.wait(cur, std::memory_order_acquire);   // sleeps while value == cur
    }
    void advance(int s) {
        stage.store(s, std::memory_order_release);
        stage.notify_all();
    }

public:
    void first(std::function<void()> printFirst)   { printFirst(); advance(2); }
    void second(std::function<void()> printSecond) { await(2); printSecond(); advance(3); }
    void third(std::function<void()> printThird)   { await(3); printThird(); }
};
```

## Complexity
- O(1) work per call; blocking waits sleep in the kernel (futex), no busy spinning.
- Memory: one mutex + condvar (~88 bytes on glibc), two semaphores (a few bytes each), or one `int`.

## Pitfalls
- `cv.wait(lk)` without a predicate: spurious wakeups and lost wakeups (notify before the waiter blocks)
  both break it. The predicate overload re-checks the state under the lock.
- Writing `stage` without the mutex while the waiter reads it under the mutex is a data race (UB) even if
  it "works" - TSan flags it.
- `std::atomic<int>` with `memory_order_relaxed` everywhere: `second` could observe stage 2 but not the
  effects of `printFirst()` (e.g. its buffered output). Release on publish, acquire on observe.
- Busy-waiting (`while (stage != 2) {}`) burns a core, starves a lower-priority `first` on a single-core
  RTOS forever, and without atomics is UB (the compiler can hoist the load).
- `std::binary_semaphore::release()` beyond its max (1) is UB - fine here because each is given once.

## Interview angle (senior)
- **RTOS mapping:** binary semaphore created empty = "event happened" signal; event flags / event groups
  when a task waits for several conditions (AND/OR); a queue when data must travel with the signal. Task
  notifications (FreeRTOS) are the cheapest one-to-one signal.
- **ISR rule:** an ISR may *give* (`xSemaphoreGiveFromISR`, then `portYIELD_FROM_ISR`) but must never
  *take* or block: it has no task context to suspend, it would hold off all lower-priority interrupts, and
  blocking in an ISR deadlocks the scheduler. Defer work to a task (the "bottom half").
- **Priority inversion:** if a high-priority task waits on a mutex held by a low-priority one while a
  medium task runs, the high task starves (Mars Pathfinder). Mutexes with priority inheritance fix it;
  semaphores used for *signalling* have no owner, so they cannot inherit - use mutexes for mutual exclusion
  and semaphores for signalling, never the other way around.
- **Memory ordering on MCUs/NPUs:** on Cortex-M7/A cores with caches and write buffers, handing a buffer to
  a DMA engine or NPU needs a cache clean + `DSB` before the doorbell write - the hardware analogue of
  release semantics; the completion interrupt + cache invalidate is acquire.
- **Follow-up: which variant would you ship?** On a host runtime: condvar (clear, portable). On an RTOS:
  semaphores/notifications. Atomic wait is great for hot paths but easy to get wrong.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
// g++ -std=c++20 -Wall -Wextra -fsanitize=thread test.cpp && ./a.out
#include <algorithm>
#include <array>
#include <cassert>
#include <cstdio>
#include <string>
#include <thread>
#include <vector>

template <class F>
void run_all_orders() {
    std::array<int, 3> perm{0, 1, 2};
    for (int rep = 0; rep < 50; ++rep) {
        do {                                   // start the threads in every permutation
            F f;
            std::mutex out_m;
            std::string out;
            auto log = [&](const char* s) { std::lock_guard<std::mutex> lk(out_m); out += s; };
            std::vector<std::thread> ts;
            for (int who : perm) {
                if (who == 0) ts.emplace_back([&] { f.first([&] { log("first"); }); });
                if (who == 1) ts.emplace_back([&] { f.second([&] { log("second"); }); });
                if (who == 2) ts.emplace_back([&] { f.third([&] { log("third"); }); });
            }
            for (auto& t : ts) t.join();
            assert(out == "firstsecondthird");
        } while (std::next_permutation(perm.begin(), perm.end()));
    }
}

int main() {
    run_all_orders<Foo>();
    run_all_orders<FooSem>();
    run_all_orders<FooAtomic>();
    puts("ok");
}
```
