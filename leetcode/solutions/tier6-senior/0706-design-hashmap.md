# 706. Design HashMap

**Difficulty:** Easy · **Pattern:** Hashing - open addressing, linear probing, tombstones · **Link:** [LeetCode 706](https://leetcode.com/problems/design-hashmap/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Implement an int-to-int map with `put` (insert or overwrite), `get` (value or -1), and `remove`, without
using a library hash table. Keys and values are in `[0, 1e6]`, at most `1e4` calls.
Example: `put(1,1) put(2,2) get(1)=1 get(3)=-1 put(2,1) get(2)=1 remove(2) get(2)=-1`.

## Key insight
- The "Easy" answer is `int table[1000001]` (4 MB) or chaining with `std::list` buckets. A senior answer is
  a **fixed-memory, heap-free** table sized from the stated bound: <= 1e4 live keys -> 16384 slots.
- **Open addressing + linear probing:** keys live in flat arrays; a lookup walks consecutive slots from
  the hash position until it finds the key or an EMPTY slot. Consecutive slots = cache-line friendly.
- **Deletion needs tombstones:** marking a removed slot EMPTY would cut the probe chain and hide keys
  inserted after it. A TOMB slot is skipped by lookups and reused by inserts.
- Tombstones fill the table over time, so when `live + tombstones` hits the fill limit, **purge in place**
  (no second buffer): re-seat every live key at the first non-FULL slot of its probe path.

## Solution (C++, LeetCode signature)
The table is already the embedded version: fixed capacity, SoA layout, no allocation, `put` reports
"full" instead of growing.
```cpp
#include <array>
#include <bit>
#include <cstddef>
#include <cstdint>
#include <utility>

// Fixed-capacity open-addressing map: linear probing, tombstones, no heap.
// Invariant: used + tombs <= kMaxFill < Cap, so every probe loop meets an EMPTY slot.
template <std::size_t Cap>
class FixedHashMap {
    static_assert(std::has_single_bit(Cap) && Cap >= 8, "power-of-two capacity");
    enum : uint8_t { EMPTY, FULL, TOMB, MOVE };   // MOVE is only used inside purge()
    static constexpr std::size_t kMaxFill = Cap - Cap / 8;   // 87.5% incl. tombstones
    static constexpr int kShift = 32 - std::countr_zero(Cap);

    std::array<uint8_t, Cap> state{};
    std::array<uint32_t, Cap> keys{};
    std::array<int32_t, Cap> vals{};
    std::size_t used = 0, tombs = 0;

    // Fibonacci hashing: multiply by 2^32/phi, keep the top bits (good spread for sequential ids).
    static std::size_t home(uint32_t k) { return static_cast<uint32_t>(k * 2654435769u) >> kShift; }
    static std::size_t next(std::size_t i) { return (i + 1) & (Cap - 1); }

    // Rebuild in place, dropping all tombstones. Every entry ends at the first non-FULL slot
    // of its probe sequence, and FULL slots never change again, so all probe paths stay valid.
    void purge() {
        for (auto& s : state) s = (s == FULL) ? MOVE : EMPTY;
        for (std::size_t i = 0; i < Cap; ++i) {
            while (state[i] == MOVE) {
                std::size_t t = home(keys[i]);
                while (state[t] == FULL) t = next(t);
                if (t == i) { state[i] = FULL; break; }
                if (state[t] == EMPTY) {                       // move and free slot i
                    keys[t] = keys[i]; vals[t] = vals[i];
                    state[t] = FULL; state[i] = EMPTY;
                } else {                                       // t is MOVE: swap, redo slot i
                    std::swap(keys[t], keys[i]); std::swap(vals[t], vals[i]);
                    state[t] = FULL;
                }
            }
        }
        tombs = 0;
    }

public:
    // Returns false only when the table is full of live keys.
    bool put(uint32_t key, int32_t value) {
        std::size_t i = home(key), grave = Cap;
        for (; state[i] != EMPTY; i = next(i)) {
            if (state[i] == FULL && keys[i] == key) { vals[i] = value; return true; }
            if (state[i] == TOMB && grave == Cap) grave = i;   // remember first reusable slot
        }
        if (grave != Cap) { i = grave; --tombs; }              // reuse a tombstone: fill unchanged
        else if (used + tombs + 1 > kMaxFill) {
            if (tombs == 0) return false;
            purge();
            return put(key, value);                           // one retry: tombs is now 0
        }
        state[i] = FULL; keys[i] = key; vals[i] = value; ++used;
        return true;
    }

    const int32_t* find(uint32_t key) const {
        for (std::size_t i = home(key); state[i] != EMPTY; i = next(i))
            if (state[i] == FULL && keys[i] == key) return &vals[i];
        return nullptr;
    }

    bool erase(uint32_t key) {
        for (std::size_t i = home(key); state[i] != EMPTY; i = next(i))
            if (state[i] == FULL && keys[i] == key) {
                // A tombstone, not EMPTY: later keys in this cluster must stay reachable.
                state[i] = TOMB; --used; ++tombs;
                return true;
            }
        return false;
    }

    std::size_t size() const { return used; }
    std::size_t tombstones() const { return tombs; }
};

class MyHashMap {
    // <= 1e4 calls => <= 1e4 live keys; 16384 slots keeps live load <= 61%. ~144 KB, no heap.
    FixedHashMap<16384> map;

public:
    MyHashMap() = default;
    void put(int key, int value) { map.put(static_cast<uint32_t>(key), value); }
    int get(int key) {
        const int32_t* v = map.find(static_cast<uint32_t>(key));
        return v ? *v : -1;
    }
    void remove(int key) { map.erase(static_cast<uint32_t>(key)); }
};
```

## Complexity
- Expected O(1) per op at bounded load. Linear probing's expected probes for a successful search are
  ~(1 + 1/(1-a))/2 and for a miss ~(1 + 1/(1-a)^2)/2: at a = 0.5 that is 1.5 / 2.5, at a = 0.875 about
  4.5 / 32.5 - which is why the fill cap (tombstones count toward it!) matters.
- Purge: O(Cap) amortized over the >= Cap/8 operations that created the tombstones.
- Memory: 9 bytes/slot here (1 state + 4 key + 4 value) -> 144 KB fixed. SoA keeps the `state` scan dense;
  on a tight MCU pack state into spare key bits (e.g. reserved key values for EMPTY/TOMB) -> 8 bytes/slot.

## Pitfalls
- Setting a deleted slot to EMPTY breaks lookups of later keys in the same cluster (the classic bug).
- An insert must scan past tombstones to check the key does not already exist further along *before*
  reusing the first tombstone - otherwise you create duplicates.
- Never let the table become 100% FULL+TOMB: a miss would probe forever. The fill cap guarantees an EMPTY.
- `key % Cap` with sequential ids is fine, but with strided keys (multiples of Cap) everything collides;
  Fibonacci (multiplicative) hashing spreads them. Keep Cap a power of two so the mask replaces `%`.
- `k * 2654435769u` must be done in unsigned 32-bit (wraparound is the point); in signed int it is UB.
- 144 KB objects do not belong on an MCU stack - static storage or a pool.

## Interview angle (senior)
- **Why no `std::unordered_map` on device:** a heap node per element (fragmentation, non-deterministic
  latency, 32+ bytes overhead per entry on 64-bit), bucket rehash spikes, and exceptions on OOM. Fixed
  open addressing gives a hard memory bound and bounded worst-case probe length at a known load.
- **Where maps appear in embedded AI:** op-code -> kernel registration tables (better: a `constexpr`
  sorted array + binary search, or a perfect hash generated offline), tensor-id -> buffer offset, token
  -> id vocab lookup in on-device NLP (perfect hashing or a trie in flash), sensor-id -> ring buffer.
- **Load factor discussion:** linear probing at <= 0.5-0.7 is fastest in practice (prefetch-friendly);
  quadratic/double hashing reduces primary clustering but loses locality; Robin Hood hashing bounds
  probe-length variance; backward-shift deletion (move later cluster entries back) avoids tombstones
  entirely for linear probing.
- **Follow-up: concurrency?** Single-writer/multi-reader with a seqlock or per-slot versioning; a
  lock-free insert-only table with CAS on the key word is a common ISR-safe design.
- **Follow-up: keys known at build time?** Generate a minimal perfect hash (or just a sorted `constexpr`
  table) and put it in flash: zero RAM, zero collisions.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <memory>
#include <random>
#include <unordered_map>

int main() {
    auto m = std::make_unique<MyHashMap>();   // 144 KB: keep it off the test's stack
    m->put(1, 1); m->put(2, 2);
    assert(m->get(1) == 1 && m->get(3) == -1);
    m->put(2, 1);
    assert(m->get(2) == 1);
    m->remove(2);
    assert(m->get(2) == -1);
    m->remove(12345);                          // removing a missing key is a no-op
    m->put(0, 0); m->put(1000000, 7);
    assert(m->get(0) == 0 && m->get(1000000) == 7);

    // Small table vs std::unordered_map: forces long clusters, tombstone reuse, purges, "full".
    std::mt19937 rng(99);
    FixedHashMap<64> f;
    std::unordered_map<uint32_t, int32_t> ref;
    int purged = 0, rejected = 0;
    for (int it = 0; it < 200000; ++it) {
        const uint32_t k = rng() % 120;
        const int op = static_cast<int>(rng() % 3);
        if (op == 0) {
            const std::size_t tb = f.tombstones();
            const bool ok = f.put(k, it);
            if (ok) ref[k] = it; else ++rejected;
            if (!ok) assert(!ref.count(k) && ref.size() == 56);   // only fails when 56 live
            if (f.tombstones() == 0 && tb > 1) ++purged;
        } else if (op == 1) {
            assert(f.erase(k) == (ref.erase(k) == 1));
        } else {
            const int32_t* v = f.find(k);
            auto r = ref.find(k);
            assert((v == nullptr) == (r == ref.end()));
            if (v) assert(*v == r->second);
        }
        assert(f.size() == ref.size());
    }
    assert(purged > 0 && rejected > 0);
    puts("ok");
}
```
