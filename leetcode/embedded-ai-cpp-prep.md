# LeetCode Prep - C++ / Embedded AI Interview (Senior)

An embedded-AI interview loop is usually three things stapled together:

1. **A systems/embedded coding round** - pointers, raw memory, bit twiddling, fixed-size buffers, no-STL habits, cache-friendly loops.
2. **An ML-inference-flavored coding round** - tensor/array manipulation, quantized (int8/int16) arithmetic, sliding windows over feature maps, kernel-style loops, numerics care.
3. **At senior level: a design + depth round** - memory/latency/power budgets, model deployment trade-offs, concurrency and real-time behavior, and how you validate that a quantized model on a device is actually correct.

The list below is ordered by how often each pattern shows up. Problem IDs are LeetCode numbers - search by number to avoid title-matching mistakes. **Every problem, drill and capstone links to a worked solution** in [`solutions/`](solutions/README.md) (C++20, compiled and tested with `-Wall -Wextra -fsanitize=address,undefined`; each file has a LeetCode-signature solution, an embedded/no-heap variant where it matters, pitfalls, senior follow-ups and a quick test).

**Contents:** [Tier 0](#tier-0---warm-up--must-be-automatic-do-these-first) · [Tier 1](#tier-1---bit-manipulation--fixed-point-numerics-highest-signal-for-embedded) · [Tier 2](#tier-2---arrays-sliding-windows-convolution-style-loops) · [Tier 3](#tier-3---systems--memory-model-round) · [Tier 4](#tier-4---ml-algorithm-round-dp-graphs-search) · [Tier 5 capstones](#tier-5---capstone-problems-simulate-the-real-round) · [Tier 6 senior](#tier-6---senior-additions-new) · [Drills](#custom-drills-index) · [Senior depth](#senior-depth-round---topics-you-must-be-able-to-talk-through) · [Schedule](#5-week-schedule)

---

## Tier 0 - Warm-up / must be automatic (do these first)

| # | Problem | Difficulty | Why it matters here | Solution |
|---|---------|-----------|---------------------|----------|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Baseline hash-map fluency | [solution](solutions/tier0-warmup/0001-two-sum.md) |
| 121 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | Single-pass streaming min/max | [solution](solutions/tier0-warmup/0121-best-time-to-buy-and-sell-stock.md) |
| 26 | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Easy | In-place compaction = ring-buffer/sample-buffer dedup | [solution](solutions/tier0-warmup/0026-remove-duplicates-from-sorted-array.md) |
| 283 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) | Easy | In-place sparse compaction (sparse tensors) | [solution](solutions/tier0-warmup/0283-move-zeroes.md) |
| 905 | [Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/) | Easy | Same idea, different predicate | [solution](solutions/tier0-warmup/0905-sort-array-by-parity.md) |
| 88 | [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) | Easy | Merging sorted streams, backwards write | [solution](solutions/tier0-warmup/0088-merge-sorted-array.md) |
| 136 | [Single Number](https://leetcode.com/problems/single-number/) | Easy | XOR - the embedded classic | [solution](solutions/tier0-warmup/0136-single-number.md) |
| 191 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | Easy | `std::popcount` / SWAR bit counting | [solution](solutions/tier0-warmup/0191-number-of-1-bits.md) |
| 9 | [Palindrome Number](https://leetcode.com/problems/palindrome-number/) | Easy | Integer-only, no-string discipline | [solution](solutions/tier0-warmup/0009-palindrome-number.md) |

**Drill:** write each one twice - once with STL, once with raw `int*` + length and no allocation (every solution file shows both).

---

## Tier 1 - Bit manipulation & fixed-point numerics (highest signal for embedded)

| # | Problem | Difficulty | Embedded AI link | Solution |
|---|---------|-----------|------------------|----------|
| 190 | [Reverse Bits](https://leetcode.com/problems/reverse-bits/) | Easy | Bit-order in packed formats | [solution](solutions/tier1-bits-fixed-point/0190-reverse-bits.md) |
| 338 | [Counting Bits](https://leetcode.com/problems/counting-bits/) | Easy | DP over bit widths, branch-free loops | [solution](solutions/tier1-bits-fixed-point/0338-counting-bits.md) |
| 201 | [Bitwise AND of Numbers Range](https://leetcode.com/problems/bitwise-and-of-numbers-range/) | Medium | Common-prefix / alignment math | [solution](solutions/tier1-bits-fixed-point/0201-bitwise-and-of-numbers-range.md) |
| 137 | [Single Number II](https://leetcode.com/problems/single-number-ii/) | Medium | Mod-3 counters, bit-plane tricks | [solution](solutions/tier1-bits-fixed-point/0137-single-number-ii.md) |
| 260 | [Single Number III](https://leetcode.com/problems/single-number-iii/) | Medium | Lowbit `x & -x` isolation (on unsigned) | [solution](solutions/tier1-bits-fixed-point/0260-single-number-iii.md) |
| 393 | [UTF-8 Validation](https://leetcode.com/problems/utf-8-validation/) | Medium | Variable-length bit-field decoding (bitstreams, tokenizer byte input) | [solution](solutions/tier1-bits-fixed-point/0393-utf-8-validation.md) |
| 477 | [Total Hamming Distance](https://leetcode.com/problems/total-hamming-distance/) | Medium | Bit-plane transposition - literally how you pack int8 tensors | [solution](solutions/tier1-bits-fixed-point/0477-total-hamming-distance.md) |
| 187 | [Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) | Medium | 2-bit base encoding into a rolling integer | [solution](solutions/tier1-bits-fixed-point/0187-repeated-dna-sequences.md) |
| 29 | [Divide Two Integers](https://leetcode.com/problems/divide-two-integers/) | Medium | No-`/` no-`*` arithmetic (targets without a hardware divider, e.g. Cortex-M0) | [solution](solutions/tier1-bits-fixed-point/0029-divide-two-integers.md) |
| 50 | [Pow(x, n)](https://leetcode.com/problems/powx-n/) | Medium | Binary exponentiation; numerics round | [solution](solutions/tier1-bits-fixed-point/0050-powx-n.md) |
| 69 | [Sqrt(x)](https://leetcode.com/problems/sqrtx/) | Easy | Integer Newton / binary search - fixed-point norms (L2-normalizing embeddings) | [solution](solutions/tier1-bits-fixed-point/0069-sqrtx.md) |
| 372 | [Super Pow](https://leetcode.com/problems/super-pow/) | Medium | Modular arithmetic, overflow control | [solution](solutions/tier1-bits-fixed-point/0372-super-pow.md) |

**Key skill these test:** operating on bit-planes, avoiding branches, and never overflowing. In real kernels, `int8 x int8 -> int32` accumulate is the whole ballgame.

### Custom drill (write these yourself, no LeetCode equivalent)

```cpp
// 1. Fixed-point Q15 multiply: (a*b) >> 15 with rounding (+0x4000 = round-half-up),
//    saturating the single overflow case (-32768 * -32768). int16*int16 fits in int32 - no 64-bit needed.
int16_t mul_q15(int16_t a, int16_t b);

// 2. Clamp int32 accumulator to int8 with rounding-to-nearest (TFLite requantize:
//    SQRDMULH + rounding right shift + zero point + saturate).
int8_t requantize(int32_t acc, int32_t mult, int shift, int zero_point);

// 3. fp32 -> bfloat16 -> fp32 round trip (truncate vs round-to-nearest-even; don't round NaN into Inf).
uint16_t to_bf16(float f);

// 4. Bit-transpose an 8x8 block of bytes into 8 bit-planes (SWAR, no loops over bits).
void transpose8x8(const uint8_t in[8], uint8_t out[8]);
```

Solutions: [D01 mul_q15](solutions/drills/d01-mul-q15.md) · [D02 requantize](solutions/drills/d02-requantize.md) · [D03 fp32 <-> bf16](solutions/drills/d03-fp32-bf16.md) · [D04 8x8 bit transpose](solutions/drills/d04-transpose-8x8-bitplanes.md) · senior follow-up: [D07 float scale -> multiplier + shift](solutions/drills/d07-quantize-multiplier.md)

These are the "hidden round" in many embedded-ML interviews. Being able to write #1 and #2 from memory in 10 minutes is a strong differentiator. At senior level, expect the follow-up "where did `mult` and `shift` come from?" - that is D07.

---

## Tier 2 - Arrays, sliding windows, convolution-style loops

| # | Problem | Difficulty | Embedded AI link | Solution |
|---|---------|-----------|------------------|----------|
| 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Kadane - streaming reduction | [solution](solutions/tier2-arrays-stencils/0053-maximum-subarray.md) |
| 152 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | Medium | Numeric-range tracking, symmetric to accumulator saturation | [solution](solutions/tier2-arrays-stencils/0152-maximum-product-subarray.md) |
| 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium | Two-pointer over buffer bounds | [solution](solutions/tier2-arrays-stencils/0011-container-with-most-water.md) |
| 42 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Hard | Prefix maxima - two passes vs one, cache tradeoff | [solution](solutions/tier2-arrays-stencils/0042-trapping-rain-water.md) |
| 239 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Hard | Monotonic deque = pooling-window max | [solution](solutions/tier2-arrays-stencils/0239-sliding-window-maximum.md) |
| 209 | [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | Thresholded accumulation | [solution](solutions/tier2-arrays-stencils/0209-minimum-size-subarray-sum.md) |
| 560 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix-sum + hash, streaming windows | [solution](solutions/tier2-arrays-stencils/0560-subarray-sum-equals-k.md) |

**Then the ones that are almost literally kernel code:**

| # | Problem | Difficulty | Embedded AI link | Solution |
|---|---------|-----------|------------------|----------|
| 48 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | Medium | In-place transpose (NCHW vs NHWC-adjacent layout work) | [solution](solutions/tier2-arrays-stencils/0048-rotate-image.md) |
| 54 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | Medium | Non-contiguous access patterns / memory layout cost | [solution](solutions/tier2-arrays-stencils/0054-spiral-matrix.md) |
| 289 | [Game of Life](https://leetcode.com/problems/game-of-life/) | Medium | 3x3 stencil over a feature map, in-place, bit-packed state | [solution](solutions/tier2-arrays-stencils/0289-game-of-life.md) |
| 661 | [Image Smoother](https://leetcode.com/problems/image-smoother/) | Easy | 3x3 box (average) filter | [solution](solutions/tier2-arrays-stencils/0661-image-smoother.md) |
| 733 | [Flood Fill](https://leetcode.com/problems/flood-fill/) | Easy | Region growing / connected components on masks | [solution](solutions/tier2-arrays-stencils/0733-flood-fill.md) |
| 74 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | Medium | Row-major index math: `idx = y*W + x` | [solution](solutions/tier2-arrays-stencils/0074-search-a-2d-matrix.md) |
| 240 | [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Medium | Staircase search, O(W+H) | [solution](solutions/tier2-arrays-stencils/0240-search-a-2d-matrix-ii.md) |
| 73 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | Medium | In-place flag encoding in the buffer itself (memory-constrained) | [solution](solutions/tier2-arrays-stencils/0073-set-matrix-zeroes.md) |
| 31 | [Next Permutation](https://leetcode.com/problems/next-permutation/) | Medium | In-place, constant extra memory discipline | [solution](solutions/tier2-arrays-stencils/0031-next-permutation.md) |

**When solving 289 and 661, do not allocate a second buffer.** Implement them with bit-packed state or sentinel encoding. That constraint is the actual test in interviews for embedded vision roles.

---

## Tier 3 - Systems / memory-model round

| # | Problem | Difficulty | Embedded AI link | Solution |
|---|---------|-----------|------------------|----------|
| 146 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | Medium | Doubly-linked list + hash; KV-cache / layer-buffer eviction | [solution](solutions/tier3-systems-memory/0146-lru-cache.md) |
| 460 | [LFU Cache](https://leetcode.com/problems/lfu-cache/) | Hard | Policy design under memory caps | [solution](solutions/tier3-systems-memory/0460-lfu-cache.md) |
| 707 | [Design Linked List](https://leetcode.com/problems/design-linked-list/) | Medium | Pointer manipulation without leaking | [solution](solutions/tier3-systems-memory/0707-design-linked-list.md) |
| 23 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | Heap-driven merge of sorted streams | [solution](solutions/tier3-systems-memory/0023-merge-k-sorted-lists.md) |
| 225 | [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | Easy | Buffer discipline | [solution](solutions/tier3-systems-memory/0225-implement-stack-using-queues.md) |
| 232 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | Easy | Amortized O(1), ring-buffer mentality | [solution](solutions/tier3-systems-memory/0232-implement-queue-using-stacks.md) |
| 622 | [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) | Medium | **The ring buffer** - canonical for DMA/audio/streaming input | [solution](solutions/tier3-systems-memory/0622-design-circular-queue.md) |
| 641 | [Design Circular Deque](https://leetcode.com/problems/design-circular-deque/) | Medium | Same, double-ended | [solution](solutions/tier3-systems-memory/0641-design-circular-deque.md) |
| 208 | [Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/) | Medium | Tokenizer / keyword lookup in fixed vocab | [solution](solutions/tier3-systems-memory/0208-implement-trie-prefix-tree.md) |

### Custom drills

```cpp
// Fixed-capacity ring buffer, power-of-two size, no modulo, no allocation.
template <typename T, size_t N>
class RingBuffer {
  static_assert(N && (N & (N - 1)) == 0, "N must be a power of two");
  T buf[N];                 // requires default-constructible T (see D05 for the aligned-storage variant)
  size_t head = 0, tail = 0; // free-running; unsigned wraparound keeps head - tail correct
public:
  bool push(const T& v);   // false when full
  bool pop(T& out);        // false when empty
  size_t size() const { return head - tail; }
};

// Arena/bump allocator over a byte pool, 16-byte aligned, no free().
// Review fix: the earlier sketch used `static inline uint8_t pool[...]`, which makes EVERY Arena
// instance share one pool (two arenas hand out the same memory). Give each arena its own storage.
template <size_t Bytes>
class Arena {
  alignas(16) uint8_t pool[Bytes];
  size_t off = 0;
public:
  void* alloc(size_t n, size_t align = 16);   // return nullptr instead of throwing
  void reset() { off = 0; }
};
```

Solutions: [D05 ring buffer](solutions/drills/d05-ring-buffer.md) · [D06 arena allocator](solutions/drills/d06-arena-allocator.md) · senior: [D08 lock-free SPSC queue](solutions/drills/d08-spsc-lockfree-queue.md) · [D09 fixed-block pool](solutions/drills/d09-pool-allocator.md) · [D10 tensor memory planner](solutions/drills/d10-tensor-memory-planner.md)

Embedded-ML interviewers love asking "what happens when `alloc` fails?" - the answer is a status code and a fallback plan, never an exception.

---

## Tier 4 - ML-algorithm round (DP, graphs, search)

| # | Problem | Difficulty | Embedded AI link | Solution |
|---|---------|-----------|------------------|----------|
| 300 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | O(n log n) patience sort; also sequence labeling | [solution](solutions/tier4-dp-graphs/0300-longest-increasing-subsequence.md) |
| 322 | [Coin Change](https://leetcode.com/problems/coin-change/) | Medium | Quantization bucket / resource allocation DP | [solution](solutions/tier4-dp-graphs/0322-coin-change.md) |
| 518 | [Coin Change II](https://leetcode.com/problems/coin-change-ii/) | Medium | Combinatorial counting under a budget (loop order matters) | [solution](solutions/tier4-dp-graphs/0518-coin-change-ii.md) |
| 198 | [House Robber](https://leetcode.com/problems/house-robber/) | Medium | Constraint DP = layer scheduling under memory limits | [solution](solutions/tier4-dp-graphs/0198-house-robber.md) |
| 72 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | Medium | Sequence alignment; O(min(m,n)) space variant | [solution](solutions/tier4-dp-graphs/0072-edit-distance.md) |
| 1143 | [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | CTC-ish alignment intuition | [solution](solutions/tier4-dp-graphs/1143-longest-common-subsequence.md) |
| 62 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | Medium | Grid DP; overflow-safe nCk | [solution](solutions/tier4-dp-graphs/0062-unique-paths.md) |
| 64 | [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | Medium | Grid DP, rolling rows = Viterbi / DTW-style decoding | [solution](solutions/tier4-dp-graphs/0064-minimum-path-sum.md) |
| 200 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | Connected components on segmentation masks | [solution](solutions/tier4-dp-graphs/0200-number-of-islands.md) |
| 994 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium | Multi-source BFS = distance transform | [solution](solutions/tier4-dp-graphs/0994-rotting-oranges.md) |
| 743 | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium | Dijkstra - task/graph scheduling across cores | [solution](solutions/tier4-dp-graphs/0743-network-delay-time.md) |
| 787 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Medium | Bounded-hop shortest path | [solution](solutions/tier4-dp-graphs/0787-cheapest-flights-within-k-stops.md) |
| 55 | [Jump Game](https://leetcode.com/problems/jump-game/) | Medium | Greedy reachability | [solution](solutions/tier4-dp-graphs/0055-jump-game.md) |
| 45 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Medium | BFS-by-levels greedy | [solution](solutions/tier4-dp-graphs/0045-jump-game-ii.md) |
| 279 | [Perfect Squares](https://leetcode.com/problems/perfect-squares/) | Medium | Same DP as Coin Change with squares | [solution](solutions/tier4-dp-graphs/0279-perfect-squares.md) |
| 139 | [Word Break](https://leetcode.com/problems/word-break/) | Medium | Tokenization / vocabulary matching | [solution](solutions/tier4-dp-graphs/0139-word-break.md) |
| 215 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Quickselect vs heap - top-k over logits | [solution](solutions/tier4-dp-graphs/0215-kth-largest-element-in-an-array.md) |

For every DP here, write the **space-optimized** version (rolling rows). Embedded interviews care more about the 2-row variant than the full table - each solution file includes it.

Extras (on the sprint's skip list, solved for completeness): [4 Median of Two Sorted Arrays](solutions/extras/0004-median-of-two-sorted-arrays.md) · [297 Serialize and Deserialize Binary Tree](solutions/extras/0297-serialize-and-deserialize-binary-tree.md)

---

## Tier 5 - Capstone problems (simulate the real round)

These combine multiple threads. Do them on a timer, 45 minutes each, in C++ with no IDE autocomplete. Each solution starts with the clarifying questions you should ask before coding.

| # | Capstone | What it proves | Solution |
|---|----------|----------------|----------|
| C01 | **`Conv2D` naive + `im2col`** - NCHW fp32, 3x3, stride 1; explain why `im2col` trades memory for sequential access | Loop nests, layout, memory/compute tradeoff | [solution](solutions/capstones/c01-conv2d-naive-im2col.md) |
| C02 | **Int8 quantized fully-connected layer** - per-tensor scale/zero-point, int32 accumulation, requantize, saturate | Quantized arithmetic end to end | [solution](solutions/capstones/c02-int8-fully-connected.md) |
| C03 | **Softmax, numerically stable + int8** - max-subtraction; fixed-point variant and where precision dies | Numerics | [solution](solutions/capstones/c03-softmax-stable-and-int8.md) |
| C04 | **Top-k / NMS** - IoU, sort-then-scan, in-place greedy variant | Post-processing | [solution](solutions/capstones/c04-topk-nms.md) |
| C05 | **Dot-product similarity search** - cosine over an embedding table, SoA vs AoS, int8 dot | Data layout, vectorization | [solution](solutions/capstones/c05-similarity-search-soa-aos.md) |
| C06 | **[LRU Cache](https://leetcode.com/problems/lru-cache/) under a hard constraint** - no `std::list`, compile-time capacity | No-heap data structures | [solution](solutions/capstones/c06-lru-fixed-capacity-no-stl.md) |
| C07 | **[Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) extended** - drop-newest vs overwrite-oldest vs block, with telemetry | Streaming policy design | [solution](solutions/capstones/c07-circular-queue-overflow-policies.md) |

Senior capstones (new) are in [Tier 6](#senior-capstones-new).

---

## Tier 6 - Senior additions (new)

What changes at senior level: the problems are rarely harder, but **the follow-ups are**. Expect "now do it with no heap", "now it runs in an ISR", "now the tensor doesn't fit in SRAM", "prove it can't overflow", and "how would you test this on-target?". These problems are picked because they open exactly those conversations.

### Pointers and integer safety (still asked, and graded harder)

| # | Problem | Difficulty | Senior embedded angle | Solution |
|---|---------|-----------|----------------------|----------|
| 206 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Pointer hygiene; iterative over recursive on small stacks | [solution](solutions/tier6-senior/0206-reverse-linked-list.md) |
| 141 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Detecting corrupted free-lists / linked structures | [solution](solutions/tier6-senior/0141-linked-list-cycle.md) |
| 142 | [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | Medium | Floyd entry point - be ready to prove it | [solution](solutions/tier6-senior/0142-linked-list-cycle-ii.md) |
| 138 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | Medium | Deep-copying pointer graphs / relocating a graph into a new arena | [solution](solutions/tier6-senior/0138-copy-list-with-random-pointer.md) |
| 7 | [Reverse Integer](https://leetcode.com/problems/reverse-integer/) | Medium | Detect overflow *before* it happens, no 64-bit | [solution](solutions/tier6-senior/0007-reverse-integer.md) |
| 8 | [String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/) | Medium | Parsing untrusted input with saturation (config, protocol fields) | [solution](solutions/tier6-senior/0008-string-to-integer-atoi.md) |
| 371 | [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) | Medium | Adder logic; do it on unsigned to avoid UB | [solution](solutions/tier6-senior/0371-sum-of-two-integers.md) |
| 268 | [Missing Number](https://leetcode.com/problems/missing-number/) | Easy | XOR vs sum (overflow) | [solution](solutions/tier6-senior/0268-missing-number.md) |

### Signal and tensor arrays

| # | Problem | Difficulty | Senior embedded angle | Solution |
|---|---------|-----------|----------------------|----------|
| 2090 | [K Radius Subarray Averages](https://leetcode.com/problems/k-radius-subarray-averages/) | Medium | Moving-average FIR filter; streaming with a ring buffer | [solution](solutions/tier6-senior/2090-k-radius-subarray-averages.md) |
| 162 | [Find Peak Element](https://leetcode.com/problems/find-peak-element/) | Medium | Peak detection in sensor signals | [solution](solutions/tier6-senior/0162-find-peak-element.md) |
| 33 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Searching a wrapped ring buffer of timestamps | [solution](solutions/tier6-senior/0033-search-in-rotated-sorted-array.md) |
| 304 | [Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) | Medium | Integral image / summed-area table | [solution](solutions/tier6-senior/0304-range-sum-query-2d-immutable.md) |
| 1314 | [Matrix Block Sum](https://leetcode.com/problems/matrix-block-sum/) | Medium | O(1)-per-pixel box filter | [solution](solutions/tier6-senior/1314-matrix-block-sum.md) |
| 566 | [Reshape the Matrix](https://leetcode.com/problems/reshape-the-matrix/) | Easy | Tensor reshape = zero-copy view vs copy; strides | [solution](solutions/tier6-senior/0566-reshape-the-matrix.md) |
| 867 | [Transpose Matrix](https://leetcode.com/problems/transpose-matrix/) | Easy | Layout transforms; cache-blocked transpose | [solution](solutions/tier6-senior/0867-transpose-matrix.md) |
| 766 | [Toeplitz Matrix](https://leetcode.com/problems/toeplitz-matrix/) | Easy | Convolution-as-matmul structure; one-row streaming check | [solution](solutions/tier6-senior/0766-toeplitz-matrix.md) |
| 84 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Hard | Monotonic stack with sentinel | [solution](solutions/tier6-senior/0084-largest-rectangle-in-histogram.md) |

### Top-k and streaming statistics

| # | Problem | Difficulty | Senior embedded angle | Solution |
|---|---------|-----------|----------------------|----------|
| 295 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Hard | Median filter; histogram median for uint8 pixels | [solution](solutions/tier6-senior/0295-find-median-from-data-stream.md) |
| 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Bucket sort O(n) vs heap | [solution](solutions/tier6-senior/0347-top-k-frequent-elements.md) |
| 973 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | Medium | kNN without `sqrt`; int64 squared distances | [solution](solutions/tier6-senior/0973-k-closest-points-to-origin.md) |

### Graph scheduling and model partitioning

| # | Problem | Difficulty | Senior embedded angle | Solution |
|---|---------|-----------|----------------------|----------|
| 207 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Cycle detection in an operator graph | [solution](solutions/tier6-senior/0207-course-schedule.md) |
| 210 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | Medium | Topological order = operator execution order | [solution](solutions/tier6-senior/0210-course-schedule-ii.md) |
| 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Medium | Tensor lifetimes -> memory planning (see D10) | [solution](solutions/tier6-senior/0056-merge-intervals.md) |
| 621 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | Medium | Scheduling with cooldown on an accelerator | [solution](solutions/tier6-senior/0621-task-scheduler.md) |
| 1011 | [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | Medium | Binary search on answer = splitting layers into D pipeline stages | [solution](solutions/tier6-senior/1011-capacity-to-ship-packages-within-d-days.md) |
| 410 | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | Hard | Model partitioning across NPUs/devices; DP when cut cost varies | [solution](solutions/tier6-senior/0410-split-array-largest-sum.md) |

### Fixed-memory design and concurrency

| # | Problem | Difficulty | Senior embedded angle | Solution |
|---|---------|-----------|----------------------|----------|
| 706 | [Design HashMap](https://leetcode.com/problems/design-hashmap/) | Easy | Open addressing, tombstones, no heap | [solution](solutions/tier6-senior/0706-design-hashmap.md) |
| 981 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | Medium | Sensor-log lookup by timestamp | [solution](solutions/tier6-senior/0981-time-based-key-value-store.md) |
| 1114 | [Print in Order](https://leetcode.com/problems/print-in-order/) | Easy | mutex/condvar vs semaphore vs atomic wait; memory ordering | [solution](solutions/tier6-senior/1114-print-in-order.md) |
| 1115 | [Print FooBar Alternately](https://leetcode.com/problems/print-foobar-alternately/) | Medium | Ping-pong handoff (ISR -> task pattern) | [solution](solutions/tier6-senior/1115-print-foobar-alternately.md) |
| 1117 | [Building H2O](https://leetcode.com/problems/building-h2o/) | Medium | Counting semaphores + barrier | [solution](solutions/tier6-senior/1117-building-h2o.md) |
| 1195 | [Fizz Buzz Multithreaded](https://leetcode.com/problems/fizz-buzz-multithreaded/) | Medium | Condvar predicates, spurious wakeups, clean shutdown | [solution](solutions/tier6-senior/1195-fizz-buzz-multithreaded.md) |

For the concurrency problems, be ready to map each primitive to its RTOS equivalent (binary/counting semaphore, event flags, message queue) and to explain priority inversion and why you never block in an ISR.

### Senior custom drills (new)

| # | Drill | Why seniors get asked it | Solution |
|---|-------|--------------------------|----------|
| D07 | Float scale -> int32 multiplier + shift; affine quantize/dequantize, per-channel scales, zero-point nudging | "Where do the requantize parameters come from?" | [solution](solutions/drills/d07-quantize-multiplier.md) |
| D08 | Lock-free SPSC ring buffer with `std::atomic` acquire/release | ISR/DMA producer -> task consumer, memory ordering | [solution](solutions/drills/d08-spsc-lockfree-queue.md) |
| D09 | Fixed-block pool allocator, O(1), intrusive free list | Deterministic allocation, fragmentation | [solution](solutions/drills/d09-pool-allocator.md) |
| D10 | Tensor memory planner (greedy-by-size offsets in one arena) | How runtimes fit activations in SRAM | [solution](solutions/drills/d10-tensor-memory-planner.md) |
| D11 | int8 activation LUT (sigmoid/tanh/GELU) + fixed-point exp | Non-linear ops on integer-only hardware | [solution](solutions/drills/d11-int8-activation-lut.md) |
| D12 | SWAR int8 saturating add (4 lanes in `uint32_t`) | SIMD thinking without SIMD | [solution](solutions/drills/d12-swar-int8-saturating-add.md) |
| D13 | CRC-32 + endian-safe tensor blob parser | Untrusted model files, strict aliasing, bounds checks | [solution](solutions/drills/d13-crc32-endian-safe-parser.md) |
| D14 | DMA ping-pong double buffering through small SRAM | Overlapping transfer and compute, halos, cache maintenance | [solution](solutions/drills/d14-ping-pong-double-buffer.md) |
| D15 | MMIO register access (`volatile`, RMW, W1C, field helpers) | Driver-level C++ for NPU/peripheral control | [solution](solutions/drills/d15-mmio-register-access.md) |

### Senior capstones (new)

| # | Capstone | What it proves | Solution |
|---|----------|----------------|----------|
| C08 | **Tiled int8 GEMM** - naive -> reordered -> cache-blocked + packed + 4x4 micro-kernel | Roofline thinking, tiling for SRAM/L1, SDOT/Helium mapping | [solution](solutions/capstones/c08-tiled-int8-gemm.md) |
| C09 | **Depthwise conv int8, per-channel quantized** (MobileNet block, NHWC, SAME padding, ReLU6) | Real kernel with real quantization spec | [solution](solutions/capstones/c09-depthwise-conv-int8-per-channel.md) |
| C10 | **Streaming keyword-spotting pipeline** - DMA chunks -> ring buffer -> framing -> features -> model -> smoothing + debounce | System-level real-time C++ | [solution](solutions/capstones/c10-streaming-kws-pipeline.md) |
| C11 | **System design: always-on person-detection camera** on MCU + NPU | Memory/latency/power budgets, OTA models, validation | [solution](solutions/capstones/c11-edge-ai-system-design.md) |

---

## Custom drills index

All drills in one place: [D01](solutions/drills/d01-mul-q15.md) · [D02](solutions/drills/d02-requantize.md) · [D03](solutions/drills/d03-fp32-bf16.md) · [D04](solutions/drills/d04-transpose-8x8-bitplanes.md) · [D05](solutions/drills/d05-ring-buffer.md) · [D06](solutions/drills/d06-arena-allocator.md) · [D07](solutions/drills/d07-quantize-multiplier.md) · [D08](solutions/drills/d08-spsc-lockfree-queue.md) · [D09](solutions/drills/d09-pool-allocator.md) · [D10](solutions/drills/d10-tensor-memory-planner.md) · [D11](solutions/drills/d11-int8-activation-lut.md) · [D12](solutions/drills/d12-swar-int8-saturating-add.md) · [D13](solutions/drills/d13-crc32-endian-safe-parser.md) · [D14](solutions/drills/d14-ping-pong-double-buffer.md) · [D15](solutions/drills/d15-mmio-register-access.md) - and the full index with one-line descriptions in [solutions/README.md](solutions/README.md).

---

## 5-week schedule

| Week | Focus | Daily target |
|------|-------|--------------|
| 1 | Tier 0 + Tier 1, custom drills D01-D04 | 3 problems + 1 drill |
| 2 | Tier 2 + Tier 3 (ring buffer, arena, LRU), drills D05-D06 | 3 problems |
| 3 | Tier 4, every DP done space-optimized | 2 problems (they're heavier) |
| 4 | Tier 5 capstones C01-C07, timed, plus mock interviews out loud | 1 capstone/day |
| 5 | **Senior:** Tier 6 problems, drills D07-D15, capstones C08-C11, senior depth rehearsal | 2 problems + 1 drill, or 1 capstone |

> **If you have 2 days, ignore this schedule** and use [`48-hour-sprint.md`](48-hour-sprint.md) instead.

---

## C++ specifics interviewers watch for

- **Const-correctness and `constexpr`** where a value is compile-time known (LUTs, CRC tables, quantization constants in flash).
- **No hidden allocation** in a hot loop - `std::vector` growth, `std::function`, `std::string` temporaries, and returning by value without RVO awareness.
- **Overflow:** `int` is 32-bit; signed overflow is UB. Use `int64_t` accumulators and say why. Know the one overflowing case of `mul_q15` and of SQRDMULH.
- **`size_t` vs signed:** mixing them in loop conditions is a classic bug they look for (`for (size_t i = n - 1; i >= 0; --i)` never ends).
- **Branch-free and cache-friendly:** prefer linear scans, blocking/tiling, and SoA over AoS when the inner loop touches one field.
- **Alignment and aliasing:** `alignas`, why `reinterpret_cast` on misaligned pointers is UB, and why `std::bit_cast`/`memcpy` is the portable way to type-pun.
- **`volatile` vs `std::atomic`:** MMIO registers vs real concurrency - know the difference cold. `volatile` gives no atomicity and no ordering between threads.
- **Memory ordering:** acquire/release for SPSC handoff; when `seq_cst` is needed; compiler barrier vs hardware barrier (DMB/DSB).
- **No exceptions / no RTTI** posture: return status codes or an `expected`-style type, use `-fno-exceptions -fno-rtti` reasoning.
- **Endianness** when serializing tensor blobs across a host and a device - read bytes with shifts, never overlay a struct.
- **`popcount`/`clz`/`ctz`** and the compiler intrinsics behind them (`<bit>` in C++20).
- **Templates for zero-cost configuration:** compile-time capacity, policy templates (see C07), `static_assert` on invariants.

---

## Numerics gotchas to be able to explain

- Why int8 accumulation must be int32 (dynamic range, not precision) - and when even int32 overflows (more than 131071 worst-case products of -128 x -128).
- Rounding modes: truncation vs round-half-away vs round-half-to-even vs SQRDMULH's round-half-up, and which one a given runtime uses. Bit-exactness against the reference runtime depends on this.
- Why `exp()` of a large positive float overflows and how max-subtraction fixes softmax.
- Why per-channel scales beat per-tensor scales for weights (especially depthwise conv, where channel ranges differ by orders of magnitude).
- Symmetric (zero_point = 0) weights vs asymmetric activations, and why 0.0 must be exactly representable (zero padding).
- Why `float` (fp32) is often *not* the bottleneck - memory bandwidth usually is. Be ready to reason in bytes moved, not FLOPs.
- Denormals/NaN propagation and the cost of denormal handling on some cores (flush-to-zero).
- bf16 vs fp16: bf16 keeps fp32's exponent range (no overflow surprises), fp16 keeps more mantissa.

---

## Senior depth round - topics you must be able to talk through

At senior level, roughly half the loop is discussion. Short, numbers-backed answers win. The first column is the topic; the second is what a strong answer contains.

### Performance engineering

| Topic | What a strong answer includes |
|-------|-------------------------------|
| Roofline / arithmetic intensity | MACs per byte moved. An int8 1x1 conv or FC with batch 1 is memory-bound; a 3x3 conv with many channels is compute-bound. Compute it on the whiteboard (C08). |
| Tiling for SRAM | Choose tile sizes so input tile + weights tile + output tile fit in L1/TCM; reuse each loaded byte as many times as possible. |
| Operator fusion | Conv + bias + requantize + ReLU in one pass: saves a full activation round-trip through memory. |
| Layout | NHWC is what most MCU kernels (e.g. CMSIS-NN) and NPUs want; NCHW is common in training frameworks. Layout transforms cost a full copy. |
| Measuring | Cycle counters (e.g. DWT CYCCNT on Cortex-M), per-layer profiling, warm vs cold cache, and reporting latency as a distribution (p50/p99), not one number. |
| SIMD mapping | Know one ISA's int8 dot instruction: Arm NEON `SDOT`/`I8MM`, Helium (MVE) on Cortex-M55/M85, RISC-V V. Explain how your micro-kernel maps onto it. |

### Quantization and model deployment

| Topic | What a strong answer includes |
|-------|-------------------------------|
| PTQ vs QAT | PTQ is cheap and usually within ~1% for CNNs with per-channel weights; QAT when PTQ loses too much (small models, depthwise-heavy, attention). |
| Calibration | Min/max vs percentile vs entropy/KL; representative dataset; outlier channels. |
| The common int8 scheme | Per-channel symmetric int8 weights, per-tensor asymmetric int8 activations, int32 bias with scale = s_in * s_w. |
| Debugging accuracy loss | Per-layer comparison against the float model (cosine / SQNR), find the first layer that diverges, then fix: per-channel, keep that layer in int16/float, adjust calibration, or QAT. |
| Beyond int8 | int16 activations (int16x8) for audio, int4/weight-only quantization for transformers on edge, 2:4 structured sparsity, distillation. |
| Runtimes and toolchains | LiteRT (successor to TensorFlow Lite) and LiteRT for Microcontrollers (TFLM), CMSIS-NN kernels, Arm Ethos-U NPUs with the Vela compiler, ExecuTorch, ONNX Runtime, TensorRT on Jetson-class devices, TVM/IREE-style compilers. Interpreter vs ahead-of-time code generation; what happens when an op isn't supported on the NPU (CPU fallback, and the cost of the layout/copy round-trip). |
| Memory planning | Activations share one arena with offsets from a lifetime-aware planner (D10); weights stay in flash (XIP) or are streamed. |

### Real-time, concurrency and hardware

| Topic | What a strong answer includes |
|-------|-------------------------------|
| ISR -> task handoff | Lock-free SPSC ring (D08) or RTOS queue; do the minimum in the ISR; never allocate or block there. |
| DMA + caches | Clean D-cache before DMA reads memory, invalidate before the CPU reads DMA-written memory; cache-line-aligned buffers (D14, and [dma.md](https://github.com/haonguy3n/embedded-interview/blob/main/embedded/dma.md)). |
| Priority inversion | Mutex with priority inheritance; keep critical sections short; why a semaphore doesn't give you inheritance. See [rtos.md](https://github.com/haonguy3n/embedded-interview/blob/main/embedded/rtos.md). |
| Determinism | WCET for the inference path, no heap after init, bounded queues with an explicit overflow policy (C07). |
| Power | Duty cycling, wake-on-event cascades (cheap detector gates the expensive model), energy per inference = power x latency. |

### Validation and robustness

| Topic | What a strong answer includes |
|-------|-------------------------------|
| Correctness | Golden input/output vectors from the reference runtime; bit-exact for integer kernels, tolerance-based for float; unit-test kernels on the host with sanitizers. |
| On-target testing | Hardware-in-the-loop CI measuring accuracy, latency and memory on every change; regressions are blocked like failing tests. |
| Untrusted inputs | Model files and sensor packets are untrusted: bounds-check every read, overflow-safe size math, CRC + signature (D13). |
| Updates | A/B model slots, signature check, rollback on failed self-test. See C11 and [boot.md](https://github.com/haonguy3n/embedded-interview/blob/main/linux/boot.md). |
| Field monitoring | Confidence histograms and input statistics as drift signals; log what you can't reproduce in the lab. |

### Design prompts to rehearse (use C11 as the worked template)

1. Always-on person detection on a battery MCU + NPU ([worked solution](solutions/capstones/c11-edge-ai-system-design.md)).
2. Wake-word / keyword spotting at < 1 mW average (pair with [C10](solutions/capstones/c10-streaming-kws-pipeline.md)).
3. Vibration anomaly detection for predictive maintenance on a sensor node (feature extraction vs end-to-end model, what gets sent upstream).
4. Running a small language/vision-language model on a Cortex-A class device with a few GB of RAM (weight-only int4, KV-cache memory, tokens/s as a bandwidth problem).
5. Porting a model from a GPU prototype to an MCU: what you ask the ML team for, and what you push back on (ops, input resolution, quantization-friendliness).

### Senior behavioral stories to prepare

Have one 2-minute STAR story each for: a performance win with numbers; a hard bug (memory corruption, race, or numeric mismatch vs reference); a time you pushed back on a model or requirement; mentoring or raising a team's quality bar; a cross-team conflict with ML researchers or hardware; a decision you'd make differently now. More structure and questions to ask them: [behavioral-and-design.md](https://github.com/haonguy3n/embedded-interview/blob/main/behavioral-and-design.md).

---

## How to practice

- Solve on LeetCode, but **re-type the solution into a local file with zero STL** afterward. Use `g++`/`clang++` with `-std=c++20 -Wall -Wextra -Wconversion -fsanitize=address,undefined` and keep it clean. For concurrency problems, also run `-fsanitize=thread`.
- Every solution file ends with a **Quick test** block - paste it under your own solution to check it.
- Keep a running note of every problem where you hit an overflow, a signed/unsigned mismatch, or an unintended allocation. That list *is* your embedded weak-spot list.
- Say your memory and complexity reasoning **out loud**. Embedded rounds grade the tradeoff discussion as much as the code.
