# 297. Serialize and Deserialize Binary Tree

**Difficulty:** Hard · **Pattern:** Tree traversal (preorder with null markers) / encoding · **Link:** [LeetCode 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

> Listed under "skip" in the 48-hour sprint - included for completeness.

## Problem
Design a pair of functions: one turns a binary tree into a string, the other rebuilds an identical tree from that
string. The format is yours to choose. Example: the tree with root 1, left child 2, right child 3 (which has
children 4 and 5) must round-trip exactly.

## Key insight
- Preorder alone is ambiguous, but **preorder plus explicit null markers** determines the tree uniquely: every
  node token is followed by the encoding of its left subtree, then its right subtree, and `#` closes a branch.
- Decoding is a single left-to-right scan with a stack of **child slots to fill** (`TreeNode**`): pop a slot, fill
  it with the token, and if it was a node push its right and left slots. No recursion, no lookahead, no parse tree.
- Both directions are iterative, so a degenerate (linked-list-shaped) tree of depth 10^4 cannot overflow the
  call stack.
- Size: n nodes -> n values + (n + 1) null markers.

## Solution (C++, LeetCode signature)
```cpp
#include <charconv>
#include <cstddef>
#include <cstdint>
#include <string>
#include <string_view>
#include <system_error>
#include <vector>

// Provided by LeetCode.
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Text format: preorder, values separated by ',', '#' marks a null child.
// Example: 1,2,#,#,3,4,#,#,5,#,#   Iterative both ways: skewed trees (depth 10^4)
// must not recurse.
class Codec {
public:
    std::string serialize(TreeNode* root) {
        std::string out;
        std::vector<TreeNode*> stk{root};
        while (!stk.empty()) {
            TreeNode* node = stk.back();
            stk.pop_back();
            if (!out.empty()) out += ',';
            if (!node) { out += '#'; continue; }
            out += std::to_string(node->val);
            stk.push_back(node->right);          // right first so left is emitted first
            stk.push_back(node->left);
        }
        return out;
    }

    TreeNode* deserialize(std::string data) {
        // Stack of child *slots* still to be filled, in preorder. Each token fills
        // the top slot; a real node then opens its right and left slots.
        TreeNode* root = nullptr;
        std::vector<TreeNode**> slots{&root};
        const char* p = data.data();
        const char* end = p + data.size();
        while (p < end && !slots.empty()) {
            TreeNode** slot = slots.back();
            slots.pop_back();
            if (*p == '#') {
                ++p;
            } else {
                int v = 0;
                const auto [next, ec] = std::from_chars(p, end, v);  // handles '-', no locale/throw
                if (ec != std::errc{}) break;         // malformed: stop instead of looping forever
                p = next;
                *slot = new TreeNode(v);
                slots.push_back(&(*slot)->right);
                slots.push_back(&(*slot)->left);
            }
            if (p < end && *p == ',') ++p;
        }
        return root;
    }
};
```

## Embedded variant
```cpp
// Compact binary format for flash / wire: preorder, 1 tag byte per slot
// (0 = null, 1 = node) followed by the value as 4 bytes LITTLE-endian, written
// with shifts so the byte order is fixed regardless of the host CPU.
// Caller buffers, fixed node pool, explicit stacks: no heap, no recursion.
size_t serialize_bin(const TreeNode* root, uint8_t* buf, size_t cap,
                     const TreeNode** stk, size_t stk_cap) {
    size_t len = 0, top = 0;
    stk[top++] = root;
    while (top) {
        const TreeNode* node = stk[--top];
        if (len + (node ? 5 : 1) > cap) return 0;            // 0 = buffer too small
        buf[len++] = node ? 1 : 0;
        if (!node) continue;
        const uint32_t u = static_cast<uint32_t>(node->val);  // two's complement bits
        for (int b = 0; b < 4; ++b) buf[len++] = static_cast<uint8_t>(u >> (8 * b));
        if (top + 2 > stk_cap) return 0;
        stk[top++] = node->right;
        stk[top++] = node->left;
    }
    return len;
}

// Rebuilds into pool[0..pool_cap). Returns root (nullptr for an empty tree);
// *ok = false on truncated/malformed input or exhausted pool/stack.
TreeNode* deserialize_bin(const uint8_t* buf, size_t len, TreeNode* pool, size_t pool_cap,
                          TreeNode*** slots, size_t slots_cap, bool* ok) {
    TreeNode* root = nullptr;
    size_t pos = 0, used = 0, top = 0;
    slots[top++] = &root;
    *ok = false;
    while (top) {
        if (pos >= len) return nullptr;                       // truncated
        TreeNode** slot = slots[--top];
        const uint8_t tag = buf[pos++];
        if (tag == 0) { *slot = nullptr; continue; }
        if (tag != 1 || pos + 4 > len || used == pool_cap || top + 2 > slots_cap) return nullptr;
        uint32_t u = 0;
        for (int b = 0; b < 4; ++b) u |= static_cast<uint32_t>(buf[pos++]) << (8 * b);
        TreeNode* node = &pool[used++];
        *node = TreeNode(static_cast<int32_t>(u));            // well-defined since C++20
        *slot = node;
        slots[top++] = &node->right;
        slots[top++] = &node->left;
    }
    *ok = (pos == len);                                       // trailing garbage = malformed
    return root;
}
```

## Complexity
- O(n) time both ways, O(n) output; the explicit stack holds pending right slots, so it is O(height) - O(n) only
  for a degenerate chain. Size the embedded stacks as height + 2.
- Text: up to 12 bytes per node (`-2147483648,`) + 2 per null. Binary: exactly 5 bytes per node + 1 per null
  = 6n + 1 bytes, fixed-width so it can be parsed without scanning for delimiters.

## Pitfalls
- Recursion depth on skewed trees (the test builds a depth-20000 chain) - LeetCode passes recursive solutions,
  a 4-8 KB embedded task stack does not.
- `std::stoi` / `istringstream` are slow, throw, and depend on locale; `std::from_chars` is none of those.
  Remember negative values and INT_MIN.
- Endianness: `memcpy(&v, buf, 4)` writes host byte order - a file written on a big-endian DSP reads back wrong on
  a little-endian ARM. Serialize with explicit shifts (as above) and document the byte order.
- Untrusted input: validate tags, lengths, pool capacity and trailing bytes. A missing check turns a corrupted
  flash record into an out-of-bounds write.
- Converting uint32 -> int32 was implementation-defined before C++20; C++20 mandates two's complement, and on
  older standards use `memcpy` or an explicit branch.
- Ownership: `deserialize` returns heap nodes; the caller owns them (the test frees everything; ASan checks it).

## Interview angle (senior)
- **Where this is real:** decision trees / gradient-boosted trees on MCUs (TinyML models are often exported as
  flat arrays), k-d trees for point-cloud search, model graph formats. Senior answer: do not store pointers at
  all; store the tree as **flat arrays** (`left_idx[], right_idx[], feature[], threshold[]`, int16 indices) in
  flash, mmap-able, zero parsing, zero allocation. Pointer trees plus a serializer are the desktop answer.
- **Format design follow-ups:** versioning (header with magic + version + node count), alignment (4-byte aligned
  records let you read in place on Cortex-M, unaligned access faults on M0), checksums (CRC32 per blob), and
  sizes known up front so the loader can reject or pre-allocate before touching the payload.
- **Even more compact:** a structure bitstream (2 bits per node: has-left, has-right) plus a value array:
  n/4 bytes of shape instead of n + 1 tag bytes; values can then be delta- or varint-encoded (like protobuf).
- **BST special case (449):** preorder of a BST without null markers is enough - rebuild with (lo, hi) bounds.

## Quick test
```cpp
// standalone: paste into a file with the Solution and Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
#include <climits>
#include <cstdio>
#include <random>

static bool same(const TreeNode* a, const TreeNode* b) {      // recursion ok: test trees are small
    if (!a || !b) return a == b;
    return a->val == b->val && same(a->left, b->left) && same(a->right, b->right);
}
static void destroy(TreeNode* t) {
    std::vector<TreeNode*> stk{t};
    while (!stk.empty()) {
        TreeNode* n = stk.back(); stk.pop_back();
        if (n) { stk.push_back(n->left); stk.push_back(n->right); delete n; }
    }
}
static TreeNode* random_tree(std::mt19937& rng, int n) {      // random insertion shape
    TreeNode* root = nullptr;
    for (int i = 0; i < n; ++i) {
        TreeNode** slot = &root;
        while (*slot) slot = (rng() & 1) ? &(*slot)->left : &(*slot)->right;
        *slot = new TreeNode(static_cast<int>(rng()));         // full int range incl. negatives
    }
    return root;
}

int main() {
    Codec c;
    TreeNode* t = new TreeNode(1);
    t->left = new TreeNode(2);
    t->right = new TreeNode(3);
    t->right->left = new TreeNode(-4);
    t->right->right = new TreeNode(INT_MIN);
    const std::string s = c.serialize(t);
    assert(s == "1,2,#,#,3,-4,#,#,-2147483648,#,#");
    TreeNode* back = c.deserialize(s);
    assert(same(t, back));
    destroy(back);
    destroy(t);
    assert(c.serialize(nullptr) == "#" && c.deserialize("#") == nullptr);
    TreeNode* bad = c.deserialize("1,x,#");                    // malformed: terminates, no hang
    assert(bad && bad->val == 1 && !bad->left);
    destroy(bad);

    TreeNode* chain = nullptr;                                 // depth-20000 skewed tree
    for (int i = 0; i < 20000; ++i) { TreeNode* n = new TreeNode(i); n->left = chain; chain = n; }
    TreeNode* chain2 = c.deserialize(c.serialize(chain));
    assert(c.serialize(chain2) == c.serialize(chain));
    destroy(chain); destroy(chain2);

    std::mt19937 rng(4);
    std::vector<uint8_t> buf(64 * 5 + 64);
    std::vector<TreeNode> pool(64, TreeNode(0));
    std::vector<const TreeNode*> stk(128);
    std::vector<TreeNode**> slots(128);
    for (int it = 0; it < 300; ++it) {
        TreeNode* r = random_tree(rng, static_cast<int>(rng() % 60));
        TreeNode* r2 = c.deserialize(c.serialize(r));
        assert(same(r, r2));
        const size_t len = serialize_bin(r, buf.data(), buf.size(), stk.data(), stk.size());
        assert(len > 0);
        bool ok = false;
        TreeNode* r3 = deserialize_bin(buf.data(), len, pool.data(), pool.size(), slots.data(), slots.size(), &ok);
        assert(ok && same(r, r3));
        if (len > 1) {                                         // truncation is detected
            deserialize_bin(buf.data(), len - 1, pool.data(), pool.size(), slots.data(), slots.size(), &ok);
            assert(!ok);
        }
        destroy(r); destroy(r2);
    }
    const uint8_t le[] = {1, 0x78, 0x56, 0x34, 0x12, 0, 0};     // 0x12345678, fixed byte order
    bool ok = false;
    TreeNode* one = deserialize_bin(le, sizeof le, pool.data(), 1, slots.data(), slots.size(), &ok);
    assert(ok && one->val == 0x12345678 && !one->left && !one->right);
    puts("ok");
}
```
