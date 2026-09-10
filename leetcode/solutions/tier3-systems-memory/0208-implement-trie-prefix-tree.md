# 208. Implement Trie (Prefix Tree)

**Difficulty:** Medium · **Pattern:** Trie / node pool · **Link:** [LeetCode 208](https://leetcode.com/problems/implement-trie-prefix-tree/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Build a prefix tree over lowercase words with three operations: `insert(word)`, `search(word)` (was this exact
word inserted?), and `startsWith(prefix)` (was any inserted word started by this prefix?). Example: after
inserting "apple", `search("app")` is false and `startsWith("app")` is true. After also inserting "app",
`search("app")` is true.

## Key insight
- Each node is one character position with 26 child links plus an "end of word" flag. A word is a path
  from the root.
- `search` and `startsWith` do the same walk. The only difference is whether the final node must be
  terminal.
- On a device, replace `new` per node with a **fixed node pool** and use **int32 indices** instead of
  pointers. Indices are half the size of 64-bit pointers, can be relocated or serialized to flash, and can't
  dangle. Allocating from the pool means bumping one counter.

## Solution (C++, LeetCode signature)
```cpp
#include <array>
#include <memory>
#include <string>

class Trie {
    struct Node {
        std::array<std::unique_ptr<Node>, 26> next{};
        bool end = false;
    };

public:
    Trie() : root_(std::make_unique<Node>()) {}

    void insert(std::string word) {
        Node* n = root_.get();
        for (char ch : word) {
            auto& slot = n->next[ch - 'a'];
            if (!slot) slot = std::make_unique<Node>();
            n = slot.get();
        }
        n->end = true;
    }

    bool search(std::string word) {
        const Node* n = walk(word);
        return n && n->end;
    }

    bool startsWith(std::string prefix) { return walk(prefix) != nullptr; }

private:
    const Node* walk(const std::string& s) const {
        const Node* n = root_.get();
        for (char ch : s) {
            n = n->next[ch - 'a'].get();
            if (!n) return nullptr;
        }
        return n;
    }

    std::unique_ptr<Node> root_;
};
```

## Embedded variant
This version fits a tokenizer with a fixed vocabulary. Each terminal node stores a token id, and
`longest_match` implements greedy longest-prefix tokenization (the WordPiece-style inner loop) in one forward
pass.
```cpp
#include <array>
#include <cstddef>
#include <cstdint>
#include <string_view>

// Heap-free trie: all nodes live in one fixed array, children are int32
// indices into it. Node 0 is the root and can never be anyone's child, so a
// child index of 0 means "absent" and a zero-filled node is a valid empty node.
// Terminal nodes store a token id, which turns the trie into a vocab lookup.
template <std::size_t MaxNodes>
class StaticTrie {
public:
    static constexpr int kAlpha = 26;
    static constexpr std::int32_t kNone = -1;

    // Returns false and leaves the trie untouched if the word has a character
    // outside 'a'..'z' or the pool cannot hold the nodes it needs.
    bool insert(std::string_view w, std::int32_t token_id) noexcept {
        std::int32_t cur = 0;
        std::size_t i = 0;
        for (; i < w.size(); ++i) {                      // pass 1: follow the existing path
            int c = slot(w[i]);
            if (c < 0) return false;
            std::int32_t nx = nodes_[cur].child[c];
            if (nx == 0) break;
            cur = nx;
        }
        for (std::size_t j = i; j < w.size(); ++j)
            if (slot(w[j]) < 0) return false;
        if (w.size() - i > MaxNodes - used_) return false; // all-or-nothing
        for (; i < w.size(); ++i) {                      // pass 2: allocate the suffix
            auto nx = static_cast<std::int32_t>(used_++);
            nodes_[cur].child[slot(w[i])] = nx;
            cur = nx;
        }
        nodes_[cur].token = token_id;
        return true;
    }

    std::int32_t find(std::string_view w) const noexcept {
        std::int32_t n = walk(w);
        return n < 0 ? kNone : nodes_[n].token;
    }

    bool has_prefix(std::string_view p) const noexcept { return walk(p) >= 0; }

    // Greedy longest-match: length of the longest vocab entry that is a
    // prefix of s (0 if none); its token id goes to `id`. One pass, no backtracking.
    std::size_t longest_match(std::string_view s, std::int32_t& id) const noexcept {
        std::size_t best = 0;
        id = kNone;
        std::int32_t cur = 0;
        for (std::size_t i = 0; i < s.size(); ++i) {
            int c = slot(s[i]);
            if (c < 0 || (cur = nodes_[cur].child[c]) == 0) break;
            if (nodes_[cur].token != kNone) {
                best = i + 1;
                id = nodes_[cur].token;
            }
        }
        return best;
    }

    std::size_t nodes_used() const noexcept { return used_; }

private:
    struct Node {
        std::array<std::int32_t, kAlpha> child{};
        std::int32_t token = kNone;
    };
    static int slot(char ch) noexcept { return (ch >= 'a' && ch <= 'z') ? ch - 'a' : -1; }

    std::int32_t walk(std::string_view s) const noexcept {
        std::int32_t cur = 0;
        for (char ch : s) {
            int c = slot(ch);
            if (c < 0 || (cur = nodes_[cur].child[c]) == 0) return -1;
        }
        return cur;
    }

    std::array<Node, MaxNodes> nodes_{};
    std::size_t used_ = 1;   // node 0 = root
};
```

## Complexity
- `insert`/`search`/`startsWith`: O(L) for a word of length L. Space: O(total characters * alphabet) in the worst case.
- Pointer version: each node is 26*8 + 8 = 216 bytes plus malloc overhead (16+ bytes), and nodes are scattered
  across the heap, so each character is a likely cache miss.
- Pool version: `sizeof(Node)` = 27*4 = 108 bytes, contiguous, no per-node overhead, and the total footprint is
  known at compile time (`MaxNodes * 108`, e.g. 1024 nodes = 108 KB). Nodes built in insertion order are
  roughly in DFS order, so common prefixes near the root stay hot in cache.

## Pitfalls
- Using `std::vector<Node>` as the pool and holding a `Node&` across `push_back` leaves you with a dangling
  reference after reallocation. Indices avoid this, and a fixed array avoids it by construction.
- Partial insert on pool exhaustion would leave half a path behind, and `has_prefix` would then report a
  prefix that was never inserted. The variant counts the needed nodes first (all-or-nothing).
- `ch - 'a'` on uppercase or UTF-8 bytes gives a negative or out-of-range index (an out-of-bounds write).
  Validate input or remap it to a dense alphabet.
- Recursive `unique_ptr` destruction goes as deep as the longest word, which can overflow a small stack. The
  pool has no destructor chain.
- A 4-byte index is wasteful when you have fewer than 65536 nodes. `uint16_t` halves the table.
- A large `std::array` member means the object belongs in static storage (or `.rodata` if built at compile time), not on a task stack.

## Interview angle (senior)
- **"A byte-level vocab (256 symbols) at 1 KB per node is too big. What now?"** Options: (1) sorted
  edge lists per node (binary or linear search, compact), (2) a double-array trie (two int arrays with
  `base[s] + c` transitions, O(1) and dense, used by MeCab/Darts/sentencepiece), (3) a remapped alphabet
  covering only the symbols that occur, or (4) hash-based BPE merge tables.
- **"The vocab is fixed. Why build at runtime?"** Build it offline or `constexpr`, emit it as a `const` array,
  and place it in flash (`.rodata`). RAM usage is then zero, it's bootable instantly, and it's integrity
  checkable. Indices make this possible because pointers wouldn't survive relocation.
- **"Greedy longest match vs BPE?"** WordPiece uses greedy longest-match per word (this trie, O(L) per
  step). BPE applies ranked merges and needs a priority structure. Unigram (sentencepiece) runs Viterbi over
  the trie's matches.
- **"Other uses on a device?"** Command/keyword grammars after ASR, routing tables (a longest-prefix match
  is exactly IP routing), and autocomplete on constrained UIs.
- **"Deletion?"** Clear the token id, and optionally reclaim nodes via a free list threaded through `child[0]`.
  A fixed vocab usually never deletes.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <random>
#include <set>
#include <vector>

int main() {
    Trie t;                                        // LeetCode example
    t.insert("apple");
    assert(t.search("apple") && !t.search("app") && t.startsWith("app"));
    t.insert("app");
    assert(t.search("app") && !t.startsWith("b"));

    // Fixed vocab + greedy longest-match tokenization.
    static StaticTrie<64> v;                       // static storage, not stack
    const char* vocab[] = {"a", "ab", "abc", "b", "ca"};
    for (std::int32_t id = 0; id < 5; ++id) assert(v.insert(vocab[id], id));
    std::vector<std::int32_t> ids;
    std::string_view s = "abcaab";
    while (!s.empty()) {
        std::int32_t id;
        std::size_t len = v.longest_match(s, id);
        assert(len > 0);
        ids.push_back(id);
        s.remove_prefix(len);
    }
    assert((ids == std::vector<std::int32_t>{2, 0, 1}));   // abc | a | ab
    assert(v.find("ab") == 1 && v.find("c") == StaticTrie<64>::kNone);
    assert(!v.insert("Ab", 9) && !v.has_prefix("A"));

    // Pool exhaustion is all-or-nothing.
    static StaticTrie<4> p;
    assert(p.insert("abc", 0) && p.nodes_used() == 4);
    assert(!p.insert("abd", 1) && p.nodes_used() == 4 && p.find("abd") == -1);
    assert(!p.insert("b", 2) && !p.has_prefix("b"));
    assert(p.insert("ab", 3) && p.find("ab") == 3);  // needs no new node

    // Random cross-check of both tries against std::set.
    static StaticTrie<512> st;
    Trie lt;
    std::set<std::string> ref;
    std::mt19937 rng(3);
    auto rnd_word = [&] {
        std::string w(1 + rng() % 5, 'a');
        for (char& ch : w) ch = static_cast<char>('a' + rng() % 3);
        return w;
    };
    for (int i = 0; i < 3000; ++i) {
        std::string w = rnd_word();
        if (rng() % 2) {
            lt.insert(w);
            assert(st.insert(w, 1));
            ref.insert(w);
        }
        bool in = ref.count(w) > 0;
        auto it = ref.lower_bound(w);
        bool pre = it != ref.end() && it->compare(0, w.size(), w) == 0;
        assert(lt.search(w) == in && (st.find(w) == 1) == in);
        assert(lt.startsWith(w) == pre && st.has_prefix(w) == pre);
    }
    puts("ok");
}
```
