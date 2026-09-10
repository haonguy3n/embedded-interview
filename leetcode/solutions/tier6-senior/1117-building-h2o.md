# 1117. Building H2O

**Difficulty:** Medium · **Pattern:** Concurrency - counting semaphores + barrier · **Link:** [LeetCode 1117](https://leetcode.com/problems/building-h2o/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Many threads arrive, each representing one hydrogen or one oxygen atom, and call `hydrogen()` or
`oxygen()` with a release callback. Atoms must leave in complete water molecules: splitting the output
into consecutive groups of three, every group must contain exactly two H and one O.
Example: threads arriving as `OOHHHH` -> output like `HHOHHO` or `HOHOHH`.

## Key insight
- Limit *admission*: a counting semaphore with 2 permits for H and a binary semaphore for O means at most
  2 H and 1 O can be "inside" the current molecule.
- Limit *departure*: a barrier of 3 makes all three admitted atoms wait for each other after releasing. Only
  after the barrier trips do they give their permits back, so the next molecule's atoms cannot print
  before the current molecule is complete.
- Every release of the next group happens-after the barrier completion, which happens-after all three
  releases of the current group - hence groups never interleave.

## Solution (C++, LeetCode signature)
```cpp
#include <barrier>
#include <functional>
#include <semaphore>

class H2O {
    // Admission permits for the molecule being built: 2 H seats, 1 O seat.
    std::counting_semaphore<2> hSeats{2};
    std::binary_semaphore oSeat{1};
    // The three atoms of a molecule meet here; nobody frees a seat until all three
    // have released (printed), so the next molecule's atoms cannot interleave.
    std::barrier<> bond{3};

public:
    H2O() {}

    void hydrogen(std::function<void()> releaseHydrogen) {
        hSeats.acquire();
        releaseHydrogen();
        bond.arrive_and_wait();
        hSeats.release();
    }

    void oxygen(std::function<void()> releaseOxygen) {
        oSeat.acquire();
        releaseOxygen();
        bond.arrive_and_wait();
        oSeat.release();
    }
};
```

## Embedded variant
Without `std::barrier` (C++17, or an RTOS C++ layer): seat counters under one mutex, and the callback runs
inside the critical section so the reset is atomic with the third release.
```cpp
#include <condition_variable>
#include <mutex>

// Variant: one mutex + condvar with seat counters (no C++20 barrier). The release callback
// runs under the lock, so "3rd atom printed" and "seats reset" are one atomic step.
class H2OCv {
    std::mutex m;
    std::condition_variable cv;
    int h = 0, o = 0;              // atoms admitted into the current molecule

    void finish_if_complete() {
        if (h == 2 && o == 1) { h = o = 0; cv.notify_all(); }
    }

public:
    void hydrogen(std::function<void()> releaseHydrogen) {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&] { return h < 2; });
        ++h;
        releaseHydrogen();
        finish_if_complete();
    }

    void oxygen(std::function<void()> releaseOxygen) {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&] { return o < 1; });
        ++o;
        releaseOxygen();
        finish_if_complete();
    }
};
```

## Complexity
- O(1) amortized per atom; each molecule costs one barrier phase (3 arrivals, 1 completion).
- The condvar variant wakes all waiters on every reset (`notify_all`) - a thundering herd with many
  queued atoms; the semaphore version wakes exactly the atoms that get seats.

## Pitfalls
- Releasing the permit *before* the barrier: a fast H can re-enter and print for the next molecule while
  the current O has not printed yet -> `HHH O...` groups.
- Barrier count must equal the molecule size (3); `std::barrier` is reusable (phases), `std::latch` is
  one-shot and would deadlock the second molecule.
- Leftover atoms (e.g. 3 H, 1 O) block forever at the barrier - LeetCode guarantees a 2:1 ratio; a real
  system needs a timeout or a shutdown path.
- Condvar variant: calling the user callback under the lock is acceptable only because it is short and
  never re-enters the object; otherwise it is a deadlock waiting to happen.
- `std::counting_semaphore<2>` template arg is the max value: releasing above it is UB.

## Interview angle (senior)
- **RTOS mapping:** counting semaphore = resource pool (FreeRTOS `xSemaphoreCreateCounting(2, 2)`),
  barrier = event group with `xEventGroupSync` (each task sets its bit and waits for all bits), or a
  Zephyr `k_event` waited on with "all bits", or a hand-rolled counter + semaphore.
- **Where "gather N then proceed" shows up in embedded AI:** a multi-core NPU/DSP where each core computes a
  tile of a layer and all must finish before the next layer (a barrier per layer); batching sensor frames
  (2 audio chunks + 1 IMU window) into one inference input; fork-join in a thread pool.
- **Barrier cost matters:** a barrier per layer on a 4-core Cortex-A with ~100 layers costs 100 sync points
  per inference; runtimes fuse layers or use dependency counters (dataflow) to avoid global barriers.
- **Priority inversion again:** if the three atoms have different priorities, the high-priority one waits
  on the barrier for the lowest-priority one - barriers inherently couple priorities; keep barrier
  participants at equal priority.
- **Never in an ISR:** an ISR cannot wait on a barrier or take a semaphore; it can only give. The "atoms"
  must be tasks.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
// g++ -std=c++20 -Wall -Wextra -fsanitize=thread test.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cstdio>
#include <random>
#include <string>
#include <thread>
#include <vector>

template <class W>
void check(const std::string& water, unsigned seed) {
    W w;
    std::mutex out_m;
    std::string out;
    auto log = [&](char c) { std::lock_guard<std::mutex> lk(out_m); out += c; };
    std::string order = water;
    std::shuffle(order.begin(), order.end(), std::mt19937(seed));   // random thread start order
    std::vector<std::thread> ts;
    for (char c : order) {
        if (c == 'H') ts.emplace_back([&] { w.hydrogen([&] { log('H'); }); });
        else          ts.emplace_back([&] { w.oxygen([&] { log('O'); }); });
    }
    for (auto& t : ts) t.join();
    assert(out.size() == water.size());
    for (std::size_t i = 0; i < out.size(); i += 3) {    // every consecutive triple is H2O
        const auto hs = std::count(out.begin() + i, out.begin() + i + 3, 'H');
        assert(hs == 2);
    }
}

int main() {
    const std::string cases[] = {"HOH", "OOHHHH", "HHHHHHOOO", "OOOOHHHHHHHH"};
    for (unsigned seed = 0; seed < 60; ++seed)
        for (const auto& c : cases) {
            check<H2O>(c, seed);
            check<H2OCv>(c, seed);
        }
    std::string big;
    for (int i = 0; i < 20; ++i) big += "HHO";
    for (unsigned seed = 0; seed < 5; ++seed) { check<H2O>(big, seed); check<H2OCv>(big, seed); }
    puts("ok");
}
```
