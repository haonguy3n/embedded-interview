# 707. Design Linked List

**Difficulty:** Medium · **Pattern:** Sentinel node, ownership / RAII, pool allocation · **Link:** [LeetCode 707](https://leetcode.com/problems/design-linked-list/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Implement your own linked list supporting: read the value at an index, insert at the front, append at the back,
insert before a given index (index == length means append; beyond length means ignore), and delete at an index
(ignore if invalid). Indices are 0-based. Example: `addAtHead(1), addAtTail(3), addAtIndex(1,2)` gives `1->2->3`;
`get(1)=2`; `deleteAtIndex(1)` gives `1->3`.

## Key insight
- A **sentinel** (dummy) node removes every `if (head == nullptr)` / "is this the first node" special case: every
  real node always has a predecessor. Make it **circular and doubly linked** and the sentinel is also the tail's
  successor, so `addAtTail` is O(1) and there are no null checks at all.
- Walk from whichever end is closer: at most `size/2` hops.
- The list **owns** its nodes: destructor frees them; copy is disabled (declaring it also suppresses the implicit
  move). A hand-written move would have to re-point head/tail at the *new* sentinel's address, since the sentinel
  lives inside the object. ASan/LSan must be clean - that is what the interviewer is actually checking.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <utility>
using namespace std;

class MyLinkedList {
    struct Node { int val; Node* prev; Node* next; };
    Node sent_{0, &sent_, &sent_};                   // sentinel: sent_.next = head, sent_.prev = tail
    int size_ = 0;

    Node* at(int i) {                                // precondition 0 <= i < size_
        Node* p;
        if (i < size_ / 2) { p = sent_.next; while (i--) p = p->next; }
        else { p = sent_.prev; for (int k = size_ - 1; k > i; --k) p = p->prev; }
        return p;
    }
    void insert_before(Node* pos, int val) {
        Node* n = new Node{val, pos->prev, pos};
        pos->prev->next = n;
        pos->prev = n;
        ++size_;
    }

public:
    MyLinkedList() = default;
    MyLinkedList(const MyLinkedList&) = delete;      // owning raw pointers: no shallow copies
    MyLinkedList& operator=(const MyLinkedList&) = delete;
    ~MyLinkedList() {
        Node* p = sent_.next;
        while (p != &sent_) { Node* nx = p->next; delete p; p = nx; }
    }

    int get(int index) {
        if (index < 0 || index >= size_) return -1;
        return at(index)->val;
    }
    void addAtHead(int val) { insert_before(sent_.next, val); }
    void addAtTail(int val) { insert_before(&sent_, val); }
    void addAtIndex(int index, int val) {
        if (index < 0 || index > size_) return;      // LeetCode: > length is ignored
        insert_before(index == size_ ? &sent_ : at(index), val);
    }
    void deleteAtIndex(int index) {
        if (index < 0 || index >= size_) return;
        Node* n = at(index);
        n->prev->next = n->next;
        n->next->prev = n->prev;
        delete n;
        --size_;
    }
};
```

## Embedded variant
Same structure, but nodes come from a fixed **pool** with a free list (index-linked, `uint16_t`), so there is no
`new`/`delete`, no fragmentation, O(1) deterministic alloc/free, and "out of memory" is a return value. This is
the shape of RTOS message queues, DMA descriptor rings and request queues in an inference server.

```cpp
namespace emb {
template <std::size_t Cap>
class PoolList {
    static_assert(Cap > 0 && Cap < 0xFFFF);
    static constexpr uint16_t S = Cap;               // index of sentinel
    struct Node { int32_t val; uint16_t prev, next; };
    Node n_[Cap + 1];
    uint16_t free_;                                  // singly linked free list through .next
    uint16_t size_ = 0;
    static constexpr uint16_t kNil = 0xFFFF;

    uint16_t at(uint16_t i) const {
        uint16_t p = n_[S].next;
        while (i--) p = n_[p].next;
        return p;
    }
    bool insert_before(uint16_t pos, int32_t v) {
        if (free_ == kNil) return false;             // pool exhausted: caller decides (drop / backpressure)
        const uint16_t k = free_;
        free_ = n_[k].next;
        n_[k] = Node{v, n_[pos].prev, pos};
        n_[n_[pos].prev].next = k;
        n_[pos].prev = k;
        ++size_;
        return true;
    }

public:
    PoolList() : free_(0) {
        for (std::size_t i = 0; i < Cap; ++i) n_[i].next = (i + 1 < Cap) ? static_cast<uint16_t>(i + 1) : kNil;
        n_[S].prev = n_[S].next = S;
    }
    std::size_t size() const { return size_; }
    bool get(int i, int32_t* out) const {
        if (i < 0 || i >= size_) return false;
        *out = n_[at(static_cast<uint16_t>(i))].val;
        return true;
    }
    bool push_front(int32_t v) { return insert_before(n_[S].next, v); }
    bool push_back(int32_t v) { return insert_before(S, v); }
    bool insert(int i, int32_t v) {
        if (i < 0 || i > size_) return false;
        return insert_before(i == size_ ? S : at(static_cast<uint16_t>(i)), v);
    }
    bool erase(int i) {
        if (i < 0 || i >= size_) return false;
        const uint16_t k = at(static_cast<uint16_t>(i));
        n_[n_[k].prev].next = n_[k].next;
        n_[n_[k].next].prev = n_[k].prev;
        n_[k].next = free_;                          // return to pool
        free_ = k;
        --size_;
        return true;
    }
};
}  // namespace emb
```

## Complexity
- `get`, `addAtIndex`, `deleteAtIndex`: O(min(i, n-i)) (O(i) in the pool version); head/tail ops O(1). Space O(n).
- Every hop is a dependent load (pointer chasing): the CPU cannot prefetch, so a traversal costs ~1 cache miss per
  node when nodes are scattered on the heap. The pool version keeps nodes in one contiguous array, which helps a lot.

## Pitfalls
- Leaking nodes: no destructor, or deleting `p` and then reading `p->next` (use-after-free) - save `next` first.
- Rule of three/five: a raw-owning class with the implicit copy constructor double-frees. Delete or implement copy.
- `addAtIndex(size, v)` is a valid append; `index > size` must be ignored, `index < 0` too.
- Sentinel must never be deleted or counted; the circular sentinel must point to itself when empty.
- Pool version: `n_[k] = Node{v, n_[pos].prev, pos}` is safe only because `k` (from the free list) can never alias
  `pos` (in the list). A double `erase` of the same slot would corrupt the free list - keep indices private.

## Interview angle (senior)
- What's really being tested: **ownership and invariants**. Say them out loud: "the sentinel's next is head, prev is
  tail; empty iff sent.next == &sent; size matches the number of reachable nodes". Mention running under ASan/LSan.
- *"Would you use a linked list in an inference runtime?"* Rarely for data (contiguous arrays win on cache and
  SIMD), but yes for bookkeeping: free lists in a tensor arena, intrusive lists of pending requests, LRU recency
  (LC 146), timer wheels. Usually **intrusive** (links embedded in the object) and **pool-allocated**.
- *"No heap allowed?"* The pool version: static storage, O(1) alloc/free, capacity checked at compile time, failure
  is a `false` rather than `std::bad_alloc` (exceptions are often disabled on MCUs).
- *"Thread-safe?"* Mutex, or a lock-free SPSC ring buffer instead of a list - usually the better design.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <cstdio>
#include <list>
#include <random>
int main() {
    {
        MyLinkedList l;
        l.addAtHead(1); l.addAtTail(3); l.addAtIndex(1, 2);      // 1 2 3
        assert(l.get(1) == 2);
        l.deleteAtIndex(1);                                      // 1 3
        assert(l.get(1) == 3 && l.get(2) == -1 && l.get(-1) == -1);
        l.addAtIndex(5, 9);                                      // ignored
        l.addAtIndex(2, 4);                                      // append: 1 3 4
        assert(l.get(2) == 4);
        l.deleteAtIndex(0); l.deleteAtIndex(0); l.deleteAtIndex(0); l.deleteAtIndex(0);
        assert(l.get(0) == -1);
        l.addAtIndex(0, 7);                                      // insert into empty
        assert(l.get(0) == 7);
    }                                                            // destructor: LSan verifies no leak

    // randomized against std::list, both implementations
    std::mt19937 rng(11);
    MyLinkedList a;
    static emb::PoolList<32> b;
    std::list<int> ref;
    auto nth = [&](int i) { auto it = ref.begin(); std::advance(it, i); return it; };
    for (int it = 0; it < 50000; ++it) {
        const int op = static_cast<int>(rng() % 5), n = static_cast<int>(ref.size());
        const int i = static_cast<int>(rng() % (n + 3)) - 1, v = static_cast<int>(rng() % 100);
        if (op == 0) {
            int32_t got = 0;
            const bool ok = b.get(i, &got);
            const int want = (i >= 0 && i < n) ? *nth(i) : -1;
            assert(a.get(i) == want && ok == (want != -1) && (!ok || got == want));
        } else if (n >= 32) {                                    // keep within pool capacity
            a.deleteAtIndex(0); assert(b.erase(0)); ref.pop_front();
        } else if (op == 1) { a.addAtHead(v); assert(b.push_front(v)); ref.push_front(v); }
        else if (op == 2) { a.addAtTail(v); assert(b.push_back(v)); ref.push_back(v); }
        else if (op == 3) {
            a.addAtIndex(i, v);
            const bool ok = b.insert(i, v);
            assert(ok == (i >= 0 && i <= n));
            if (ok) ref.insert(nth(i), v);
        } else {
            a.deleteAtIndex(i);
            const bool ok = b.erase(i);
            assert(ok == (i >= 0 && i < n));
            if (ok) ref.erase(nth(i));
        }
        assert(b.size() == ref.size());
    }
    emb::PoolList<2> tiny;
    assert(tiny.push_back(1) && tiny.push_back(2) && !tiny.push_back(3));   // pool full
    assert(tiny.erase(0) && tiny.push_front(5));                            // slot reused
    puts("ok");
}
```
