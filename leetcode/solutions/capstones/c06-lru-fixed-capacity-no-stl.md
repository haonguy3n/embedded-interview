# Capstone 6: Fixed-capacity LRU cache without STL containers or heap

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [LeetCode 146 version](../tier3-systems-memory/0146-lru-cache.md)

## Task
Implement an LRU cache with `get` and `put` in O(1), but for a real-time embedded target: capacity fixed at
compile time, no `std::list`, no `std::unordered_map`, no dynamic allocation at all. Use an array-backed doubly
linked list with small integer indices and an open-addressing hash table from key to slot. Prove it matches the
textbook implementation with randomized differential testing.

## Clarifying questions to ask first
- Key/value types and sizes? (Here: `uint32_t` keys, `int32_t` values; think tensor-id -> buffer offset, or
  a KV-cache page table / tile cache on an NPU.)
- Capacity known at compile time? Upper bound (decides int16 vs int32 indices)?
- Do we need `erase`/invalidate? Should `put` on an existing key count as a use (yes, standard)?
- Single-threaded, or accessed from an ISR / multiple cores? (Locking or a lock-free design changes everything.)
- Is worst-case latency important (hard real-time) or average? Open addressing has O(1) *expected* probes.
- Can keys be adversarial (hash flooding)? Usually not on a device; matters for the hash choice.

## Constraints / assumptions
- `Cap <= 32767` so node links fit in `int16_t` (`-1` = nil). Halves link overhead vs pointers on 32-bit and 4x on 64-bit.
- Hash table size = next power of two >= `2*Cap` -> load factor <= 0.5, short probe sequences, and an empty slot
  always exists so probing terminates.
- The whole cache is one object with a known `sizeof`; place it in static storage, TCM, or a pool.

## Approach
```
 table_[kTable] (open addressing)          nodes_[Cap] (array-backed doubly linked list)
 +----+----+----+----+----+                 idx:  0        1        2        3
 | -1 |  2 | -1 |  0 |  1 | ...             key:  17       42       99       --
 +----+----+----+----+----+                 prev: 2        0        -1       free
   hash(key) -> probe -> node index         next: 1        -1       0        -1
                                            head_ = 2 (MRU) ... tail_ = 1 (LRU), free_ = 3
```
1. **List**: nodes live in a fixed array; `prev`/`next` are `int16_t` indices. `head_` = MRU, `tail_` = LRU.
   `unlink` and `push_front` are the usual O(1) pointer surgery, with `-1` standing in for `nullptr`.
   Unused nodes form a free list threaded through `next` (only needed because we support `erase`).
2. **Hash table**: `int16_t table_[kTable]`, each entry a node index or `-1`. The key itself is stored once, in
   the node - the table is just 2 bytes per slot. Linear probing (cache friendly: a probe run is contiguous).
   Fibonacci hashing (`key * 2^64/phi`, take the top bits) spreads sequential and power-of-two-strided keys.
3. **Deletion without tombstones - backward shift**: after emptying slot `hole`, walk the rest of the probe run;
   an entry at `j` whose home is `h` may move into `hole` iff its displacement `(j - h) mod T` is at least
   `(j - hole) mod T` (i.e. `hole` lies on its probe path). Move it, make `j` the new hole, continue until an
   empty slot. Tombstones would work too, but they accumulate in an LRU (every eviction deletes) and slowly
   degrade every lookup until a rehash - which is unbounded work at an unpredictable time.
4. **get**: probe -> if found, move node to front, return value.
   **put**: if present, update + move to front; else take a free node, or, when full, recycle the tail node:
   erase its key from the table, unlink it, overwrite key/value, push front, insert into the table.

## Code
```cpp
// lru_fixed.cpp - LRU cache with compile-time capacity: no std::list, no heap.
// Array-backed doubly linked list (int16 indices) + open-addressing hash table
// (linear probing, backward-shift deletion - no tombstones).
// g++ -std=c++20 -Wall -Wextra -O2 lru_fixed.cpp && ./a.out
#include <cassert>
#include <cstdint>
#include <cstdio>
#include <list>
#include <random>
#include <unordered_map>
#include <utility>

constexpr int next_pow2(int x) { int p = 1; while (p < x) p <<= 1; return p; }
constexpr int log2_exact(int x) { int l = 0; while ((1 << l) < x) ++l; return l; }

template <int Cap, typename Key = uint32_t, typename Value = int32_t>
class LruCache {
    static_assert(Cap >= 1 && Cap <= 32767, "node indices are int16_t, -1 = nil");
    static constexpr int kTable = next_pow2(2 * Cap);  // load factor <= 0.5
    static constexpr int kBits = log2_exact(kTable);
    static constexpr int16_t kNil = -1;

    struct Node { Key key; Value val; int16_t prev, next; };
    Node nodes_[Cap];
    int16_t table_[kTable];   // hash position -> node index, or kNil
    int16_t head_ = kNil;     // most recently used
    int16_t tail_ = kNil;     // least recently used
    int16_t free_ = kNil;     // free list threaded through Node::next
    int16_t size_ = 0;

    static unsigned home(Key k) {  // Fibonacci hashing: top kBits of a 64-bit multiply
        const uint64_t h = static_cast<uint64_t>(k) * 0x9E3779B97F4A7C15ull;
        return kBits == 0 ? 0u : static_cast<unsigned>(h >> (64 - kBits));
    }
    // Returns table position holding key, or kNil. Load factor <= 0.5 => an empty slot always exists.
    int find_pos(Key k) const {
        for (unsigned i = home(k);; i = (i + 1) & (kTable - 1)) {
            if (table_[i] == kNil) return kNil;
            if (nodes_[table_[i]].key == k) return static_cast<int>(i);
        }
    }
    void table_insert(Key k, int16_t idx) {
        unsigned i = home(k);
        while (table_[i] != kNil) i = (i + 1) & (kTable - 1);
        table_[i] = idx;
    }
    // Backward-shift deletion (Knuth 6.4 Algorithm R): pull later entries of the
    // probe run back into the hole if that keeps them reachable from their home.
    void table_erase_at(unsigned hole) {
        constexpr unsigned mask = kTable - 1;
        for (unsigned j = (hole + 1) & mask; table_[j] != kNil; j = (j + 1) & mask) {
            const unsigned h = home(nodes_[table_[j]].key);
            // displacement of entry j from its home >= distance hole->j  => may move to hole
            if (((j - h) & mask) >= ((j - hole) & mask)) {
                table_[hole] = table_[j];
                hole = j;
            }
        }
        table_[hole] = kNil;
    }
    void unlink(int16_t i) {
        Node& n = nodes_[i];
        (n.prev != kNil ? nodes_[n.prev].next : head_) = n.next;
        (n.next != kNil ? nodes_[n.next].prev : tail_) = n.prev;
    }
    void push_front(int16_t i) {
        nodes_[i].prev = kNil;
        nodes_[i].next = head_;
        (head_ != kNil ? nodes_[head_].prev : tail_) = i;
        head_ = i;
    }

public:
    LruCache() {
        for (auto& t : table_) t = kNil;
        for (int i = 0; i < Cap; ++i) nodes_[i].next = static_cast<int16_t>(i + 1 < Cap ? i + 1 : kNil);
        free_ = 0;
    }
    int size() const { return size_; }
    static constexpr int capacity() { return Cap; }

    // O(1) expected: probe + relink. Marks key as most recently used.
    bool get(Key k, Value& out) {
        const int pos = find_pos(k);
        if (pos == kNil) return false;
        const int16_t i = table_[pos];
        if (i != head_) { unlink(i); push_front(i); }
        out = nodes_[i].val;
        return true;
    }

    // Insert or update. Returns true if an entry was evicted.
    bool put(Key k, Value v) {
        const int pos = find_pos(k);
        if (pos != kNil) {
            const int16_t i = table_[pos];
            nodes_[i].val = v;
            if (i != head_) { unlink(i); push_front(i); }
            return false;
        }
        bool evicted = false;
        int16_t i;
        if (free_ != kNil) {             // take a free slot
            i = free_;
            free_ = nodes_[i].next;
            ++size_;
        } else {                         // full: recycle the LRU slot
            i = tail_;
            table_erase_at(static_cast<unsigned>(find_pos(nodes_[i].key)));
            unlink(i);
            evicted = true;
        }
        nodes_[i].key = k;
        nodes_[i].val = v;
        push_front(i);
        table_insert(k, i);
        return evicted;
    }

    bool erase(Key k) {
        const int pos = find_pos(k);
        if (pos == kNil) return false;
        const int16_t i = table_[pos];
        table_erase_at(static_cast<unsigned>(pos));
        unlink(i);
        nodes_[i].next = free_;
        free_ = i;
        --size_;
        return true;
    }

    // Debug: list and table agree, every key reachable, sizes consistent.
    bool check_invariants() const {
        int n = 0;
        int16_t prev = kNil;
        for (int16_t i = head_; i != kNil; prev = i, i = nodes_[i].next, ++n) {
            if (nodes_[i].prev != prev || n > Cap) return false;
            const int pos = find_pos(nodes_[i].key);
            if (pos == kNil || table_[pos] != i) return false;
        }
        int used = 0;
        for (auto t : table_) used += t != kNil;
        return prev == tail_ && n == size_ && used == size_;
    }

    // Iterate MRU -> LRU (for tests / debugging).
    template <typename F> void for_each(F&& f) const {
        for (int16_t i = head_; i != kNil; i = nodes_[i].next) f(nodes_[i].key, nodes_[i].val);
    }
};

// ---------------------------------------------------------------------------
// Reference: textbook std::list + std::unordered_map (allocates on every insert).
// ---------------------------------------------------------------------------
class RefLru {
    int cap_;
    std::list<std::pair<uint32_t, int32_t>> l_;
    std::unordered_map<uint32_t, std::list<std::pair<uint32_t, int32_t>>::iterator> m_;
public:
    explicit RefLru(int cap) : cap_(cap) {}
    bool get(uint32_t k, int32_t& v) {
        auto it = m_.find(k);
        if (it == m_.end()) return false;
        l_.splice(l_.begin(), l_, it->second);
        v = it->second->second;
        return true;
    }
    bool put(uint32_t k, int32_t v) {
        if (auto it = m_.find(k); it != m_.end()) {
            it->second->second = v;
            l_.splice(l_.begin(), l_, it->second);
            return false;
        }
        bool ev = false;
        if (static_cast<int>(l_.size()) == cap_) { m_.erase(l_.back().first); l_.pop_back(); ev = true; }
        l_.emplace_front(k, v);
        m_[k] = l_.begin();
        return ev;
    }
    bool erase(uint32_t k) {
        auto it = m_.find(k);
        if (it == m_.end()) return false;
        l_.erase(it->second);
        m_.erase(it);
        return true;
    }
    int size() const { return static_cast<int>(l_.size()); }
    const auto& order() const { return l_; }
};

template <int Cap>
static void fuzz(uint32_t key_range, int ops, unsigned seed) {
    LruCache<Cap> c;
    RefLru r(Cap);
    std::mt19937 rng(seed);
    std::uniform_int_distribution<uint32_t> K(0, key_range - 1);
    std::uniform_int_distribution<int> Op(0, 9);
    for (int t = 0; t < ops; ++t) {
        const uint32_t k = K(rng);
        const int op = Op(rng);
        if (op < 5) {                                    // 50% get
            int32_t a = -1, b = -2;
            const bool ha = c.get(k, a), hb = r.get(k, b);
            assert(ha == hb);
            if (ha) assert(a == b);
        } else if (op < 9) {                             // 40% put
            const int32_t v = static_cast<int32_t>(rng());
            assert(c.put(k, v) == r.put(k, v));
        } else {                                         // 10% erase
            assert(c.erase(k) == r.erase(k));
        }
        assert(c.size() == r.size());
        if (t % 64 == 0) {
            assert(c.check_invariants());
            auto it = r.order().begin();                 // same MRU -> LRU order
            c.for_each([&](uint32_t key, int32_t val) {
                assert(it->first == key && it->second == val);
                ++it;
            });
        }
    }
    assert(c.check_invariants());
}

int main() {
    // Classic LeetCode 146 sequence, capacity 2.
    {
        LruCache<2> c;
        int32_t v;
        c.put(1, 1); c.put(2, 2);
        assert(c.get(1, v) && v == 1);       // order: 1, 2
        assert(c.put(3, 3));                  // evicts 2
        assert(!c.get(2, v));
        assert(c.put(4, 4));                  // evicts 1
        assert(!c.get(1, v));
        assert(c.get(3, v) && v == 3);
        assert(c.get(4, v) && v == 4);
        assert(!c.put(4, 40) && c.get(4, v) && v == 40);  // update, no eviction
        assert(c.erase(3) && !c.erase(3) && c.size() == 1);
        assert(!c.put(5, 5) && c.size() == 2);            // reuses the freed slot
        assert(c.check_invariants());
    }
    // Capacity 1 edge case.
    {
        LruCache<1> c;
        int32_t v;
        assert(!c.put(7, 1));
        assert(c.put(8, 2));
        assert(!c.get(7, v) && c.get(8, v) && v == 2);
    }
    // Keys that collide in the table (multiples of a large power of two) stress probing + deletion.
    {
        LruCache<8> c;
        for (uint32_t i = 0; i < 100; ++i) { c.put(i << 20, static_cast<int32_t>(i)); assert(c.check_invariants()); }
        int32_t v;
        for (uint32_t i = 92; i < 100; ++i) assert(c.get(i << 20, v) && v == static_cast<int32_t>(i));
    }
    // Randomized differential tests against std::list + unordered_map.
    fuzz<1>(4, 20000, 1);
    fuzz<2>(5, 20000, 2);
    fuzz<7>(16, 50000, 3);
    fuzz<64>(100, 50000, 4);
    fuzz<64>(1u << 30, 20000, 5);     // mostly misses
    fuzz<1000>(3000, 100000, 6);
    static_assert(sizeof(LruCache<1000>) <= 1000 * 12 + 2048 * 2 + 16);
    std::printf("sizeof(LruCache<1000>) = %zu bytes, no heap\nok\n", sizeof(LruCache<1000>));
}
```

## Complexity & bytes moved
- `get`/`put`/`erase`: O(1) expected - one probe run (average ~1.5 probes at load 0.5 for hits, ~2.5 for misses
  with linear probing) + constant list relinking. Worst case O(probe run length), bounded by the table size.
- Memory for `LruCache<1000>` (uint32 key, int32 value): nodes `1000 * 12` B + table `2048 * 2` B + header =
  16,104 B, fixed. The `std::list + unordered_map` version costs ~ 3 heap blocks per entry (list node 32 B,
  hash node 24-32 B, bucket array) - roughly 70-80 B per entry on 64-bit, plus allocator overhead and fragmentation.
- Cache behavior: a lookup touches a 2-byte table slot and one 12-byte node; relinking touches up to 3 nodes
  (prev, next, old head). All within one contiguous 16 KB object - fits in L1 / TCM.

## Pitfalls
- Probing forever: the table must never be full (load factor <= 0.5 guarantees an empty slot).
- Naive deletion (just setting the slot to empty) breaks lookups for keys further along the probe run - the
  randomized differential test catches this immediately; the colliding-keys test targets it directly.
- Wrap-around in the backward-shift condition: compute distances modulo the table size (`& mask`), never compare
  raw indices.
- Evicting the tail *after* inserting the new key into the table (can overflow the table / evict the new key).
- Updating an existing key without moving it to the front; forgetting that `get` changes recency.
- `int16_t` overflow if `Cap > 32767` - enforced with `static_assert`.
- Capacity 1: head == tail == the only node; unlink/push_front must handle both ends (tested).
- Hash of `key & mask` with power-of-two strided keys (e.g. addresses aligned to 4 KiB) - everything lands in one
  run. Multiplicative (Fibonacci) hashing fixes that cheaply.

## Follow-ups a senior interviewer asks (with answers)
- **Why not tombstones?** They are simpler, but the LRU deletes on every eviction, so tombstones pile up, probe
  runs grow, and you eventually need a full rehash - a latency spike in a real-time loop. Backward shift keeps the
  table exactly as if the key had never been inserted, at the cost of a few extra moves per delete.
- **Worst-case guarantees for hard real-time?** Bound the probe length: use cuckoo hashing (O(1) worst-case
  lookup, 2 probes), or a small direct-mapped/set-associative table (hardware-cache style: N ways per set, LRU
  within the set via age bits) - fixed work per operation, slightly worse hit rate than true LRU.
- **Thread safety / ISR access?** Every `get` mutates the list, so even reads need the lock. Options: a spinlock
  or critical section around each op; sharding by hash (N independent caches); or approximate LRU (CLOCK:
  a reference bit per entry, set on hit, swept by a clock hand on eviction - hits become a single relaxed store).
- **Where does this appear in embedded AI?** Weight-tile caches when streaming weights from external flash/PSRAM,
  compiled-kernel caches, KV-cache page reuse in on-device LLMs, feature/embedding caches for repeated queries.
- **Large values?** Keep values out of the node (store an index into a separate value pool) so relinking stays
  cache friendly, or keep a hot/cold split: keys + links in one array, payloads in another (SoA).
- **Bigger capacity?** Switch to `int32_t` indices via a template parameter (`std::conditional_t` on `Cap`).
- **How did you test it?** Differential fuzzing against `std::list + unordered_map` on random get/put/erase mixes
  with small key ranges (many hits and evictions), huge key ranges (mostly misses), capacities 1, 2, 7, 64, 1000,
  and a periodic invariant check (list <-> table consistency, sizes, full MRU order) - plus ASan/UBSan.
