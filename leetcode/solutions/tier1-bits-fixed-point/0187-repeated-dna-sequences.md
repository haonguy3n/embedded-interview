# 187. Repeated DNA Sequences

**Difficulty:** Medium · **Pattern:** Bit packing / rolling hash · **Link:** [LeetCode 187](https://leetcode.com/problems/repeated-dna-sequences/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
A string over the alphabet {A, C, G, T} is given. Return every length-10 substring that occurs more than once
(each such substring reported once, any order). Example: `"AAAAAAAAAAAAA"` -> `["AAAAAAAAAA"]`.

## Key insight
- 4 symbols need 2 bits, so a 10-symbol window is a **20-bit integer** - a perfect, collision-free key.
- Rolling update is O(1): `key = ((key << 2) | code) & 0xFFFFF`. No substring hashing, no string copies per step.
- `(c >> 1) & 3` maps A/C/G/T to 0/1/3/2 without a table or branch.
- Report on the transition count 1 -> 2 so each sequence appears once.

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <bitset>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <random>
#include <set>
#include <string>
#include <unordered_map>
#include <vector>

class Solution {
public:
    std::vector<std::string> findRepeatedDnaSequences(std::string s) {
        std::vector<std::string> out;
        if (s.size() < 10) return out;
        constexpr uint32_t kMask = (1u << 20) - 1;  // 10 bases * 2 bits
        std::unordered_map<uint32_t, int> count;
        count.reserve(s.size());
        uint32_t key = 0;
        for (size_t i = 0; i < s.size(); ++i) {
            key = ((key << 2) | code(s[i])) & kMask;  // roll: drop oldest base, append newest
            if (i >= 9 && ++count[key] == 2) out.push_back(s.substr(i - 9, 10));  // report once
        }
        return out;
    }

private:
    // 'A'=0x41, 'C'=0x43, 'G'=0x47, 'T'=0x54 -> bits [2:1] are 0,1,3,2: distinct, branch-free.
    static uint32_t code(char c) { return (static_cast<uint32_t>(c) >> 1) & 3u; }
};
```

## Embedded variant
The key space is tiny and dense (2^20), so a direct-mapped bitset beats a hash map: no hashing, no allocation,
no rehash spikes, deterministic worst case. Output is indices, not strings (no heap).

```cpp
// No hashing, no heap: the key space is only 4^10 = 2^20, so two direct-mapped bitsets
// (128 KiB each) replace the hash map. Caller owns the storage (static / linker-placed RAM).
struct DnaScratch {
    std::bitset<(1u << 20)> seen, reported;
};

// Writes the start index of each repeated 10-mer (at its second occurrence) to out[].
// Returns the number found; writes at most cap. Scratch must be reset() before reuse.
size_t repeated_dna(const char* s, size_t n, DnaScratch& t, uint32_t* out, size_t cap) {
    size_t found = 0;
    uint32_t key = 0;
    for (size_t i = 0; i < n; ++i) {
        key = ((key << 2) | ((static_cast<uint32_t>(s[i]) >> 1) & 3u)) & ((1u << 20) - 1);
        if (i < 9) continue;
        if (!t.seen.test(key)) { t.seen.set(key); continue; }
        if (t.reported.test(key)) continue;
        t.reported.set(key);
        if (found < cap) out[found] = static_cast<uint32_t>(i - 9);
        ++found;
    }
    return found;
}
```

## Complexity
- Time O(n) for both. The LeetCode version pays a hash + possible allocation per window.
- Space: hash map O(n) entries (~32-64 B each with node overhead); bitset variant is a fixed 256 KiB regardless of n.
- Memory traffic: bitset accesses are random over 256 KiB - fits in L2 on an application core, but on an MCU with
  256 KiB SRAM it does not fit. Trade-off: for small n, sort the n keys (4 B each) and scan for duplicates -
  O(n log n) time but only 4n bytes.

## Pitfalls
- Using `& kMask` after the shift is required; otherwise old bases leak into bits 20+.
- Only start checking once `i >= 9` (first full window).
- `std::bitset<1<<20>` as a local variable is a 128 KiB stack object - stack overflow on any MCU. Keep it static
  or caller-provided.
- `s.substr` allocates; in the variant return indices and let the caller copy if it must.
- Inputs outside ACGT silently alias under the 2-bit code - validate upstream if the data is untrusted.

## Interview angle (senior)
- **Why it matters:** this is feature packing - compress symbols into the minimal bit width so a window becomes a
  register-sized key. Same idea as packing int4 weights two per byte or n-gram hashing in keyword spotting.
- **"Window of 16 bases?"** 32 bits, still one register. Window of 32 -> `uint64_t`. Beyond that, use a real rolling
  hash (Rabin-Karp) and verify matches, since keys are no longer unique.
- **"Memory budget is 32 KiB?"** Bitset no longer fits: sort the keys in place (radix sort on 20-bit keys, 2 passes
  of 10 bits) or use a small open-addressing table sized to n, or a Bloom filter first pass + verification.
- **"Why is the bitset faster than unordered_map?"** One shift+mask+bit-test per window versus hash, bucket walk,
  node allocation and pointer chasing.

## Quick test
```cpp
static std::set<std::string> brute(const std::string& s) {
    std::set<std::string> seen, rep;
    for (size_t i = 0; i + 10 <= s.size(); ++i)
        if (!seen.insert(s.substr(i, 10)).second) rep.insert(s.substr(i, 10));
    return rep;
}

static DnaScratch g_scratch;  // 256 KiB: static storage, never on the stack

int main() {
    Solution sol;
    auto r = sol.findRepeatedDnaSequences("AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT");
    assert((std::set<std::string>(r.begin(), r.end()) == std::set<std::string>{"AAAAACCCCC", "CCCCCAAAAA"}));
    r = sol.findRepeatedDnaSequences("AAAAAAAAAAAAA");
    assert(r.size() == 1 && r[0] == "AAAAAAAAAA");
    assert(sol.findRepeatedDnaSequences("").empty());
    assert(sol.findRepeatedDnaSequences("ACGTACGTAC").empty());  // exactly 10: one window

    std::mt19937 rng(7);
    const char bases[] = "ACGT";
    for (int trial = 0; trial < 100; ++trial) {
        std::string s(rng() % 300, 'A');
        for (char& c : s) c = bases[rng() % 2 + (trial % 3)];  // small alphabet -> many repeats
        const auto ref = brute(s);
        r = sol.findRepeatedDnaSequences(s);
        assert(r.size() == ref.size() && std::set<std::string>(r.begin(), r.end()) == ref);

        g_scratch.seen.reset();
        g_scratch.reported.reset();
        uint32_t idx[400];
        const size_t k = repeated_dna(s.data(), s.size(), g_scratch, idx, 400);
        std::set<std::string> got;
        for (size_t i = 0; i < k; ++i) got.insert(s.substr(idx[i], 10));
        assert(k == ref.size() && got == ref);
    }
    puts("ok");
}
```
