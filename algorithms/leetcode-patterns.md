# LeetCode Patterns for Embedded/Systems Interviews

Embedded interviews rarely ask hard DP. They ask **arrays, strings, two pointers, hash
maps, linked lists, bit manipulation, and a design question**, usually in C or C++ and
usually with a follow-up about memory. Know these ten patterns and you cover ~80%.

Say your complexity out loud, handle empty/1-element/overflow inputs, and mention where
you'd allocate. In C, always ask "who frees this?"

---

## 1. Two pointers
Sorted array, pair sums, in-place removal, palindromes, partitioning.
```c
/* two-sum on a SORTED array, O(n) time O(1) space */
int two_sum(const int *a, int n, int target, int *i, int *j) {
    int l = 0, r = n - 1;
    while (l < r) {
        long s = (long)a[l] + a[r];          // widen: overflow is the trap
        if (s == target) { *i = l; *j = r; return 1; }
        s < target ? l++ : r--;
    }
    return 0;
}
/* remove all occurrences of val in place, return new length */
int remove_val(int *a, int n, int val) {
    int k = 0;
    for (int i = 0; i < n; i++) if (a[i] != val) a[k++] = a[i];
    return k;
}
```
Classics: Two Sum II, 3Sum, Container With Most Water, Trapping Rain Water,
Remove Duplicates, Move Zeroes, Valid Palindrome, Sort Colors (Dutch flag).

## 2. Sliding window
Contiguous subarray/substring with a constraint.
```c
/* longest substring without repeating characters */
int longest_unique(const char *s) {
    int last[256]; for (int i = 0; i < 256; i++) last[i] = -1;
    int best = 0, start = 0;
    for (int i = 0; s[i]; i++) {
        unsigned char c = s[i];
        if (last[c] >= start) start = last[c] + 1;
        last[c] = i;
        if (i - start + 1 > best) best = i - start + 1;
    }
    return best;
}
```
Classics: Max Sum Subarray of size K, Longest Substring Without Repeating, Minimum Window
Substring, Longest Repeating Character Replacement, Fruit Into Baskets.

## 3. Hash map / frequency count
Anagrams, duplicates, two-sum unsorted, first unique char, group by key.
In C with a bounded alphabet, a 256-entry array **is** the hash map — say that, it shows
embedded thinking (no allocation, O(1), cache friendly).

## 4. Binary search (and "binary search the answer")
```c
int bsearch_idx(const int *a, int n, int key) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;         // NOT (lo+hi)/2 — overflow
        if (a[mid] == key) return mid;
        if (a[mid] < key) lo = mid + 1; else hi = mid - 1;
    }
    return -1;
}
```
Variants: first/last occurrence (lower/upper bound), rotated sorted array, search in a
matrix, sqrt(x), "minimum capacity to ship in D days". If the answer is monotonic, binary
search it.

## 5. Linked lists (the most-asked embedded structure)
```c
node_t *reverse(node_t *h) { node_t *p = NULL; while (h) { node_t *n = h->next; h->next = p; p = h; h = n; } return p; }

bool has_cycle(node_t *h) {                     // Floyd
    node_t *s = h, *f = h;
    while (f && f->next) { s = s->next; f = f->next->next; if (s == f) return true; }
    return false;
}

node_t *middle(node_t *h) { node_t *s=h,*f=h; while(f&&f->next){s=s->next;f=f->next->next;} return s; }

node_t *merge(node_t *a, node_t *b) {           // merge two sorted lists
    node_t dummy = {0}, *t = &dummy;            // dummy head kills all the edge cases
    while (a && b) { node_t **m = (a->val <= b->val) ? &a : &b; t->next = *m; *m = (*m)->next; t = t->next; }
    t->next = a ? a : b;
    return dummy.next;
}
```
Also: remove Nth from end (two pointers n apart), detect cycle start, LRU cache
(hash map + doubly linked list), reverse in k-groups, intersection of two lists.
Kernel-flavoured follow-up: intrusive lists (`list_head` + `container_of`) — why does the
kernel embed the node in the object instead of pointing at it? (No allocation, one object
can be on several lists, O(1) removal given the element.)

## 6. Stack / queue / monotonic stack
Valid parentheses, min stack (`O(1)` min via a second stack), evaluate RPN, next greater
element, largest rectangle in histogram, implement a queue with two stacks (and vice versa),
**circular buffer** (see [../c/bit-manipulation.md](../c/bit-manipulation.md) — the embedded
version of "design a queue").

## 7. Trees
```c
/* iterative inorder — they often ask for the no-recursion version (bounded stack!) */
void inorder(node_t *root) {
    node_t *stack[64]; int sp = 0, *out;
    node_t *cur = root;
    while (cur || sp) {
        while (cur) { stack[sp++] = cur; cur = cur->left; }
        cur = stack[--sp];
        visit(cur);
        cur = cur->right;
    }
}
```
BFS (level order, queue) vs DFS (pre/in/post, stack or recursion), height, balanced check,
lowest common ancestor, validate BST (pass min/max bounds, not just compare children),
serialize/deserialize, invert. Trie for prefix matching (also used for IP route lookup —
a good embedded tie-in).

## 8. Sorting & searching facts they check
| Algorithm | Avg | Worst | Space | Stable |
|---|---|---|---|---|
| Quick | n log n | n² | log n | no |
| Merge | n log n | n log n | n | yes |
| Heap | n log n | n log n | 1 | no |
| Insertion | n² | n² | 1 | yes |
| Counting/Radix | n+k | n+k | n+k | yes |
Embedded angle: **insertion sort** wins for n < ~20 and is what `qsort` falls back to;
**heapsort** has no recursion and O(1) space (good for constrained stacks); **merge sort**
is the one for linked lists; counting sort when the key range is small (e.g. sorting ADC
buckets). `qsort` in C needs a comparator returning <0/0/>0 — write it without subtracting
(overflow).

## 9. Bit manipulation
See [../c/bit-manipulation.md](../c/bit-manipulation.md). Single Number (XOR everything),
number of 1 bits, power of two, reverse bits, missing number, swap without temp,
counting bits, subsets via bitmask.

## 10. Dynamic programming (the light version they ask)
Fibonacci with memo/iterative O(1) space, climbing stairs, house robber, coin change,
longest common subsequence, edit distance, 0/1 knapsack, max subarray (**Kadane's**):
```c
int max_subarray(const int *a, int n) {
    int best = a[0], cur = a[0];
    for (int i = 1; i < n; i++) { cur = a[i] > cur + a[i] ? a[i] : cur + a[i]; if (cur > best) best = cur; }
    return best;
}
```

---

## Complexity cheat sheet
| Structure | Access | Search | Insert | Delete | Notes |
|---|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) | cache-friendly — often beats "better" structures |
| Sorted array | O(1) | O(log n) | O(n) | O(n) | |
| Linked list | O(n) | O(n) | O(1)* | O(1)* | *given the node; pointer chasing = cache misses |
| Hash table | — | O(1) avg | O(1) avg | O(1) avg | O(n) worst; needs allocation |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(log n) | ordered iteration |
| Heap | O(1) min | O(n) | O(log n) | O(log n) | priority queues, timer wheels |
| Ring buffer | O(1) | — | O(1) | O(1) | **the embedded default** |

## Embedded-flavoured follow-ups you should expect
- "Now do it without `malloc`." → fixed-size arrays, caller-provided buffers, pools.
- "Now do it with O(1) extra space." → in-place, two pointers, XOR tricks.
- "This runs in an ISR — what changes?" → no allocation, no blocking, bounded time.
- "How big is the stack usage?" → convert recursion to iteration, bound the depth.
- "What if n is 10 million?" → memory layout, cache behaviour, streaming instead of loading.

See also: [embedded-coding-problems.md](embedded-coding-problems.md)
