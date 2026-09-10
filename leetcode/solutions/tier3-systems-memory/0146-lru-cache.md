# 146. LRU Cache

**Difficulty:** Medium · **Pattern:** Hash map + doubly linked list (O(1) get/put/evict) · **Link:** [LeetCode 146](https://leetcode.com/problems/lru-cache/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Build a key-value cache with a fixed capacity where `get` returns the value (or -1) and `put` inserts or updates.
When a new key arrives and the cache is full, the entry that was used least recently is thrown out. Both operations
must be O(1) on average. Example: capacity 2, `put(1,1), put(2,2), get(1)=1, put(3,3)` evicts key 2, so `get(2)=-1`.

## Key insight
- Recency order = a **doubly linked list** (front = most recent). Moving a node to the front or unlinking the tail
  is O(1) given a pointer/iterator to it.
- Lookup = a **hash map from key to list node**. Together: O(1) everything.
- `std::list::splice` moves a node without invalidating iterators or allocating - the idiomatic C++ move-to-front.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <list>
#include <unordered_map>
#include <utility>
using namespace std;

class LRUCache {
public:
    explicit LRUCache(int capacity) : cap_(static_cast<size_t>(capacity)) { map_.reserve(cap_ * 2); }

    int get(int key) {
        auto it = map_.find(key);
        if (it == map_.end()) return -1;
        items_.splice(items_.begin(), items_, it->second);   // move to front, no realloc
        return it->second->second;
    }

    void put(int key, int value) {
        if (cap_ == 0) return;
        auto it = map_.find(key);
        if (it != map_.end()) {
            it->second->second = value;
            items_.splice(items_.begin(), items_, it->second);
            return;
        }
        if (items_.size() == cap_) {                           // evict LRU = back
            map_.erase(items_.back().first);
            items_.pop_back();
        }
        items_.emplace_front(key, value);
        map_[key] = items_.begin();
    }

private:
    size_t cap_;
    list<pair<int, int>> items_;                               // front = most recently used
    unordered_map<int, list<pair<int, int>>::iterator> map_;
};
```

## Embedded variant
No heap after construction, no per-node allocation, no pointer chasing across the heap: nodes live in a fixed
array and link by **16-bit indices**; the map is an **open-addressing** (linear probing) table of node indices with
backward-shift deletion (no tombstones, so probe lengths never degrade). Capacity is a compile-time constant, so
the whole cache is a static object with a known size in the linker map.

```cpp
namespace emb {
template <std::size_t Cap>
class FixedLru {
    static_assert(Cap > 0 && Cap < 0xFFFF, "16-bit node indices");
    static constexpr std::size_t kSlots = [] { std::size_t s = 1; while (s < 2 * Cap) s <<= 1; return s; }();
    static constexpr uint16_t kNil = 0xFFFF, kHead = Cap;     // node[Cap] = list sentinel
    struct Node { int32_t key, val; uint16_t prev, next; };
    Node node_[Cap + 1];
    uint16_t table_[kSlots];                                  // node index or kNil; load factor <= 0.5
    uint16_t size_ = 0;

    static std::size_t home(int32_t k) { return (static_cast<uint32_t>(k) * 2654435769u) & (kSlots - 1); }
    std::size_t find_slot(int32_t k) const {                  // slot holding k, or the empty slot where it goes
        std::size_t s = home(k);
        while (table_[s] != kNil && node_[table_[s]].key != k) s = (s + 1) & (kSlots - 1);
        return s;
    }
    void erase_slot(std::size_t i) {                          // backward-shift delete for linear probing
        for (std::size_t j = i;;) {
            j = (j + 1) & (kSlots - 1);
            if (table_[j] == kNil) break;
            const std::size_t h = home(node_[table_[j]].key);
            if (((j - h) & (kSlots - 1)) >= ((j - i) & (kSlots - 1))) {   // entry j may move back to i
                table_[i] = table_[j];
                i = j;
            }
        }
        table_[i] = kNil;
    }
    void unlink(uint16_t n) { node_[node_[n].prev].next = node_[n].next; node_[node_[n].next].prev = node_[n].prev; }
    void push_front(uint16_t n) {
        node_[n].prev = kHead; node_[n].next = node_[kHead].next;
        node_[node_[kHead].next].prev = n; node_[kHead].next = n;
    }

public:
    FixedLru() {
        node_[kHead].prev = node_[kHead].next = kHead;
        for (auto& t : table_) t = kNil;
    }
    bool get(int32_t k, int32_t* out) {
        const uint16_t n = table_[find_slot(k)];
        if (n == kNil) return false;
        unlink(n); push_front(n);
        *out = node_[n].val;
        return true;
    }
    // Returns true if an entry was evicted (lets the caller write back / release the evicted buffer).
    bool put(int32_t k, int32_t v, int32_t* evicted_key = nullptr) {
        std::size_t s = find_slot(k);
        if (table_[s] != kNil) { uint16_t n = table_[s]; node_[n].val = v; unlink(n); push_front(n); return false; }
        uint16_t n;
        bool ev = false;
        if (size_ == Cap) {
            n = node_[kHead].prev;                            // LRU tail, reuse its storage
            if (evicted_key) *evicted_key = node_[n].key;
            erase_slot(find_slot(node_[n].key));
            unlink(n);
            s = find_slot(k);                                 // deletion may have shifted entries
            ev = true;
        } else {
            n = size_++;
        }
        node_[n].key = k; node_[n].val = v;
        table_[s] = n;
        push_front(n);
        return ev;
    }
    std::size_t size() const { return size_; }
};
}  // namespace emb
```

## Complexity
- O(1) average per op for both. `std::` version: one heap node per entry (~40+ bytes with list+map overhead), two
  hash-table touches, pointer chasing.
- Fixed version for `Cap = 256`: nodes 12 B * 257 + table 2 B * 512 = ~4.1 KB, zero allocations, all in one
  contiguous block (a few cache lines per op). Probe length bounded by the 0.5 load factor.

## Pitfalls
- Forgetting to refresh recency on `put` of an existing key (it must also move to front).
- Evicting before checking whether the key already exists - you would evict needlessly at full capacity.
- Order of eviction: `pop_back()` first and then `map_.erase(items_.back().first)` erases the wrong key (or reads a
  destroyed node through a saved reference). Erase from the map first, then pop.
- Capacity 0: every put must be a no-op (the `std::` version guards it; the fixed one rejects it at compile time).
- Open addressing: naive "set slot empty" on delete breaks probe chains; use tombstones or backward shift.
- After eviction the probe sequence for the new key changed - recompute the slot.

## Interview angle (senior)
- **Where LRU lives in edge AI:** LLM KV-cache block eviction when context exceeds the budget (paged attention
  evicts/offloads blocks), caching weight tiles streamed from external flash/PSRAM into SRAM, caching compiled
  kernels / tuned configs, caching preprocessed frames. The "value" is usually a buffer handle, and eviction must
  return it so the caller can write back or free - hence `evicted_key`.
- *"Why not std::list on an MCU?"* Per-node `new` fragments the heap, has unbounded latency, and may be banned
  (MISRA / no-heap-after-init rules). Index-linked nodes in a static array give deterministic timing and a size
  known at link time; 16-bit indices halve the link overhead vs pointers on 32-bit, quarter it on 64-bit.
- *"Thread safety?"* Coarse mutex around get/put (get mutates recency, so a read lock is not enough); or shard by key
  hash; or approximate LRU (CLOCK / second-chance bit) which makes hits write-free - what OS page caches do.
- *"LRU is bad for scans"* (one big sequential pass flushes everything): mention LFU / 2Q / ARC, or pinning.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>
int main() {
    LRUCache c(2);
    c.put(1, 1); c.put(2, 2);
    assert(c.get(1) == 1);
    c.put(3, 3);                         // evicts 2
    assert(c.get(2) == -1);
    c.put(4, 4);                         // evicts 1
    assert(c.get(1) == -1 && c.get(3) == 3 && c.get(4) == 4);
    c.put(3, 30);                        // update refreshes recency
    c.put(5, 5);                         // evicts 4
    assert(c.get(4) == -1 && c.get(3) == 30);
    LRUCache z(0);
    z.put(1, 1);
    assert(z.get(1) == -1);

    // fixed-capacity version vs std version under random load (small key space -> many hits & evictions)
    static emb::FixedLru<8> f;
    LRUCache ref(8);
    std::mt19937 rng(42);
    for (int it = 0; it < 200000; ++it) {
        const int k = static_cast<int>(rng() % 20) - 5;      // include negative keys
        if (rng() & 1) {
            int32_t v = 0;
            const int want = ref.get(k);
            const bool hit = f.get(k, &v);
            assert(hit == (want != -1) && (!hit || v == want));
        } else {
            const int v = static_cast<int>(rng() % 1000);
            ref.put(k, v);
            f.put(k, v);
        }
        assert(f.size() <= 8);
    }
    emb::FixedLru<1> one;
    int32_t ek = 0, v = 0;
    assert(!one.put(7, 70) && one.put(8, 80, &ek) && ek == 7 && !one.get(7, &v) && one.get(8, &v) && v == 80);
    puts("ok");
}
```
