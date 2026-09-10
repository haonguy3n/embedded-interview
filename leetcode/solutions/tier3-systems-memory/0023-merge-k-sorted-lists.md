# 23. Merge k Sorted Lists

**Difficulty:** Hard · **Pattern:** k-way merge (min-heap) / divide and conquer · **Link:** [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You receive k singly linked lists, each already sorted ascending, and must splice them into one sorted list.
Some lists may be empty and k may be 0. Example: `[1->4->5, 1->3->4, 2->6]` becomes `1->1->2->3->4->4->5->6`.

## Key insight
- **Min-heap of k heads:** the next output node is always the smallest current head. Pop it, append, push its
  successor. Each of the N nodes costs one O(log k) heap operation.
- **Divide and conquer:** merge lists pairwise in rounds (1+2, 3+4, ...), halving the count each round.
  log k rounds, each touching all N nodes: O(N log k), no heap, O(1) extra memory (iterative).
- Naive "merge into the accumulator one list at a time" is O(N k) - the first list's nodes get re-walked k times.
- Relink existing nodes; never allocate new ones.

## Solution (C++, LeetCode signature)
```cpp
#include <cstddef>
#include <cstdint>
#include <functional>
#include <queue>
#include <vector>
using namespace std;

struct ListNode {                                   // provided by LeetCode
    int val;
    ListNode* next;
    ListNode() : val(0), next(nullptr) {}
    explicit ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode* n) : val(x), next(n) {}
};

class Solution {
public:
    // Min-heap: O(N log k) time, O(k) extra space. Good when lists arrive as live streams.
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        auto cmp = [](const ListNode* a, const ListNode* b) { return a->val > b->val; };
        priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
        for (ListNode* l : lists) if (l) pq.push(l);
        ListNode dummy;
        ListNode* tail = &dummy;
        while (!pq.empty()) {
            ListNode* n = pq.top();
            pq.pop();
            tail->next = n;
            tail = n;
            if (n->next) pq.push(n->next);
        }
        tail->next = nullptr;
        return dummy.next;
    }

    // Divide and conquer, bottom-up: O(N log k) time, O(1) extra space (merges in place in `lists`).
    ListNode* mergeKListsDC(vector<ListNode*>& lists) {
        if (lists.empty()) return nullptr;
        for (size_t step = 1; step < lists.size(); step *= 2)
            for (size_t i = 0; i + step < lists.size(); i += 2 * step)
                lists[i] = merge2(lists[i], lists[i + step]);
        return lists[0];
    }

private:
    static ListNode* merge2(ListNode* a, ListNode* b) {
        ListNode dummy;
        ListNode* t = &dummy;
        while (a && b) {
            ListNode*& s = (b->val < a->val) ? b : a;  // take from a on ties: stable
            t->next = s;
            t = s;
            s = s->next;
        }
        t->next = a ? a : b;
        return dummy.next;
    }
};
```

## Embedded variant
The realistic form is **merging k sorted streams in arrays** (per-tile NMS candidates sorted by score, timestamped
samples from several sensors, sorted runs of an external sort from flash). Fixed-size cursor heap on the stack,
no allocation, writes to a caller buffer, stops when the buffer is full (top-N for free).

```cpp
namespace emb {
struct Run { const int32_t* data; std::size_t len; };

// Merges up to KMax sorted runs into out[0..cap). Returns elements written.
template <std::size_t KMax>
std::size_t kway_merge(const Run* runs, std::size_t k, int32_t* out, std::size_t cap) {
    if (k > KMax) return 0;
    struct Cur { int32_t v; uint16_t run; uint32_t pos; };
    Cur h[KMax];
    std::size_t hn = 0;
    auto less = [](const Cur& a, const Cur& b) { return a.v < b.v || (a.v == b.v && a.run < b.run); };
    auto sift_down = [&](std::size_t i) {
        for (;;) {
            std::size_t m = i, l = 2 * i + 1, r = l + 1;
            if (l < hn && less(h[l], h[m])) m = l;
            if (r < hn && less(h[r], h[m])) m = r;
            if (m == i) return;
            std::swap(h[i], h[m]);
            i = m;
        }
    };
    for (std::size_t r = 0; r < k; ++r)
        if (runs[r].len) h[hn++] = Cur{runs[r].data[0], static_cast<uint16_t>(r), 0};
    for (std::size_t i = hn / 2; i-- > 0;) sift_down(i);           // heapify O(k)
    std::size_t n = 0;
    while (hn && n < cap) {
        Cur& top = h[0];
        out[n++] = top.v;
        const Run& R = runs[top.run];
        if (++top.pos < R.len) top.v = R.data[top.pos];              // replace top: one sift, not pop+push
        else h[0] = h[--hn];
        sift_down(0);
    }
    return n;
}
}  // namespace emb
```

## Complexity
- Heap: O(N log k) time, O(k) space. D&C: O(N log k) time, O(1) space (bottom-up), O(log k) if recursive.
- Heap version touches each node once but every heap op is a few unpredictable branches; D&C re-walks every node
  log k times but each merge is two sequential streams - on arrays (not lists) that is prefetcher-friendly and can
  be vectorized (bitonic merge networks). For small k (<= 8) a linear min-scan over k heads beats both.
- Replace-top instead of pop+push halves heap work per element in the embedded variant.

## Pitfalls
- Pushing `nullptr` lists into the heap (dereferenced in the comparator). Filter empties.
- `priority_queue` is a max-heap by default: the comparator must be `a->val > b->val` for a min-heap.
- Forgetting `tail->next = nullptr` is harmless here (last node's next is already null) but matters if you ever
  cut a list mid-way; D&C `merge2` must attach the remainder.
- k = 0 -> return `nullptr`; `lists[0]` on an empty vector is UB.
- Stability: on ties prefer the earlier list if order among equals matters (it does for deterministic NMS output).

## Interview angle (senior)
- **Merging sorted streams** is the core of external sort (sorted runs spilled to flash, merged back with k small
  buffers), multi-sensor time alignment, merging per-tile or per-anchor candidate lists before NMS, top-k over
  sharded logits (merge only until k outputs - the `cap` parameter).
- *"Which one on an MCU?"* D&C on arrays needs a scratch buffer per merge (ping-pong), the heap needs O(k) and
  reads each input once - better when inputs are streamed from slow memory or DMA'd in chunks.
- *"Inputs don't fit in RAM?"* Double-buffered DMA per run: while the merge consumes buffer A of run r, DMA fills B.
  k runs * 2 buffers * chunk size is the RAM budget; pick chunk size to cover the flash latency.
- *"Parallel?"* D&C rounds are independent merges -> parallel across cores; or merge-path partitioning of a
  single merge.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cstdio>
#include <random>
static ListNode* build(const vector<int>& v, vector<ListNode>& pool) {   // nodes owned by pool: no leaks
    ListNode* head = nullptr;
    for (size_t i = v.size(); i-- > 0;) { pool.emplace_back(v[i], head); head = &pool.back(); }
    return head;
}
static vector<int> dump(ListNode* p) { vector<int> r; for (; p; p = p->next) r.push_back(p->val); return r; }
int main() {
    Solution s;
    for (int which = 0; which < 2; ++which) {
        auto run = [&](vector<vector<int>> in) {
            vector<ListNode> pool;
            pool.reserve(1000);                                  // no reallocation: pointers stay valid
            vector<ListNode*> lists;
            vector<int> all;
            for (auto& v : in) { lists.push_back(build(v, pool)); all.insert(all.end(), v.begin(), v.end()); }
            std::sort(all.begin(), all.end());
            ListNode* m = which ? s.mergeKListsDC(lists) : s.mergeKLists(lists);
            assert(dump(m) == all);
        };
        run({{1, 4, 5}, {1, 3, 4}, {2, 6}});
        run({});
        run({{}});
        run({{}, {1}, {}});
        run({{-5, -5, 0}, {-10}, {7, 8, 9}, {-5}});
        std::mt19937 rng(9 + which);
        for (int t = 0; t < 200; ++t) {
            vector<vector<int>> in(rng() % 9);
            for (auto& v : in) {
                v.resize(rng() % 12);
                for (int& x : v) x = static_cast<int>(rng() % 50) - 25;
                std::sort(v.begin(), v.end());
            }
            run(in);
        }
    }
    // embedded k-way merge, incl. empty runs and output cap
    const int32_t a[] = {1, 4, 9}, b[] = {2, 2, 10}, c[] = {0};
    const emb::Run runs[] = {{a, 3}, {b, 3}, {nullptr, 0}, {c, 1}};
    int32_t out[7];
    assert(emb::kway_merge<4>(runs, 4, out, 7) == 7);
    const int32_t want[] = {0, 1, 2, 2, 4, 9, 10};
    for (int i = 0; i < 7; ++i) assert(out[i] == want[i]);
    int32_t top3[3];
    assert(emb::kway_merge<4>(runs, 4, top3, 3) == 3 && top3[2] == 2);
    assert(emb::kway_merge<2>(runs, 4, out, 7) == 0);             // too many runs for KMax
    assert(emb::kway_merge<4>(runs, 0, out, 7) == 0);
    puts("ok");
}
```
