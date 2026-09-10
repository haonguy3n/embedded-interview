# 141. Linked List Cycle

**Difficulty:** Easy · **Pattern:** Two pointers (Floyd tortoise and hare) · **Link:** [LeetCode 141](https://leetcode.com/problems/linked-list-cycle/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Given the head of a singly linked list, report whether following `next` pointers ever revisits a node (i.e. the list
loops back on itself instead of ending in null).
Example: `3 -> 2 -> 0 -> -4 -> (back to 2)` has a cycle; `1 -> 2 -> null` does not.

## Key insight
- Move `slow` one step and `fast` two steps per iteration. If there is no cycle, `fast` hits null. If there is one,
  once both are inside the loop the gap between them shrinks by exactly 1 each step, so they must meet - within one
  lap of `slow`.
- O(1) memory: no hash set of visited nodes. This is what makes it usable as a runtime integrity check on a device
  with no heap.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>

// provided by LeetCode
struct ListNode {
    int val;
    ListNode* next;
    explicit ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    bool hasCycle(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
            if (slow == fast) return true;
        }
        return false;
    }
};
```

## Embedded variant
Free-list integrity check for a fixed-block allocator (the kind used for tensor scratch buffers or message pools).
A corrupted free list (double free, use-after-free write into a free block) typically shows up as a cycle or a
pointer outside the pool. We check both, plus a hard step bound: the free list can never be longer than the pool.
```cpp
enum class FreeListStatus { Ok, Cycle, OutOfPool, TooLong };

struct FreeBlock { FreeBlock* next; };

// pool_begin/pool_end: byte range of the pool; block_size: bytes per block; n_blocks: capacity.
inline FreeListStatus check_free_list(const FreeBlock* head, const void* pool_begin, const void* pool_end,
                                      size_t block_size, size_t n_blocks) {
    const auto lo = reinterpret_cast<uintptr_t>(pool_begin);
    const auto hi = reinterpret_cast<uintptr_t>(pool_end);
    auto valid = [&](const FreeBlock* p) {
        const auto a = reinterpret_cast<uintptr_t>(p);
        return a >= lo && a < hi && (a - lo) % block_size == 0;  // inside pool AND block-aligned
    };
    const FreeBlock* slow = head;
    const FreeBlock* fast = head;
    size_t steps = 0;
    while (fast) {
        if (!valid(fast)) return FreeListStatus::OutOfPool;
        const FreeBlock* f1 = fast->next;
        if (!f1) break;
        if (!valid(f1)) return FreeListStatus::OutOfPool;
        fast = f1->next;
        slow = slow->next;
        if (slow == fast) return FreeListStatus::Cycle;
        if (++steps > n_blocks) return FreeListStatus::TooLong;  // belt and braces
    }
    return FreeListStatus::Ok;
}
```

## Complexity
- Time O(n): at most about n + (cycle length) steps. Space O(1).
- `fast` touches every node, `slow` touches half - about 1.5n dependent loads. On a cold list it is memory-latency
  bound, not compute bound.

## Pitfalls
- Check `fast && fast->next` before `fast->next->next` - otherwise null dereference on even-length lists.
- Comparing values instead of node addresses - duplicate values are legal.
- Starting `fast = head->next` works too but changes the meeting math used in problem 142; keep both at `head`.
- On real hardware, a corrupted pointer is often not a cycle but garbage: validate range before dereferencing, or the
  check itself faults (HardFault on Cortex-M).

## Interview angle (senior)
- Where it shows up: RTOS ready/timer lists, allocator free lists, DMA descriptor chains (a descriptor ring is a
  *deliberate* cycle - you then check the cycle length equals the ring size).
- Follow-up: *Brent's algorithm* - teleporting tortoise; fewer pointer moves on average, same O(1) memory. Mention it,
  don't necessarily code it.
- Follow-up: *pointer-validity check without Floyd?* With a bounded pool, the step bound alone (`steps <= n_blocks`)
  detects cycles too, since a valid free list cannot exceed the capacity. Floyd matters when there is no known bound.
- Follow-up: *prevent rather than detect* - poison freed blocks (0xDEADBEEF), keep an allocated bitmap to catch
  double free at `free()` time, compile the check in debug builds and run it from an idle hook.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
int main() {
    Solution s;
    assert(!s.hasCycle(nullptr));
    ListNode a(3), b(2), c(0), d(-4);
    a.next = &b; b.next = &c; c.next = &d;
    assert(!s.hasCycle(&a));
    d.next = &b;
    assert(s.hasCycle(&a));
    ListNode self(1);
    self.next = &self;
    assert(s.hasCycle(&self));
    ListNode one(1);
    assert(!s.hasCycle(&one));

    alignas(FreeBlock) static FreeBlock pool[8];
    const size_t bs = sizeof(FreeBlock);
    for (int i = 0; i < 7; ++i) pool[i].next = &pool[i + 1];
    pool[7].next = nullptr;
    assert(check_free_list(pool, pool, pool + 8, bs, 8) == FreeListStatus::Ok);
    pool[7].next = &pool[3];  // double free style loop
    assert(check_free_list(pool, pool, pool + 8, bs, 8) == FreeListStatus::Cycle);
    static FreeBlock outside;
    pool[7].next = &outside;  // wild pointer
    assert(check_free_list(pool, pool, pool + 8, bs, 8) == FreeListStatus::OutOfPool);
    assert(check_free_list(nullptr, pool, pool + 8, bs, 8) == FreeListStatus::Ok);
    puts("ok");
}
```
