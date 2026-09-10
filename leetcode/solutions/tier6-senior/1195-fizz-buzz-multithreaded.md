# 1195. Fizz Buzz Multithreaded

**Difficulty:** Medium · **Pattern:** Concurrency - condvar with predicate, shutdown protocol · **Link:** [LeetCode 1195](https://leetcode.com/problems/fizz-buzz-multithreaded/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Four threads share one object: one prints "fizz" (multiples of 3 only), one "buzz" (multiples of 5 only),
one "fizzbuzz" (multiples of 15), and one prints plain numbers. Together they must emit the classic
FizzBuzz sequence for 1..n in order, and all four threads must return when done.
Example: `n=5` -> `1, 2, fizz, 4, buzz`.

## Key insight
- Shared state is a single counter `cur`. Each thread owns a predicate over numbers; it sleeps until
  `cur` satisfies its predicate, prints, increments, and wakes the others.
- The wait predicate must include the **shutdown condition** (`cur > n`); otherwise three threads sleep
  forever after the last number and `join()` hangs.
- `notify_all` is required: the next owner could be any of three other threads, and a single
  `notify_one` might wake the wrong one, which re-sleeps - a lost wakeup and a deadlock.
- The semaphore "baton" variant avoids the herd: whoever prints `i` wakes exactly the owner of `i+1`.

## Solution (C++, LeetCode signature)
```cpp
#include <condition_variable>
#include <functional>
#include <mutex>

class FizzBuzz {
private:
    int n;
    int cur = 1;                   // next number to emit; > n means "shut down"
    std::mutex m;
    std::condition_variable cv;

    // Each worker owns a class of numbers. Wait until cur is ours or we are past n.
    template <class Mine, class Print>
    void run(Mine mine, Print print) {
        std::unique_lock<std::mutex> lk(m);
        for (;;) {
            // Predicate: re-checked after every (possibly spurious) wakeup.
            cv.wait(lk, [&] { return cur > n || mine(cur); });
            if (cur > n) return;   // shutdown: every thread sees this and exits
            print(cur);            // under the lock: output order == cur order
            ++cur;
            cv.notify_all();       // the next owner can be any of the other three threads
        }
    }

public:
    FizzBuzz(int n) { this->n = n; }

    // printFizz() outputs "fizz".
    void fizz(std::function<void()> printFizz) {
        run([](int i) { return i % 3 == 0 && i % 5 != 0; }, [&](int) { printFizz(); });
    }

    // printBuzz() outputs "buzz".
    void buzz(std::function<void()> printBuzz) {
        run([](int i) { return i % 5 == 0 && i % 3 != 0; }, [&](int) { printBuzz(); });
    }

    // printFizzBuzz() outputs "fizzbuzz".
    void fizzbuzz(std::function<void()> printFizzBuzz) {
        run([](int i) { return i % 15 == 0; }, [&](int) { printFizzBuzz(); });
    }

    // printNumber(x) outputs "x", where x is an integer.
    void number(std::function<void(int)> printNumber) {
        run([](int i) { return i % 3 != 0 && i % 5 != 0; }, [&](int i) { printNumber(i); });
    }
};
```

## Embedded variant
Baton passing with one semaphore per worker - the shape it takes on an RTOS (semaphores or task
notifications instead of a condvar):
```cpp
#include <semaphore>

// Variant: one semaphore per worker, and a "baton" passed to the owner of the next number.
// Each worker iterates only over its own numbers, so shutdown is implicit: a worker returns
// after its last number and nobody waits for a signal that will never come. Wakes exactly
// one thread per step (no notify_all herd) - this is how you would do it with RTOS
// semaphores or task notifications.
class FizzBuzzSem {
    int n;
    std::binary_semaphore sFizz{0}, sBuzz{0}, sFizzBuzz{0}, sNum{1};   // 1 is a number

    std::binary_semaphore& owner(int i) {
        if (i % 15 == 0) return sFizzBuzz;
        if (i % 3 == 0) return sFizz;
        if (i % 5 == 0) return sBuzz;
        return sNum;
    }
    template <class Print>
    void run(std::binary_semaphore& mine, Print print) {
        for (int i = 1; i <= n; ++i) {
            if (&owner(i) != &mine) continue;
            mine.acquire();
            print(i);
            if (i < n) owner(i + 1).release();   // pass the baton; after n, nobody is waiting
        }
    }

public:
    FizzBuzzSem(int n) : n(n) {}
    void fizz(std::function<void()> printFizz)         { run(sFizz, [&](int) { printFizz(); }); }
    void buzz(std::function<void()> printBuzz)         { run(sBuzz, [&](int) { printBuzz(); }); }
    void fizzbuzz(std::function<void()> printFizzBuzz) { run(sFizzBuzz, [&](int) { printFizzBuzz(); }); }
    void number(std::function<void(int)> printNumber)  { run(sNum, [&](int i) { printNumber(i); }); }
};
```

## Complexity
- O(n) printed items. Condvar version: each step wakes up to 3 threads, 2 of which re-check and sleep
  again -> ~3n wakeups. Semaphore version: exactly n handoffs.
- Semaphore version also iterates 1..n in every worker to find its own numbers (4n cheap modulo checks);
  closed-form stepping (fizz visits 3, 6, 9, skipping multiples of 15) removes even that.

## Pitfalls
- **Spurious wakeups:** `wait` can return without a notify. `cv.wait(lk, pred)` is a loop
  `while (!pred()) wait(lk);` - never write a bare `wait` followed by the action.
- **Missing shutdown:** predicate `mine(cur)` alone never becomes true for the other threads after `n`;
  they hang. Always include "stop" in the predicate (the same bug causes hung worker pools on exit).
- `notify_one` with heterogeneous waiters: the wrong waiter consumes the notification -> deadlock.
- Semaphore variant: releasing a baton after `n` leaves a semaphore at 1 with nobody to take it -
  harmless here, but in a reusable object it would corrupt the next run; hence `if (i < n)`.
- Checking `cur` outside the mutex (e.g. `while (cur <= n)` as the loop condition without the lock) is a
  data race.

## Interview angle (senior)
- **Condvar semantics map poorly to RTOSes:** most RTOS kernels offer semaphores, mutexes, queues, event
  flags; condition variables (Zephyr `k_condvar`, CMSIS-RTOS none) are less common. Translate "wait for a
  predicate over shared state" into event flags (one bit per worker, the driver sets the owner's bit) or
  per-task notifications - the baton variant.
- **Shutdown is a design requirement:** inference worker threads, audio capture tasks, and DMA completion
  handlers all need a "stop" state that every blocking wait observes, plus a way to wake them (post a
  sentinel to the queue, set a stop flag and `notify_all`/give every semaphore). Graceful shutdown bugs
  show up in OTA-update and low-power-mode transitions.
- **Priority inversion:** if the number thread is low priority and holds the mutex while a medium task
  runs, the high-priority fizz thread waits indefinitely - use a priority-inheritance mutex
  (`PTHREAD_PRIO_INHERIT`, FreeRTOS mutexes inherit by default, binary semaphores do not).
- **Never block in an ISR:** an ISR must not wait on a condvar/semaphore/mutex. If an interrupt drives the
  sequence (e.g. a timer tick emits the next sample), the ISR increments/gives and a task does the rest.
- **Follow-up: why print under the lock?** It makes output order equal to `cur` order trivially. Printing
  outside requires a second handoff, and a slow callback then blocks the whole pipeline anyway.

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

static std::vector<std::string> expected(int n) {
    std::vector<std::string> v;
    for (int i = 1; i <= n; ++i)
        v.push_back(i % 15 == 0 ? "fizzbuzz" : i % 3 == 0 ? "fizz" : i % 5 == 0 ? "buzz" : std::to_string(i));
    return v;
}

template <class F>
void check(int n, const std::array<int, 4>& startOrder) {
    F fb(n);
    std::mutex out_m;
    std::vector<std::string> out;
    auto log = [&](std::string s) { std::lock_guard<std::mutex> lk(out_m); out.push_back(std::move(s)); };
    std::vector<std::thread> ts;
    for (int who : startOrder) {
        if (who == 0) ts.emplace_back([&] { fb.fizz([&] { log("fizz"); }); });
        if (who == 1) ts.emplace_back([&] { fb.buzz([&] { log("buzz"); }); });
        if (who == 2) ts.emplace_back([&] { fb.fizzbuzz([&] { log("fizzbuzz"); }); });
        if (who == 3) ts.emplace_back([&] { fb.number([&](int x) { log(std::to_string(x)); }); });
    }
    for (auto& t : ts) t.join();     // also proves shutdown: no thread is left waiting
    assert(out == expected(n));
}

int main() {
    std::array<int, 4> perm{0, 1, 2, 3};
    do {
        for (int n : {1, 2, 3, 5, 15, 16, 31}) {
            check<FizzBuzz>(n, perm);
            check<FizzBuzzSem>(n, perm);
        }
    } while (std::next_permutation(perm.begin(), perm.end()));
    check<FizzBuzz>(500, {3, 2, 1, 0});
    check<FizzBuzzSem>(500, {3, 2, 1, 0});
    puts("ok");
}
```
