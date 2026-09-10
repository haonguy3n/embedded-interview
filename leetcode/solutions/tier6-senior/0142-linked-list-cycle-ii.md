# 142. Linked List Cycle II

**Difficulty:** Medium · **Pattern:** Two pointers (Floyd, phase 2) · **Link:** [LeetCode 142](https://leetcode.com/problems/linked-list-cycle-ii/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given a singly linked list, return the node where a cycle begins (the first node reached twice when walking from the
head), or null if the list terminates. The list must not be modified.
Example: `3 -> 2 -> 0 -> -4 -> (back to 2)` returns the node with value 2.

## Key insight
- Phase 1: run Floyd (slow +1, fast +2) until they meet inside the cycle.
- Phase 2: put one pointer back at `head`, keep the other at the meeting point, advance both by 1. They meet exactly
  at the cycle entry.
- Proof. Let `a` = distance head -> entry, `c` = cycle length, `b` = distance entry -> meeting point (along the cycle).
  When they meet, slow has walked `a + b`, fast has walked `2(a + b)`. Fast is ahead by a whole number of laps:
  `2(a + b) - (a + b) = k*c`, so `a + b = k*c`, i.e. **`a = k*c - b`**.
  From the meeting point, walking `a` steps = walking `k*c - b` steps = going `(c - b)` forward to the entry and then
  `k - 1` full laps - you land on the entry. The pointer from `head` also reaches the entry after `a` steps. They
  coincide there first (before the entry, one is on the tail and the other on the cycle, so they are distinct nodes).
- Why slow meets within its first lap: once slow enters the cycle, fast is some `d < c` steps behind it and closes 1
  per step, so they meet after `d < c` steps. Hence `b < c` and slow walked exactly `a + b`.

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
    explicit ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* detectCycle(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
            if (slow == fast) {  // phase 2: a = k*c - b
                ListNode* p = head;
                while (p != slow) {
                    p = p->next;
                    slow = slow->next;
                }
                return p;
            }
        }
        return nullptr;
    }
};
```

## Embedded variant
Same idea on an index-linked table (e.g. a "next state" or "next descriptor" array in flash). Also returns the cycle
length, which is what you actually assert on for a DMA descriptor ring: "it must be a pure ring of exactly N".
```cpp
#include <cstdint>

struct CycleInfo {
    int32_t entry;   // -1 if no cycle
    int32_t length;  // 0 if no cycle
};

// next[i] in [0, n) or -1 for end. Caller guarantees indices are in range (validate first if untrusted).
inline CycleInfo find_cycle(const int32_t* next, int32_t start) {
    int32_t slow = start, fast = start;
    while (fast != -1 && next[fast] != -1) {
        slow = next[slow];
        fast = next[next[fast]];
        if (slow == fast) {
            int32_t len = 1;
            for (int32_t q = next[slow]; q != slow; q = next[q]) ++len;
            int32_t p = start;
            while (p != slow) { p = next[p]; slow = next[slow]; }
            return {p, len};
        }
    }
    return {-1, 0};
}
```

## Complexity
- Time O(n): phase 1 is at most `a + c` slow steps, phase 2 is `a` steps. Space O(1).
- Hash-set alternative is O(n) extra memory and allocations - not acceptable in an ISR or on a heapless target.

## Pitfalls
- Moving phase-2 pointers at different speeds (both must step by 1).
- Starting `fast = head->next` breaks the `a = k*c - b` identity (off by one) and phase 2 then loops forever or
  returns the wrong node.
- A self-loop at the head (`a = 0`) and a whole-list ring (`a = 0`, `c = n`) must return `head` immediately in phase 2.
- Do not "mark visited" by mutating nodes (e.g. setting values or flipping pointers) - forbidden here and dangerous
  on shared structures.

## Interview angle (senior)
- The interviewer wants the proof, not the memorized trick. State `a + b = k*c` and derive `a = k*c - b` out loud.
- Same algorithm finds the duplicate in LeetCode 287 (array as function `i -> nums[i]`) and detects cycles in
  pseudo-random generators / hash iteration (Pollard's rho).
- Embedded use: after a fault, a crash handler walks the RTOS task list or a descriptor chain; you want to print
  *where* it loops back (the entry node address tells you which object was corrupted or double-inserted).
- Follow-up: *what if the list is being modified concurrently?* Floyd assumes a static structure; take the lock or
  run it on a snapshot. In a crash dump context the structure is frozen, which is why it works well there.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    assert(s.detectCycle(nullptr) == nullptr);
    std::vector<ListNode> v;
    for (int i = 0; i < 6; ++i) v.emplace_back(i);
    for (int i = 0; i < 5; ++i) v[i].next = &v[i + 1];
    assert(s.detectCycle(&v[0]) == nullptr);
    for (int entry = 0; entry < 6; ++entry) {  // every possible entry, including self-loop at tail
        v[5].next = &v[entry];
        assert(s.detectCycle(&v[0]) == &v[entry]);
    }
    ListNode self(9);
    self.next = &self;
    assert(s.detectCycle(&self) == &self);

    const int32_t ring[4] = {1, 2, 3, 0};      // pure ring of 4
    CycleInfo r = find_cycle(ring, 0);
    assert(r.entry == 0 && r.length == 4);
    const int32_t tail[5] = {1, 2, 3, 4, 2};   // 0->1->2->3->4->2
    r = find_cycle(tail, 0);
    assert(r.entry == 2 && r.length == 3);
    const int32_t line[3] = {1, 2, -1};
    r = find_cycle(line, 0);
    assert(r.entry == -1 && r.length == 0);
    puts("ok");
}
```
