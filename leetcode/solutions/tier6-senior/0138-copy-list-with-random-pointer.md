# 138. Copy List with Random Pointer

**Difficulty:** Medium · **Pattern:** Linked list / interleaving (O(1) extra space) · **Link:** [LeetCode 138](https://leetcode.com/problems/copy-list-with-random-pointer/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Each node of a singly linked list has an extra `random` pointer that may point to any node in the list or be null.
Build a deep copy: brand-new nodes with the same values, whose `next` and `random` point into the copy, never into
the original. Example: `[7,null] -> [13,0] -> [11,4] -> [10,2] -> [1,0]` (pairs are value, random index).

## Key insight
- The hard part is mapping "original node -> its copy" for the `random` fix-up. A hash map does it in O(n) space.
- Interleaving trick stores the map *in the list itself*: insert each copy right after its original
  (`A -> A' -> B -> B' ...`). Then `copy(X) == X->next`, so `A'->random = A->random->next`.
- Three passes: (1) weave copies in, (2) set `random` on copies, (3) unweave, restoring the original list exactly.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <vector>

// provided by LeetCode
class Node {
public:
    int val;
    Node* next;
    Node* random;
    explicit Node(int v) : val(v), next(nullptr), random(nullptr) {}
};

class Solution {
public:
    Node* copyRandomList(Node* head) {
        if (!head) return nullptr;
        // 1) weave: A -> A' -> B -> B' -> ...
        for (Node* p = head; p; p = p->next->next) {
            Node* c = new Node(p->val);
            c->next = p->next;
            p->next = c;
        }
        // 2) random of copy = copy of random (copy of X is X->next)
        for (Node* p = head; p; p = p->next->next)
            p->next->random = p->random ? p->random->next : nullptr;
        // 3) unweave, restoring the original list
        Node* newHead = head->next;
        for (Node* p = head; p;) {
            Node* c = p->next;
            p->next = c->next;
            c->next = c->next ? c->next->next : nullptr;
            p = p->next;
        }
        return newHead;
    }
};
```

## Embedded variant
Relocating a model graph into a new arena (e.g. flash -> SRAM, or compacting a scratch arena). If every node lives
in one contiguous arena, there is no need for a map or interleaving: `memcpy` the arena, then rebase each internal
pointer by the same byte offset. Even better is to store offsets/indices so the blob is position-independent and
needs no fix-up at all - this is exactly why flatbuffer-style model formats (TFLite) use offsets, not pointers.
```cpp
struct GraphNode {
    int32_t op;
    GraphNode* next;
    GraphNode* input;  // arbitrary edge ("random")
};

// dst must hold n nodes. Pointers inside src[0..n) are rebased into dst; null stays null.
inline void relocate_arena(const GraphNode* src, GraphNode* dst, size_t n) {
    std::memcpy(dst, src, n * sizeof(GraphNode));  // GraphNode is trivially copyable
    auto rebase = [&](GraphNode*& p) {
        if (p) p = dst + (p - src);  // same index, new base; p - src is well defined (same array)
    };
    for (size_t i = 0; i < n; ++i) {
        rebase(dst[i].next);
        rebase(dst[i].input);
    }
}
```

## Complexity
- Interleaving: O(n) time (three linear passes), O(1) extra space beyond the output nodes.
- Hash-map version: O(n) time, O(n) extra (and hash-node allocations, poor locality).
- Arena relocation: one `memcpy` (bandwidth bound, DMA-able) plus one linear pass over the pointer fields.

## Pitfalls
- In pass 2, `p->random` may be null - guard before `->next`.
- Pass 3 must restore the original's `next` pointers; LeetCode checks the input is unmodified.
- Advancing by `p->next->next` in passes 1-2: in pass 1 read `p->next` *after* inserting (it is the copy) - the loop
  increment runs after the body, so it correctly skips the copy.
- Relocation: pointer subtraction is only defined within one array object; pointers into a *different* arena (shared
  weights, external buffers) must not be rebased - tag them or keep them as offsets from a separate base.

## Interview angle (senior)
- This is "deep copy of a pointer graph". Same problem as cloning a computation graph, serializing a scene graph, or
  a copying garbage collector (Cheney's algorithm stores forwarding pointers in the old objects - the same trick as
  weaving: *reuse the source structure as the map*).
- Follow-up: *what if the list is read-only (in flash)?* Interleaving needs writes to the source; fall back to a map,
  or to index-based rebasing if nodes live in one array.
- Follow-up: *general graph with cycles?* DFS/BFS with a visited map from old to new (LeetCode 133).
- Follow-up: *why do inference runtimes avoid raw pointers in model files?* Position independence (execute in place
  from memory-mapped flash), no relocation pass at boot, and offsets can be bounds-checked against the blob size.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
static void free_list(Node* h) { while (h) { Node* n = h->next; delete h; h = n; } }

int main() {
    Solution s;
    assert(s.copyRandomList(nullptr) == nullptr);
    const int vals[5] = {7, 13, 11, 10, 1};
    const int rnd[5] = {-1, 0, 4, 2, 0};
    std::vector<Node> orig;
    orig.reserve(5);
    for (int v : vals) orig.emplace_back(v);
    for (int i = 0; i < 5; ++i) {
        orig[i].next = i + 1 < 5 ? &orig[i + 1] : nullptr;
        orig[i].random = rnd[i] < 0 ? nullptr : &orig[rnd[i]];
    }
    Node* c = s.copyRandomList(&orig[0]);
    std::vector<Node*> copies;
    for (Node* p = c; p; p = p->next) copies.push_back(p);
    assert(copies.size() == 5);
    for (int i = 0; i < 5; ++i) {
        assert(copies[i] != &orig[i] && copies[i]->val == vals[i]);
        assert(copies[i]->random == (rnd[i] < 0 ? nullptr : copies[rnd[i]]));
        assert(orig[i].next == (i + 1 < 5 ? &orig[i + 1] : nullptr));  // original restored
    }
    free_list(c);
    Node self(5);
    self.random = &self;
    Node* c1 = s.copyRandomList(&self);
    assert(c1 != &self && c1->random == c1 && c1->next == nullptr && self.next == nullptr);
    free_list(c1);

    GraphNode a[3] = {{1, nullptr, nullptr}, {2, nullptr, nullptr}, {3, nullptr, nullptr}};
    a[0].next = &a[1]; a[1].next = &a[2]; a[2].input = &a[0]; a[1].input = &a[1];
    GraphNode b[3];
    relocate_arena(a, b, 3);
    assert(b[0].next == &b[1] && b[1].next == &b[2] && b[2].next == nullptr);
    assert(b[2].input == &b[0] && b[1].input == &b[1] && b[0].input == nullptr && b[2].op == 3);
    puts("ok");
}
```
