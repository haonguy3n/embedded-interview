# 206. Reverse Linked List

**Difficulty:** Easy · **Pattern:** Linked list / pointer rewiring · **Link:** [LeetCode 206](https://leetcode.com/problems/reverse-linked-list/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given the head of a singly linked list, flip the direction of every `next` link and return the new head (the old tail).
Example: `1 -> 2 -> 3 -> null` becomes `3 -> 2 -> 1 -> null`. An empty list stays empty.

## Key insight
- Walk the list once with three pointers: `prev` (already-reversed part), `cur` (node being rewired), `next` (saved
  before the rewire so the rest of the list is not lost).
- The invariant: `prev` is the head of a correctly reversed prefix, `cur` is the head of the untouched suffix.
- The recursive version is elegant but uses O(n) stack - on an MCU with a 2-4 KB stack that is a real bug, not a style
  choice. Know both, ship the iterative one.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdio>
#include <vector>

// provided by LeetCode
struct ListNode {
    int val;
    ListNode* next;
    ListNode() : val(0), next(nullptr) {}
    explicit ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode* n) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* prev = nullptr;
        ListNode* cur = head;
        while (cur) {
            ListNode* next = cur->next;  // save before we overwrite it
            cur->next = prev;
            prev = cur;
            cur = next;
        }
        return prev;
    }

    // Recursive: returns new head; O(n) stack depth.
    ListNode* reverseListRec(ListNode* head) {
        if (!head || !head->next) return head;
        ListNode* newHead = reverseListRec(head->next);
        head->next->next = head;  // the node after me now points back to me
        head->next = nullptr;     // I become the tail (fixed up by my caller)
        return newHead;
    }
};
```

## Embedded variant
Intrusive list in a static pool, addressed by 16-bit indices instead of pointers (half the link size of a 32-bit
pointer, relocatable, trivially serializable). `kNil` plays the role of `nullptr`.
```cpp
#include <cstdint>

constexpr uint16_t kNil = 0xFFFF;

struct PoolNode {
    int32_t payload;
    uint16_t next;  // index into the same pool, kNil = end
};

// Reverse the chain starting at `head` inside `pool`; returns the new head index.
inline uint16_t reverse_indexed(PoolNode* pool, uint16_t head) {
    uint16_t prev = kNil;
    while (head != kNil) {
        uint16_t next = pool[head].next;
        pool[head].next = prev;
        prev = head;
        head = next;
    }
    return prev;
}
```

## Complexity
- Iterative: O(n) time, O(1) extra space. One read and one write of each `next` field.
- Recursive: O(n) time, O(n) stack. Each frame is typically 16-32 bytes plus saved registers; 10k nodes can blow a
  small RTOS task stack silently (no guard page on most MCUs).
- Linked lists are cache-hostile (each hop is a dependent load); pool-allocated nodes laid out contiguously mitigate it.

## Pitfalls
- Forgetting to save `next` before overwriting `cur->next` - you lose the rest of the list.
- Recursive version: forgetting `head->next = nullptr` creates a 2-cycle between the first two nodes.
- Returning `head` instead of `prev` at the end.
- Empty list and single node must both work without special casing (they do in the iterative loop).

## Interview angle (senior)
- "Why still ask this?" It tests pointer hygiene under pressure: the exact order of three assignments. Seniors are
  expected to write it bug-free in 60 seconds and state the invariant.
- Follow-up: *reverse in groups of k / reverse sublist [m, n]* - same loop, bounded count, then splice the ends.
- Follow-up: *why index-based links?* Smaller nodes, no pointer fix-up when the arena moves (e.g. copying a model
  graph from flash to SRAM), and indices can be bounds-checked (`idx < N`) - a corrupted pointer cannot.
- Follow-up: *recursion on embedded?* MISRA C/C++ forbids it precisely because stack usage cannot be statically
  bounded; static stack analysis tools (e.g. `-fstack-usage`) cannot sum a recursive call graph.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
static ListNode* build(std::vector<ListNode>& store, const std::vector<int>& v) {
    store.clear();
    store.reserve(v.size());
    for (int x : v) store.emplace_back(x);
    for (size_t i = 0; i + 1 < store.size(); ++i) store[i].next = &store[i + 1];
    return store.empty() ? nullptr : &store[0];
}
static std::vector<int> collect(ListNode* h) {
    std::vector<int> out;
    for (; h; h = h->next) out.push_back(h->val);
    return out;
}

int main() {
    Solution s;
    std::vector<ListNode> st;
    assert(s.reverseList(build(st, {})) == nullptr);
    assert(collect(s.reverseList(build(st, {7}))) == std::vector<int>{7});
    assert((collect(s.reverseList(build(st, {1, 2, 3, 4, 5}))) == std::vector<int>{5, 4, 3, 2, 1}));
    assert((collect(s.reverseListRec(build(st, {1, 2}))) == std::vector<int>{2, 1}));
    assert((collect(s.reverseListRec(build(st, {1, 2, 3}))) == std::vector<int>{3, 2, 1}));
    assert(s.reverseListRec(nullptr) == nullptr);

    PoolNode pool[4] = {{10, 2}, {30, kNil}, {20, 1}, {0, kNil}};  // chain: 0 -> 2 -> 1
    uint16_t h = reverse_indexed(pool, 0);
    assert(h == 1 && pool[1].next == 2 && pool[2].next == 0 && pool[0].next == kNil);
    assert(reverse_indexed(pool, kNil) == kNil);
    puts("ok");
}
```
