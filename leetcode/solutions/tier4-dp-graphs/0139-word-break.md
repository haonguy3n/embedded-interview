# 139. Word Break

**Difficulty:** Medium · **Pattern:** Prefix DP (+ trie for dictionary matching) · **Link:** [LeetCode 139](https://leetcode.com/problems/word-break/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a string and a list of dictionary words, decide whether the string can be cut into a sequence of dictionary
words (words may be reused). Example: `"catsanddog"` with `{cat, cats, and, sand, dog}` -> true;
`"catsandog"` with the same list -> false.

## Key insight
- `dp[i]` = "prefix of length i is segmentable". `dp[i]` is true if some `j < i` has `dp[j]` true and
  `s[j, i)` is a word. Answer `dp[n]`; `dp[0] = true`.
- **Bound by the longest word `L`:** only the last `L` split points can produce a word, so the work is O(n * L)
  lookups instead of O(n^2). At LeetCode limits (n = 300, L = 20) that is 6,000 vs ~45,000 checks; for
  n = 10^5 bytes of streaming text it is 2e6 vs 5e9.
- Plain recursion/backtracking is exponential (`"aaaa...ab"` with `{a, aa, aaa}`); DP is the memoized version.
- A **trie** lets one walk from position `i` test all dictionary words starting there at once, without hashing
  or building substrings (variant).

## Solution (C++, LeetCode signature)
```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <string>
#include <string_view>
#include <unordered_set>
#include <vector>

class Solution {
public:
    bool wordBreak(std::string s, std::vector<std::string>& wordDict) {
        // string_views point into wordDict, which outlives the set: no copies.
        std::unordered_set<std::string_view> dict;
        size_t maxLen = 0;
        for (const auto& w : wordDict) {
            dict.insert(w);
            maxLen = std::max(maxLen, w.size());
        }
        const size_t n = s.size();
        const std::string_view sv(s);
        std::vector<char> dp(n + 1, 0);   // dp[i]: prefix s[0, i) can be segmented
        dp[0] = 1;
        for (size_t i = 1; i <= n; ++i)
            // Only the last maxLen split points can matter: O(n * L) lookups, not O(n^2).
            for (size_t len = 1; len <= std::min(i, maxLen) && !dp[i]; ++len)
                if (dp[i - len] && dict.count(sv.substr(i - len, len))) dp[i] = 1;
        return dp[n];
    }
};
```

## Embedded variant
```cpp
// Trie in a fixed node pool (no heap, no hashing, no substring objects).
// Forward DP: from every reachable position i, walk the trie along s[i..] and mark
// every j where a vocabulary word ends. Each walk stops at maxLen or at a missing
// edge, so total work is O(n * L) byte compares. Alphabet: 'a'..'z'.
template <int MaxNodes>
struct Trie {
    uint16_t child[MaxNodes][26] = {};    // 0 = no edge (root is node 0, never a child)
    bool terminal[MaxNodes] = {};
    int used = 1;

    void reset() {                        // O(used) -- only touch nodes actually allocated
        std::fill_n(&child[0][0], used * 26, uint16_t{0});
        std::fill_n(terminal, used, false);
        used = 1;
    }

    bool insert(const char* w, size_t len) {
        int node = 0;
        for (size_t k = 0; k < len; ++k) {
            const unsigned c = static_cast<unsigned char>(w[k]) - 'a';
            if (c >= 26) return false;
            if (!child[node][c]) {
                if (used >= MaxNodes) return false;   // pool exhausted: report, don't corrupt
                child[node][c] = static_cast<uint16_t>(used++);
            }
            node = child[node][c];
        }
        terminal[node] = true;
        return true;
    }
};

// reach: caller scratch of n+1 bytes. Returns whether all of s is segmentable.
template <int MaxNodes>
bool word_break_trie(const Trie<MaxNodes>& t, const char* s, size_t n, uint8_t* reach) {
    for (size_t i = 0; i <= n; ++i) reach[i] = 0;
    reach[0] = 1;
    for (size_t i = 0; i < n; ++i) {
        if (!reach[i]) continue;
        int node = 0;
        for (size_t j = i; j < n; ++j) {
            const unsigned c = static_cast<unsigned char>(s[j]) - 'a';
            if (c >= 26 || !(node = t.child[node][c])) break;
            if (t.terminal[node]) reach[j + 1] = 1;
        }
        if (reach[n]) return true;                     // early out
    }
    return reach[n] != 0;
}
```

## Complexity
- Hash version: O(n * L) lookups, each hashing up to L bytes -> O(n * L^2) byte work; O(n + total dict bytes).
- Trie version: O(n * L) byte steps, zero hashing. Memory = nodes * (26 * 2 + 1) bytes: 1000 words x 20 chars is at
  most 20,001 nodes ~ 1 MB with dense 26-way nodes - too much for SRAM, which is why real tokenizers use a
  double-array trie or sorted arrays with binary search (a few bytes per node, flash-resident, read-only).
- `std::vector<char>` for dp, not `vector<bool>`: the bit-proxy is slower and cannot be taken by address.

## Pitfalls
- Greedy longest match instead of DP fails: `"goalspecial"` with `{goal, goals, special}` - greedy takes `goals`
  and is left with `pecial`.
- `std::string_view` keys into a container must not outlive their storage; building views from `s.substr()`
  temporaries would dangle.
- `s.substr(...)` inside the loop allocates for words longer than the SSO buffer (15 chars in libstdc++).
- Non-lowercase input in the trie version: `c - 'a'` on `'A'` wraps to a huge unsigned value - range-check it.
- Trie pool exhaustion must be reported, not silently overwrite node 0.

## Interview angle (senior)
- **Tokenizer connection:** on-device LLM/ASR tokenizers do exactly this matching step. WordPiece uses greedy
  longest-match-first over a vocab trie (fast, but can fail where word break would succeed - it falls back to
  `[UNK]`). Unigram/SentencePiece runs a Viterbi DP over the same lattice: `dp[i] = best score of s[0, i)`, i.e.
  this problem with `max(score)` instead of `or`. BPE applies merges instead of dictionary lookups.
- **Max word length bound** is a real engineering knob: vocab tokens are capped (e.g. 16-32 bytes), so the
  inner loop is bounded and the DP is linear in input length - essential for streaming text on an MCU.
- **Follow-up: return one segmentation / all segmentations (140)?** Store a back-pointer per `i` (the length of the
  word that ended there) -> O(n) reconstruction. All segmentations can be exponential - generate lazily.
- **Follow-up: huge dictionary in flash?** Double-array trie (base/check arrays) or a minimal perfect hash;
  both are compact, read-only and cache-friendly. Aho-Corasick if you need every match position at once.
- **Unicode:** operate on UTF-8 bytes (256-way or byte-class compressed edges); never split inside a code point.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>

static Trie<4096> g_trie;   // ~217 KB: static storage, not the stack

int main() {
    Solution s;
    std::vector<std::string> d1 = {"leet", "code"}, d2 = {"apple", "pen"},
                             d3 = {"cats", "dog", "sand", "and", "cat"};
    assert(s.wordBreak("leetcode", d1) && s.wordBreak("applepenapple", d2));
    assert(!s.wordBreak("catsandog", d3) && s.wordBreak("catsanddog", d3));
    std::vector<std::string> d4 = {"a", "aa", "aaa"};
    assert(!s.wordBreak(std::string(200, 'a') + "b", d4));   // classic backtracking killer
    std::vector<std::string> d5 = {"goal", "goals", "special"};
    assert(s.wordBreak("goalspecial", d5));                   // greedy longest-match would fail

    std::mt19937 rng(21);
    for (int t = 0; t < 400; ++t) {
        g_trie.reset();
        std::vector<std::string> dict;
        const int words = 1 + static_cast<int>(rng() % 6);
        for (int k = 0; k < words; ++k) {
            std::string w(1 + rng() % 4, 'a');
            for (char& ch : w) ch = static_cast<char>('a' + rng() % 3);
            dict.push_back(w);
            assert(g_trie.insert(w.data(), w.size()));
        }
        std::string str(rng() % 25, 'a');
        for (char& ch : str) ch = static_cast<char>('a' + rng() % 3);
        std::vector<uint8_t> reach(str.size() + 1);
        assert(word_break_trie(g_trie, str.data(), str.size(), reach.data()) == s.wordBreak(str, dict));
    }
    Trie<3> tiny;
    assert(tiny.insert("ab", 2) && !tiny.insert("abc", 3) && !tiny.insert("A", 1));  // capacity / alphabet
    puts("ok");
}
```
