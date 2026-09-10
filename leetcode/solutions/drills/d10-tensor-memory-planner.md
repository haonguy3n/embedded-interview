# D10. Tensor Arena Memory Planner (Greedy by Size)

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
An inference graph runs ops `0..T-1` in a fixed order. Each intermediate tensor has `(size_bytes, first_op,
last_op)`: it is written by `first_op` and last read by `last_op`. Assign each tensor a byte offset in one arena so
that any two tensors alive at the same op never overlap, while keeping the arena (the peak `offset + size`) as small
as possible. Report how close the result is to the theoretical lower bound.

This is what TFLite Micro's `GreedyMemoryPlanner`, TVM's storage rewrite and most NPU compilers do before
deployment: on an MCU the arena size decides whether a model fits in 256 KB of SRAM at all.

## Constraints / assumptions
- Lifetimes are closed intervals of op indices. Two tensors conflict iff `a.first <= b.last && b.first <= a.last`.
  (An op's input and output are both alive at that op, so they never share bytes - no in-place ops here.)
- Every offset must be a multiple of `alignment` (16 for CMSIS-NN / SIMD loads, 64 for some NPUs / cache lines).
- Planning runs offline or once at init; O(n^2) in the number of tensors (tens to a few hundred) is fine.
- The runtime is a plain arena: `base + offset[i]`, no allocator at inference time.

## Approach
- **Lower bound.** At each op, the live tensors must all fit simultaneously, so
  `peak >= max_t sum{size_i : first_i <= t <= last_i}`. Compute it with a sweep line / difference array in
  O(n + T) - the same event-sweep as meeting rooms and a close relative of
  [LeetCode 56 Merge Intervals](../tier6-senior/0056-merge-intervals.md) (sort intervals, reason about overlaps).
- **Greedy by size.**
  1. Sort tensors by size, descending (ties by `first_op` for a deterministic plan).
  2. For the next tensor, collect already-placed tensors whose *lifetimes* overlap it, in offset order.
  3. Walk the gaps between them from offset 0 and take the first aligned gap that fits (first fit, lowest offset).
  4. Record the offset; peak = max(offset + size).
- **Why size-descending?** Big tensors are the hard constraint; placing them first leaves small tensors to fill
  the holes. Placing small ones first scatters them and forces big ones upward.
- **Not optimal.** Offline dynamic storage allocation is NP-hard; the true optimum can itself exceed the lower bound
  (live-set sums ignore that blocks must be contiguous). Greedy-by-size is typically within a few percent, which the
  random test measures.
- Validation is a separate, dumb O(n^2) checker - never trust the planner to check itself.

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d10.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <numeric>
#include <vector>

struct TensorReq {
    std::size_t size;   // bytes
    int first_op;       // op that produces it (or first op that reads a model input)
    int last_op;        // last op that reads it (inclusive)
};

struct Plan {
    std::vector<std::size_t> offset;  // per tensor, byte offset into the arena
    std::size_t peak = 0;             // arena bytes needed
};

constexpr std::size_t align_up(std::size_t x, std::size_t a) { return (x + a - 1) / a * a; }

constexpr bool lifetimes_overlap(const TensorReq& a, const TensorReq& b) {
    return a.first_op <= b.last_op && b.first_op <= a.last_op;   // closed intervals
}

// Greedy-by-size (the TFLite Micro GreedyMemoryPlanner idea): biggest tensors first, each at the
// lowest aligned offset that does not collide with an already-placed, time-overlapping tensor.
Plan plan_greedy_by_size(const std::vector<TensorReq>& t, std::size_t alignment) {
    const std::size_t n = t.size();
    std::vector<std::size_t> order(n);
    std::iota(order.begin(), order.end(), 0);
    std::stable_sort(order.begin(), order.end(), [&](std::size_t a, std::size_t b) {
        if (t[a].size != t[b].size) return t[a].size > t[b].size;
        return t[a].first_op < t[b].first_op;                      // deterministic tie-break
    });

    Plan plan{std::vector<std::size_t>(n, 0), 0};
    std::vector<std::size_t> placed;         // indices already placed, kept sorted by offset
    std::vector<std::size_t> conflicts;      // reused scratch
    for (std::size_t cur : order) {
        conflicts.clear();
        for (std::size_t p : placed)         // `placed` is offset-sorted, so conflicts are too
            if (lifetimes_overlap(t[cur], t[p])) conflicts.push_back(p);

        std::size_t cand = 0;                // first fit: walk gaps between conflicting blocks
        for (std::size_t p : conflicts) {
            if (cand + t[cur].size <= plan.offset[p]) break;       // fits in the gap below p
            cand = std::max(cand, align_up(plan.offset[p] + t[p].size, alignment));
        }
        plan.offset[cur] = cand;
        plan.peak = std::max(plan.peak, cand + t[cur].size);
        auto pos = std::upper_bound(placed.begin(), placed.end(), cand,
                                    [&](std::size_t off, std::size_t i) { return off < plan.offset[i]; });
        placed.insert(pos, cur);
    }
    return plan;
}

// No plan can beat the busiest moment: max over ops of the sum of live sizes (sweep line).
std::size_t lower_bound_bytes(const std::vector<TensorReq>& t) {
    int max_op = 0;
    for (const auto& x : t) max_op = std::max(max_op, x.last_op);
    std::vector<long long> delta(static_cast<std::size_t>(max_op) + 2, 0);
    for (const auto& x : t) {
        delta[static_cast<std::size_t>(x.first_op)] += static_cast<long long>(x.size);
        delta[static_cast<std::size_t>(x.last_op) + 1] -= static_cast<long long>(x.size);
    }
    long long live = 0, best = 0;
    for (long long d : delta) best = std::max(best, live += d);
    return static_cast<std::size_t>(best);
}

// Independent checker: every pair alive together must be disjoint in [offset, offset+size).
bool plan_is_valid(const std::vector<TensorReq>& t, const Plan& p, std::size_t alignment) {
    for (std::size_t i = 0; i < t.size(); ++i) {
        if (p.offset[i] % alignment != 0 || p.offset[i] + t[i].size > p.peak) return false;
        for (std::size_t j = i + 1; j < t.size(); ++j) {
            if (!lifetimes_overlap(t[i], t[j])) continue;
            bool disjoint = p.offset[i] + t[i].size <= p.offset[j] || p.offset[j] + t[j].size <= p.offset[i];
            if (!disjoint) return false;
        }
    }
    return true;
}

// ---------------------------------------------------------------- tests
int main() {
    {   // 4-op chain: A->op0->B->op1->C->op2->D->op3->E
        std::vector<TensorReq> t{{100, 0, 0}, {200, 0, 1}, {150, 1, 2}, {50, 2, 3}, {10, 3, 3}};
        assert(lower_bound_bytes(t) == 350);                   // op1: B + C
        Plan p = plan_greedy_by_size(t, 1);
        assert(plan_is_valid(t, p, 1) && p.peak == 350);      // optimal here
        assert(p.offset[1] == 0 && p.offset[2] == 200 && p.offset[0] == 200 && p.offset[3] == 0);
        Plan q = plan_greedy_by_size(t, 16);
        assert(plan_is_valid(t, q, 16) && q.peak == 358);     // 200 -> 208 alignment padding
    }
    {   // edge cases: empty, single, all overlapping (= sum), none overlapping (= max)
        assert(plan_greedy_by_size({}, 16).peak == 0 && lower_bound_bytes({}) == 0);
        std::vector<TensorReq> one{{64, 0, 5}};
        assert(plan_greedy_by_size(one, 16).peak == 64);
        std::vector<TensorReq> all{{32, 0, 9}, {64, 2, 3}, {16, 3, 7}};
        Plan pa = plan_greedy_by_size(all, 16);
        assert(plan_is_valid(all, pa, 16) && pa.peak == 112 && lower_bound_bytes(all) == 112);
        std::vector<TensorReq> seq{{32, 0, 0}, {64, 1, 1}, {16, 2, 2}};
        Plan ps = plan_greedy_by_size(seq, 16);
        assert(plan_is_valid(seq, ps, 16) && ps.peak == 64);
    }
    {   // random graphs: always valid, never below the bound, report the gap
        std::uint32_t s = 2024;
        auto rnd = [&](std::uint32_t m) { s = s * 1103515245u + 12345u; return (s >> 16) % m; };
        std::size_t sum_peak = 0, sum_lb = 0, sum_naive = 0, optimal = 0;
        const int trials = 2000;
        for (int trial = 0; trial < trials; ++trial) {
            const int ops = 1 + static_cast<int>(rnd(30));
            std::vector<TensorReq> t(1 + rnd(40));
            std::size_t naive = 0;
            for (auto& x : t) {
                x.first_op = static_cast<int>(rnd(static_cast<std::uint32_t>(ops)));
                x.last_op = x.first_op + static_cast<int>(rnd(6));   // short, activation-like lifetimes
                x.size = 1 + rnd(4096);
                naive += align_up(x.size, 16);
            }
            Plan p = plan_greedy_by_size(t, 16);
            const std::size_t lb = lower_bound_bytes(t);
            assert(plan_is_valid(t, p, 16));
            assert(p.peak >= lb && p.peak <= naive);
            sum_peak += p.peak; sum_lb += lb; sum_naive += naive; optimal += (p.peak == lb);
        }
        std::printf("greedy/lower-bound = %.3f, greedy/naive = %.3f, hit bound in %zu/%d cases\n",
                    double(sum_peak) / double(sum_lb), double(sum_peak) / double(sum_naive), optimal, trials);
    }
    std::puts("ok");
}
```

Sample output (random graphs, 16 B alignment):
```
greedy/lower-bound = 1.024, greedy/naive = 0.470, hit bound in 137/2000 cases
```
Greedy lands within ~2.4% of the bound on average and needs under half of the "every tensor gets its own buffer"
layout. It rarely hits the bound *exactly* partly because the bound ignores alignment padding.

Chain example from the test (alignment 1):
```
offset   0        50  ...     200        350
op0      [ B (200) ................ ][ A (100) ]
op1      [ B (200) ................ ][ C (150) ......... ]
op2      [ D (50) ]                  [ C (150) ......... ]
op3      [ D (50) ][E(10)]
peak = 350 = lower bound (op1: B + C)
```

## Complexity & bytes moved
- Sort O(n log n); placement O(n^2) (each tensor scans placed ones) plus O(n) insertion; bound O(n + T).
  n = 200 tensors is ~40k cheap comparisons - instant even on the MCU at init.
- Output: one `size_t` offset per tensor. A production plan stores it as `uint32_t` in flash with the model.
- No bytes are moved at runtime; the win is RAM footprint (often 2x+ vs naive for deep, narrow CNNs).

## Pitfalls
- Using half-open lifetimes by accident: if `last_op` is exclusive, an op's input and output would be allowed to
  alias and the kernel would overwrite its own input mid-computation.
- Aligning the candidate offset but checking the gap with the unaligned end (or vice versa): recompute
  `align_up(end)` before the fit test, as done above.
- Graph inputs/outputs that must persist (e.g. output read by the app after `Invoke()`), variable tensors (RNN
  state) and scratch buffers: extend their lifetime to the whole graph or allocate them outside the planned region.
- `size_t` overflow when summing sizes on 16-bit targets; the bound uses `long long` for the difference array.
- Letting the planner's output drift from the executed op order (a scheduler that reorders ops invalidates the plan).

## Interview angle / follow-ups
- *How does TFLM do it?* `GreedyMemoryPlanner` sorts by size, then for each buffer walks a linked list of placed
  buffers ordered by offset, skipping ones whose time ranges don't overlap, and takes the first gap - exactly this.
  It also accepts *offline-planned* offsets embedded in the model metadata.
- *Can you beat greedy?* Try several orderings (by size, by lifetime length, by size x lifetime) and keep the best;
  or solve small graphs optimally with ILP/CP-SAT offline. Operator *reordering* (scheduling) matters more: for
  branchy graphs, the execution order changes the live set itself.
- *In-place ops?* Elementwise ops (ReLU, add) can write into their input if it dies at that op - model it by
  letting output share the input's offset, which removes one live tensor at that op.
- *Memory tiling?* When even the bound exceeds SRAM, split big ops into tiles (see
  [D14 ping-pong](./d14-ping-pong-double-buffer.md)) so intermediate tensors become smaller - the planner then works
  on tile-sized buffers.
- *What about fragmentation?* There is none at runtime: offsets are fixed, which is precisely why planned arenas beat
  `malloc` on devices.
