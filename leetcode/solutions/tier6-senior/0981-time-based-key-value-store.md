# 981. Time Based Key-Value Store

**Difficulty:** Medium · **Pattern:** Hash map + binary search (upper_bound) · **Link:** [LeetCode 981](https://leetcode.com/problems/time-based-key-value-store/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Store multiple versions of a string value per key, each tagged with a timestamp. `get(key, t)` returns
the value from the latest `set` whose timestamp is `<= t`, or `""` if none. Timestamps passed to `set`
are strictly increasing.
Example: `set(foo,bar,1) get(foo,3)="bar" set(foo,bar2,4) get(foo,4)="bar2" get(foo,3)="bar"`.

## Key insight
- Because timestamps arrive in increasing order, each key's history is an append-only **sorted** array -
  no tree, no sort.
- A query is "last element <= t" = `upper_bound(t) - 1`. If `upper_bound` returns the beginning, nothing
  qualifies.
- Same pattern as a time-series lookup: sample-and-hold value at time `t`, the core of sensor fusion
  alignment.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <string>
#include <unordered_map>
#include <utility>
#include <vector>

class TimeMap {
    // Per key: (timestamp, value) in increasing timestamp order. The problem guarantees
    // set() timestamps are strictly increasing, so push_back keeps each vector sorted.
    std::unordered_map<std::string, std::vector<std::pair<int, std::string>>> data;

public:
    TimeMap() = default;

    void set(std::string key, std::string value, int timestamp) {
        data[std::move(key)].emplace_back(timestamp, std::move(value));
    }

    std::string get(std::string key, int timestamp) {
        const auto it = data.find(key);
        if (it == data.end()) return "";
        const auto& v = it->second;
        // First entry with time > timestamp; the one before it is the answer.
        const auto ub = std::upper_bound(v.begin(), v.end(), timestamp,
                                         [](int t, const auto& e) { return t < e.first; });
        return ub == v.begin() ? "" : std::prev(ub)->second;
    }
};
```

## Embedded variant
A device keeps only the last N samples per sensor, in a ring buffer, with wrapping 32-bit timestamps.
Binary search runs over *logical* indices mapped onto the ring:
```cpp
#include <cstddef>
#include <cstdint>

// Embedded variant: "what was the sensor reading at time t?" over a fixed ring buffer of
// the last N samples (e.g. to align IMU samples with a camera frame timestamp before
// fusion). Timestamps are uint32 milliseconds that wrap every ~49.7 days, so compare them
// relative to the oldest sample (valid while the buffered span is < 2^31 ms).
template <std::size_t N>
class SampleLog {
    static_assert(N > 0);
    uint32_t ts[N]{};
    int16_t val[N]{};
    std::size_t head = 0, count = 0;           // head: index of the oldest sample

    std::size_t phys(std::size_t logical) const { return (head + logical) % N; }

public:
    void push(uint32_t t, int16_t v) {         // t must be non-decreasing (mod 2^32)
        if (count == N) { head = (head + 1) % N; --count; }   // overwrite the oldest
        const std::size_t i = phys(count);
        ts[i] = t; val[i] = v; ++count;
    }

    // Latest sample with timestamp <= t. False if empty or t precedes the oldest sample.
    bool at(uint32_t t, int16_t& out) const {
        if (count == 0) return false;
        const uint32_t base = ts[head];
        const int32_t d = static_cast<int32_t>(t - base);    // wrap-safe signed distance
        if (d < 0) return false;
        const uint32_t q = static_cast<uint32_t>(d);
        std::size_t lo = 0, hi = count;         // upper_bound over logical indices
        while (lo < hi) {
            const std::size_t mid = lo + (hi - lo) / 2;
            if (ts[phys(mid)] - base <= q) lo = mid + 1; else hi = mid;
        }
        out = val[phys(lo - 1)];                // lo >= 1 because ts[head] - base == 0 <= q
        return true;
    }
};
```

## Complexity
- `set`: O(1) amortized (+ string hashing/moving). `get`: O(log m) for m versions of the key + key hash.
- Space O(total sets). The vector of pairs is contiguous: binary search touches ~log2(m) cache lines;
  for hot keys an Eytzinger (BFS-order) layout makes it prefetch-friendly.
- Ring variant: O(log N) per query, O(1) push, fixed `N * 6` bytes (plus padding if you use AoS).

## Pitfalls
- `lower_bound` instead of `upper_bound` returns the first entry `>= t`; with an exact match it works, but
  for `t` between entries you get the *next* value - off by one in time.
- `std::prev(begin())` is UB: check for `ub == begin()` first.
- `data[key]` in `get` inserts an empty entry for unknown keys (memory growth on misses); use `find`.
- Taking `std::string` by value and not moving it costs an extra copy in `set`.
- Timestamps: `uint32` ms wraps after ~49.7 days of uptime; comparing raw values across the wrap breaks the
  sort order. Compare differences as `int32_t(a - b)` (wrap-safe while spans < 2^31).
- `%` in the ring index is a division on MCUs without a fast divider - make N a power of two and mask.

## Interview angle (senior)
- **Sensor fusion / multimodal inference:** align IMU, audio, and camera streams before feeding a model:
  for each frame timestamp, fetch the latest IMU sample `<=` it (or interpolate between the two
  neighbours: `upper_bound` gives both). Exactly this query.
- **Follow-up: timestamps not monotonic (out-of-order packets)?** Insert with `upper_bound` + insert
  (O(m) shift) for a small reorder window, or buffer and sort before publishing - a jitter buffer.
- **Follow-up: memory bound?** Per-key ring buffers (as above) or downsampling older history
  (multi-resolution time series).
- **Follow-up: concurrent writer (ISR) and reader (task)?** Single-producer/single-consumer ring with
  atomic head/count and release/acquire ordering; the reader snapshots `head`/`count` and validates with a
  sequence counter (seqlock) so it never sees a half-written sample.
- **Follow-up: interpolate instead of hold?** Use the two samples around `t`, linear interpolation in
  fixed point: `v0 + (v1 - v0) * (t - t0) / (t1 - t0)` with a 64-bit intermediate.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <deque>
#include <random>

int main() {
    TimeMap tm;
    tm.set("foo", "bar", 1);
    assert(tm.get("foo", 1) == "bar");
    assert(tm.get("foo", 3) == "bar");
    tm.set("foo", "bar2", 4);
    assert(tm.get("foo", 4) == "bar2");
    assert(tm.get("foo", 5) == "bar2");
    assert(tm.get("foo", 3) == "bar");
    assert(tm.get("foo", 0) == "");            // before the first set
    assert(tm.get("nope", 10) == "");

    // Ring buffer vs. brute force, starting just before the uint32 wrap.
    std::mt19937 rng(4);
    SampleLog<8> log;
    std::deque<std::pair<uint32_t, int16_t>> ref;
    uint32_t t = 0xFFFFFF00u;
    int16_t v;
    assert(!log.at(t, v));
    for (int it = 0; it < 5000; ++it) {
        t += rng() % 50;                        // duplicates allowed (step 0)
        const int16_t x = static_cast<int16_t>(rng());
        log.push(t, x);
        ref.push_back({t, x});
        if (ref.size() > 8) ref.pop_front();
        const uint32_t q = t - (rng() % 500);   // may be older than the whole window
        bool want = false; int16_t wv = 0;
        for (auto& [rt, rv] : ref)
            if (static_cast<int32_t>(q - rt) >= 0) { want = true; wv = rv; }   // last with rt <= q
        const bool got = log.at(q, v);
        assert(got == want);
        if (got) assert(v == wv);
    }
    puts("ok");
}
```
