# 621. Task Scheduler

**Difficulty:** Medium · **Pattern:** Greedy / counting (closed-form bound) · **Link:** [LeetCode 621](https://leetcode.com/problems/task-scheduler/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Tasks are labelled `A`-`Z`; each takes one time slot. Two tasks with the same label must be at least `n`
slots apart (other tasks or idle slots in between). Find the minimum total number of slots to run them all.
Example: `AAABBB, n=2` -> `8` (`A B idle A B idle A B`).

## Key insight
- Let `maxc` be the highest count and `numMax` how many labels reach it. The most frequent label forces
  `maxc - 1` "frames" of length `n + 1`, plus a final partial frame containing just the `numMax` top labels:
  `framed = (maxc - 1) * (n + 1) + numMax`.
- All other tasks fit into the idle slots of those frames (each has count <= maxc - 1 unless it is a top
  label, so it never needs two slots in one frame). If there are more tasks than idle slots, frames just get
  wider and no idling is needed at all: the answer is then `tasks.size()`.
- Answer = `max(framed, tasks.size())`. Both are lower bounds, and the greedy "run the ready task with the
  most remaining" achieves the larger one.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <array>
#include <vector>

class Solution {
public:
    int leastInterval(std::vector<char>& tasks, int n) {
        std::array<int, 26> cnt{};
        for (char c : tasks) ++cnt[c - 'A'];
        const int maxc = *std::max_element(cnt.begin(), cnt.end());
        const int numMax = static_cast<int>(std::count(cnt.begin(), cnt.end(), maxc));
        // (maxc - 1) full frames of length n+1, then a last frame holding only the
        // most frequent types. If other tasks overflow the idle slots, no idle is needed.
        const int framed = (maxc - 1) * (n + 1) + numMax;
        return std::max(framed, static_cast<int>(tasks.size()));
    }
};
```

## Embedded variant
The formula gives the makespan; a real scheduler needs the actual slot sequence. Greedy with per-type
"ready at" timestamps, verified in the test to hit the formula exactly:
```cpp
#include <cstdint>

// Embedded variant: actually produce the slot schedule (e.g. kernel launches on an
// accelerator unit that needs `cooldown` slots between two jobs of the same type, or a
// flash sector that must rest between erases). Greedy: each slot, run the ready type with
// the most remaining jobs (ties -> lower id); idle if none is ready. Fixed arrays, no heap.
// Writes type ids (or -1 for idle) to out[0..cap) and returns the schedule length,
// or -1 if cap is too small.
constexpr int kTypes = 26;

inline int32_t schedule_with_cooldown(const uint16_t (&jobs)[kTypes], int32_t cooldown,
                                      int8_t* out, int32_t cap) {
    uint16_t left[kTypes];
    int32_t ready_at[kTypes];                  // earliest slot this type may run again
    int32_t remaining = 0;
    for (int t = 0; t < kTypes; ++t) { left[t] = jobs[t]; ready_at[t] = 0; remaining += jobs[t]; }

    int32_t slot = 0;
    for (; remaining > 0; ++slot) {
        if (slot >= cap) return -1;
        int best = -1;
        for (int t = 0; t < kTypes; ++t)
            if (left[t] && ready_at[t] <= slot && (best < 0 || left[t] > left[best])) best = t;
        out[slot] = static_cast<int8_t>(best);  // -1 == idle
        if (best >= 0) {
            --left[best];
            --remaining;
            ready_at[best] = slot + cooldown + 1;
        }
    }
    return slot;
}
```

## Complexity
- Formula: O(T) to count + O(26); O(1) space.
- Simulation: O(L * 26) where L is the schedule length; O(26) state. A max-heap + cooldown queue gives
  O(L log 26) - pointless at 26 types; a linear scan of 26 counters is branch-predictable and cache-resident.

## Pitfalls
- Forgetting `numMax`: `AAABBB` needs the final frame to hold both A and B (8, not 7).
- Forgetting the `max(..., tasks.size())` clamp: with many distinct labels the frame formula
  under-counts.
- Cooldown semantics: "at least `n` slots between" means the next same task starts at `slot + n + 1`.
- A greedy that picks *any* ready task is not optimal. `ABBB, n=1` with lowest-label-first runs
  `A B _ B _ B` (6 slots); most-remaining-first runs `B A B _ B` (5, the formula value).

## Interview angle (senior)
- **Accelerator scheduling with cooldown:** thermal throttling windows, a DMA channel that must drain
  before reuse, a crypto/NPU engine with setup latency, flash wear-levelling (spread erases of the same
  block). The "most remaining work first" greedy is the classic longest-queue-first heuristic.
- **Idle slots are wasted throughput:** the formula tells you whether a workload is bottlenecked by one
  hot job type (framed term dominates) or by total volume (`tasks.size()` dominates). If one kernel type
  dominates, the fix is to add a second instance of that unit, not a faster scheduler.
- **Follow-up: order fixed (LC 2365)?** Then no choice: track `next_allowed[type]`, jump the clock.
- **Follow-up: real-time?** A hard-deadline system cannot use a greedy that reorders freely; you move to
  EDF or rate-monotonic scheduling and prove schedulability (utilization bounds).
- **Follow-up: why does greedy work?** Exchange argument: running a type with fewer remaining jobs never
  helps, because the type with the most remaining work is the one that will create idle slots later.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

int main() {
    Solution s;
    std::vector<char> a{'A', 'A', 'A', 'B', 'B', 'B'};
    assert(s.leastInterval(a, 2) == 8);        // A B _ A B _ A B
    assert(s.leastInterval(a, 0) == 6);        // no cooldown
    std::vector<char> b{'A', 'C', 'A', 'B', 'D', 'B'};
    assert(s.leastInterval(b, 1) == 6);        // enough variety, no idle
    std::vector<char> c{'A', 'A', 'A', 'A', 'A', 'A', 'B', 'C', 'D', 'E', 'F', 'G'};
    assert(s.leastInterval(c, 2) == 16);
    std::vector<char> one{'Z'};
    assert(s.leastInterval(one, 100) == 1);

    std::mt19937 rng(21);
    static int8_t sched[20000];
    for (int it = 0; it < 500; ++it) {
        const int types = 1 + static_cast<int>(rng() % 26);
        const int cool = static_cast<int>(rng() % 8);
        uint16_t jobs[kTypes] = {};
        std::vector<char> v;
        for (int t = 0; t < types; ++t) {
            jobs[t] = static_cast<uint16_t>(rng() % 12);
            for (int k = 0; k < jobs[t]; ++k) v.push_back(static_cast<char>('A' + t));
        }
        if (v.empty()) { jobs[0] = 1; v.push_back('A'); }
        const int32_t len = schedule_with_cooldown(jobs, cool, sched, 20000);
        assert(len == s.leastInterval(v, cool));   // greedy achieves the formula bound
        int32_t last[kTypes];
        for (auto& x : last) x = -1000000;
        int done[kTypes] = {};
        for (int32_t i = 0; i < len; ++i) {         // cooldown respected, every job run once
            if (sched[i] < 0) continue;
            assert(i - last[sched[i]] > cool);
            last[sched[i]] = i;
            ++done[sched[i]];
        }
        for (int t = 0; t < kTypes; ++t) assert(done[t] == jobs[t]);
    }
    uint16_t tiny[kTypes] = {3};
    assert(schedule_with_cooldown(tiny, 5, sched, 4) == -1);   // capacity check
    puts("ok");
}
```
