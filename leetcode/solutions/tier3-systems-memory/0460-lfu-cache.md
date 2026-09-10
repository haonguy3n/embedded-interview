# 460. LFU Cache

**Difficulty:** Hard · **Pattern:** Frequency buckets of LRU lists + min-frequency pointer · **Link:** [LeetCode 460](https://leetcode.com/problems/lfu-cache/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Design a fixed-capacity key-value cache whose eviction victim is the key with the fewest accesses; among keys tied on
access count, the least recently used one goes. `get` and `put` (insert or update) both count as a use, and both must
run in O(1) average time. Example: capacity 2, `put(1,1), put(2,2), get(1)` -> key 1 has count 2, key 2 count 1, so
`put(3,3)` evicts key 2.

## Key insight
- Keep one **LRU list per frequency** (`freq -> list of keys`, front = most recent) and a map
  `key -> {value, freq, iterator into its list}`.
- A use moves the key from bucket `f` to the front of bucket `f+1`: O(1) with `splice`.
- Track `minFreq`. It only changes in two ways: a brand-new key sets it to 1; a use that empties bucket `minFreq`
  increments it by exactly 1 (the key just moved there). So no search is ever needed.
- Eviction: back of bucket `minFreq`.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <list>
#include <unordered_map>
using namespace std;

class LFUCache {
    struct Entry { int value; int freq; list<int>::iterator pos; };
public:
    explicit LFUCache(int capacity) : cap_(capacity) {}

    int get(int key) {
        auto it = keys_.find(key);
        if (it == keys_.end()) return -1;
        touch(it->second);
        return it->second.value;
    }

    void put(int key, int value) {
        if (cap_ <= 0) return;
        auto it = keys_.find(key);
        if (it != keys_.end()) {
            it->second.value = value;
            touch(it->second);
            return;
        }
        if (static_cast<int>(keys_.size()) == cap_) {         // evict LRU of the least-frequent bucket
            auto& lst = buckets_[minFreq_];
            keys_.erase(lst.back());
            lst.pop_back();
            if (lst.empty()) buckets_.erase(minFreq_);
        }
        auto& b1 = buckets_[1];
        b1.push_front(key);
        keys_[key] = Entry{value, 1, b1.begin()};
        minFreq_ = 1;
    }

private:
    void touch(Entry& e) {                                    // freq f -> f+1, keep recency order
        auto& dst = buckets_[e.freq + 1];                     // insert FIRST: may rehash (kills iterators,
        auto src = buckets_.find(e.freq);                     // keeps references), then look up src
        dst.splice(dst.begin(), src->second, e.pos);          // e.pos stays valid across splice
        if (src->second.empty()) {
            if (minFreq_ == e.freq) ++minFreq_;
            buckets_.erase(src);
        }
        ++e.freq;
    }

    int cap_;
    int minFreq_ = 0;
    unordered_map<int, Entry> keys_;
    unordered_map<int, list<int>> buckets_;                   // freq -> keys, front = most recent
};
```

## Embedded variant
For the capacities MCUs actually use (8-32 entries: cached weight tiles, compiled kernels, sensor calibration
tables) a **flat array with a linear scan** beats any hash structure: no heap, no pointers, ~16 bytes per entry,
one or two cache lines to scan, trivially auditable. LFU order is `(freq, last_use)` - identical semantics to the
bucketed version.

```cpp
namespace emb {
template <std::size_t Cap>
class SmallLfu {
    static_assert(Cap > 0);
    int32_t key_[Cap], val_[Cap];
    uint32_t freq_[Cap], last_[Cap];                        // last_ = logical clock for LRU tie-break
    std::size_t n_ = 0;
    uint32_t clock_ = 0;

    std::size_t find(int32_t k) const {
        for (std::size_t i = 0; i < n_; ++i) if (key_[i] == k) return i;
        return Cap;
    }
    void touch(std::size_t i) { ++freq_[i]; last_[i] = ++clock_; }

public:
    bool get(int32_t k, int32_t* out) {
        const std::size_t i = find(k);
        if (i == Cap) return false;
        touch(i);
        *out = val_[i];
        return true;
    }
    void put(int32_t k, int32_t v) {
        std::size_t i = find(k);
        if (i != Cap) { val_[i] = v; touch(i); return; }
        if (n_ < Cap) {
            i = n_++;
        } else {                                              // victim: min freq, then oldest use
            i = 0;
            for (std::size_t j = 1; j < Cap; ++j)
                if (freq_[j] < freq_[i] || (freq_[j] == freq_[i] && last_[j] < last_[i])) i = j;
        }
        key_[i] = k; val_[i] = v; freq_[i] = 1; last_[i] = ++clock_;
    }
};
}  // namespace emb
```

## Complexity
- Bucketed version: O(1) average for get/put (two hash lookups + one splice). Memory: per key one map node + one
  list node + possibly a bucket map node - roughly 80-100 bytes of heap per entry on 64-bit.
- Small-array version: O(Cap) per op, but for Cap = 16 that is a 64-byte sequential scan - often faster than two
  hash probes, and 16 bytes per entry, zero allocation.

## Pitfalls
- Not updating `minFreq` when the touched key was the only one in the minimum bucket.
- Setting `minFreq = 1` must happen on **every** new insert (after eviction), not only when the cache was empty.
- `put` on an existing key counts as a use (increments freq) - easy to forget.
- Capacity 0: `put` must not insert (and must not try to evict from an empty bucket map).
- `buckets_[f + 1]` may rehash: that invalidates `unordered_map` **iterators** but not references to elements.
  Holding a `find()` iterator for bucket `f` across that insert is UB; insert first, then `find` (as in `touch`).

## Interview angle (senior)
- LFU keeps "hot" items across one-off scans where LRU gets flushed - relevant for weight-tile caches where a few
  layers (embeddings, the first conv) are reused every inference and a long scan shouldn't evict them.
- *"LFU problems?"* Frequency never decays: an entry hot yesterday squats forever ("cache pollution"). Fixes: aging
  (halve all counts every N ops - cheap in the flat version), windowed counts, or TinyLFU / W-TinyLFU (count-min
  sketch admission + small LRU window) as in Caffeine.
- *"Counters overflow?"* Use saturating 8-bit counters with periodic halving - bounded memory, approximate but stable ranking.
- *"When is O(Cap) better than O(1)?"* When Cap is small and constant factors dominate: branch-predictable linear
  scans over contiguous memory vs cache-missing hash + list nodes. Say the crossover is measured, not assumed.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>
int main() {
    LFUCache c(2);
    c.put(1, 1); c.put(2, 2);
    assert(c.get(1) == 1);               // f(1)=2, f(2)=1
    c.put(3, 3);                         // evicts 2
    assert(c.get(2) == -1 && c.get(3) == 3);   // f(3)=2
    c.put(4, 4);                         // tie f=2 between 1 and 3 -> LRU is 1
    assert(c.get(1) == -1 && c.get(3) == 3 && c.get(4) == 4);
    LFUCache z(0);
    z.put(0, 0);
    assert(z.get(0) == -1);
    LFUCache u(1);
    u.put(1, 1); u.put(1, 10);           // update counts as use
    assert(u.get(1) == 10);
    u.put(2, 2);
    assert(u.get(1) == -1 && u.get(2) == 2);

    static emb::SmallLfu<6> f;
    LFUCache ref(6);
    std::mt19937 rng(5);
    for (int it = 0; it < 200000; ++it) {
        const int k = static_cast<int>(rng() % 15);
        if (rng() % 3) {
            int32_t v = 0;
            const int want = ref.get(k);
            const bool hit = f.get(k, &v);
            assert(hit == (want != -1) && (!hit || v == want));
        } else {
            const int v = static_cast<int>(rng() % 100);
            ref.put(k, v);
            f.put(k, v);
        }
    }
    puts("ok");
}
```
