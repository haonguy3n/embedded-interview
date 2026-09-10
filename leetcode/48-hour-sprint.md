# 48-Hour Sprint - C++ / Embedded AI Interview

Supersedes the 5-week plan. Read [`embedded-ai-cpp-prep.md`](embedded-ai-cpp-prep.md) for the full rationale; this file is what you actually do between now and the interview. Every item links to a worked, tested solution - **try it first, then open the solution**.

## The triage rule

With 48 hours you cannot cover breadth. You can cover **patterns you can reproduce from memory under pressure**. So the goal is not "solve 40 problems" - it's "own ~20 patterns cold and have working fingers for the 4 drills that LeetCode doesn't teach."

Cut without guilt: Hard graph problems, [460 LFU Cache](https://leetcode.com/problems/lfu-cache/), [42 Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/), [23 Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/), segment trees, union-find, and any trie work beyond [208](https://leetcode.com/problems/implement-trie-prefix-tree/). If one comes up, you reason from first principles; you don't pre-grind it.

Total budget: **~14 working hours.** Sleep matters more than the last two problems.

> **Interviewing for a senior role?** Follow the plan as written, then apply the [senior swaps](#senior-swaps) at the end - they replace lower-value items rather than adding hours.

---

## DAY 1 - Bits and buffers

### Block 1 (90 min) - Bit manipulation, the embedded core

| # | Problem | What to get out of it | Solution |
|---|---------|----------------------|----------|
| 136 | [Single Number](https://leetcode.com/problems/single-number/) | XOR, instantly | [solution](solutions/tier0-warmup/0136-single-number.md) |
| 191 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | Brian Kernighan `n &= n-1`; then `popcount` | [solution](solutions/tier0-warmup/0191-number-of-1-bits.md) |
| 190 | [Reverse Bits](https://leetcode.com/problems/reverse-bits/) | Mask/shift SWAR, no loop over bits if you can | [solution](solutions/tier1-bits-fixed-point/0190-reverse-bits.md) |
| 338 | [Counting Bits](https://leetcode.com/problems/counting-bits/) | DP recurrence `dp[i] = dp[i>>1] + (i&1)` | [solution](solutions/tier1-bits-fixed-point/0338-counting-bits.md) |
| 260 | [Single Number III](https://leetcode.com/problems/single-number-iii/) | Isolate lowbit with `x & -x` (unsigned!) | [solution](solutions/tier1-bits-fixed-point/0260-single-number-iii.md) |
| 477 | [Total Hamming Distance](https://leetcode.com/problems/total-hamming-distance/) | **Bit-plane transposition** - the int8 tensor packing idea | [solution](solutions/tier1-bits-fixed-point/0477-total-hamming-distance.md) |
| 201 | [Bitwise AND of Numbers Range](https://leetcode.com/problems/bitwise-and-of-numbers-range/) | Common-prefix logic | [solution](solutions/tier1-bits-fixed-point/0201-bitwise-and-of-numbers-range.md) |
| 29 | [Divide Two Integers](https://leetcode.com/problems/divide-two-integers/) | No `/`, no `*` - targets without a hardware divider | [solution](solutions/tier1-bits-fixed-point/0029-divide-two-integers.md) |

Then the timer round: [50 Pow(x,n)](https://leetcode.com/problems/powx-n/) ([solution](solutions/tier1-bits-fixed-point/0050-powx-n.md)), [69 Sqrt(x)](https://leetcode.com/problems/sqrtx/) ([solution](solutions/tier1-bits-fixed-point/0069-sqrtx.md)), 20 min total. Integer Newton convergence is how fixed-point code computes norms and square roots.

### Block 2 (60 min) - The four custom drills (highest ROI of the whole two days)

Write these in a file, compile, and test against your own cases. These are the "hidden round" that separates candidates.

```cpp
// 1. Q15 fixed-point multiply. No 64-bit needed (int16*int16 fits in int32).
//    Rounding = round-half-up (+0x4000); saturate -32768 * -32768 to 32767.
int16_t mul_q15(int16_t a, int16_t b);

// 2. Requantize: int32 accumulator -> int8, with zero-point and rounding.
//    Must saturate to [-128, 127]. This IS the TFLite requantize step.
int8_t requantize(int32_t acc, int32_t mult, int shift, int zero_point);

// 3. fp32 -> bfloat16 -> fp32. Do truncation AND round-to-nearest-even.
uint16_t to_bf16_trunc(float f);
uint16_t to_bf16_rne(float f);

// 4. Bit-transpose an 8x8 byte block into 8 bit-planes, SWAR style.
void transpose8x8(const uint8_t in[8], uint8_t out[8]);
```

Solutions: [D01 mul_q15](solutions/drills/d01-mul-q15.md) · [D02 requantize](solutions/drills/d02-requantize.md) · [D03 fp32 <-> bf16](solutions/drills/d03-fp32-bf16.md) · [D04 8x8 bit transpose](solutions/drills/d04-transpose-8x8-bitplanes.md)

Open questions you must be able to answer after writing these:
- Why must int8 accumulation be **int32**? (dynamic range, not precision)
- What breaks if you forget saturation? (wraparound -> catastrophic garbage, not graceful degradation)
- Rounding-half-to-even vs half-away vs SQRDMULH's half-up - which does your target runtime use?

### Block 3 (75 min) - Array / in-place / stencil

| # | Problem | What to get out of it | Solution |
|---|---------|----------------------|----------|
| 283 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) | In-place sparse compaction | [solution](solutions/tier0-warmup/0283-move-zeroes.md) |
| 26 | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Same skill, different predicate | [solution](solutions/tier0-warmup/0026-remove-duplicates-from-sorted-array.md) |
| 88 | [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) | Backwards write (avoids a temp buffer) | [solution](solutions/tier0-warmup/0088-merge-sorted-array.md) |
| 48 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | In-place transpose - NCHW vs NHWC thinking | [solution](solutions/tier2-arrays-stencils/0048-rotate-image.md) |
| 74 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | `idx = y*W + x` index math | [solution](solutions/tier2-arrays-stencils/0074-search-a-2d-matrix.md) |
| 73 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | Encode flags *inside the buffer* (memory-constrained) | [solution](solutions/tier2-arrays-stencils/0073-set-matrix-zeroes.md) |

### Block 4 (75 min) - Stencils and windows (the ML-flavored core)

| # | Problem | What to get out of it | Solution |
|---|---------|----------------------|----------|
| 661 | [Image Smoother](https://leetcode.com/problems/image-smoother/) | 3x3 box filter. Then: **rewrite it with no second buffer.** | [solution](solutions/tier2-arrays-stencils/0661-image-smoother.md) |
| 289 | [Game of Life](https://leetcode.com/problems/game-of-life/) | 3x3 stencil, in place, via bit-packed state. The single best proxy for a conv kernel on the whole site. | [solution](solutions/tier2-arrays-stencils/0289-game-of-life.md) |
| 239 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Monotonic deque = pooling-window max. If short on time, read the solution and understand the deque invariant. | [solution](solutions/tier2-arrays-stencils/0239-sliding-window-maximum.md) |
| 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Kadane, 10 minutes, warm-down | [solution](solutions/tier2-arrays-stencils/0053-maximum-subarray.md) |

### Block 5 (45 min) - C++ hygiene pass

Write each of these as a tiny snippet and be able to defend it:
- `constexpr` vs `const`, and where a compile-time constant saves you RAM.
- Why returning `std::vector` by value can be fine (RVO) and when it isn't.
- `size_t` vs signed in loop conditions - the classic unsigned-underflow bug.
- `alignas(16)` and why a misaligned `reinterpret_cast` is UB (use `memcpy`/`std::bit_cast`).
- `volatile` for MMIO vs `std::atomic` for concurrency. Know this cold; it's a favourite ([D15](solutions/drills/d15-mmio-register-access.md) has a crisp answer).
- Signed overflow is UB -> use `int64_t` accumulators and *say why out loud*.

**End of Day 1:** verify the toolchain. If `g++`/`clang++` isn't installed, install MinGW-w64 (or use WSL) tonight, not tomorrow morning.

---

## DAY 2 - Systems and inference, then capstones

### Block 6 (90 min) - Systems / memory round

| # | Problem | What to get out of it | Solution |
|---|---------|----------------------|----------|
| 622 | [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) | **The ring buffer.** Power-of-two size, mask instead of modulo. Highest-probability embedded question on the site. | [solution](solutions/tier3-systems-memory/0622-design-circular-queue.md) |
| 641 | [Design Circular Deque](https://leetcode.com/problems/design-circular-deque/) | Same, double-ended | [solution](solutions/tier3-systems-memory/0641-design-circular-deque.md) |
| 146 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | Then redo with **no `std::list`** and compile-time capacity ([C06](solutions/capstones/c06-lru-fixed-capacity-no-stl.md)) | [solution](solutions/tier3-systems-memory/0146-lru-cache.md) |
| 232 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | Buffer discipline | [solution](solutions/tier3-systems-memory/0232-implement-queue-using-stacks.md) |
| 208 | [Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/) | Tokenizer / fixed-vocab lookup | [solution](solutions/tier3-systems-memory/0208-implement-trie-prefix-tree.md) |

Plus these two, which are the realistic "design" prompt:

```cpp
// Ring buffer: fixed capacity N (power of two), no modulo, no allocation, size_t wraparound.
template <typename T, size_t N>
class RingBuffer {
  static_assert(N && (N & (N - 1)) == 0, "N must be a power of two");
  T buf[N];
  size_t head = 0, tail = 0;
public:
  bool push(const T& v);   // false when full
  bool pop(T& out);        // false when empty
  size_t size() const { return head - tail; }
};

// Bump allocator, 16-byte aligned, no free, returns nullptr on OOM.
// Each arena owns its pool (a `static` pool would be shared by every instance - a real bug).
template <size_t Bytes>
class Arena {
  alignas(16) uint8_t pool[Bytes];
  size_t off = 0;
public:
  void* alloc(size_t n, size_t align = 16);
  void reset() { off = 0; }
};
```

Solutions: [D05 ring buffer](solutions/drills/d05-ring-buffer.md) · [D06 arena allocator](solutions/drills/d06-arena-allocator.md)

Be ready for: *"what happens when `alloc` fails?"* -> status code and a fallback plan. **Never an exception.**

### Block 7 (75 min) - ML-algorithm round (DP + search)

| # | Problem | Note | Solution |
|---|---------|------|----------|
| 322 | [Coin Change](https://leetcode.com/problems/coin-change/) | Quantization buckets / resource allocation | [solution](solutions/tier4-dp-graphs/0322-coin-change.md) |
| 198 | [House Robber](https://leetcode.com/problems/house-robber/) | Constraint DP = layer scheduling under memory caps | [solution](solutions/tier4-dp-graphs/0198-house-robber.md) |
| 72 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | **Do the O(min(m,n)) rolling-row version** | [solution](solutions/tier4-dp-graphs/0072-edit-distance.md) |
| 200 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Connected components on segmentation masks | [solution](solutions/tier4-dp-graphs/0200-number-of-islands.md) |
| 215 | [Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Quickselect vs heap - top-k over logits | [solution](solutions/tier4-dp-graphs/0215-kth-largest-element-in-an-array.md) |

For every DP here: **write the space-optimized rolling-row version.** Embedded rounds care about the 2-row variant, not the full table.

### Block 8 (2 x 45 min, timed) - Capstones

These are what the real round feels like. 45 minutes each, no autocomplete, talk out loud.

1. **Conv2D** - NCHW fp32, 3x3 kernel, stride 1, naive first. Then add `im2col` and explain the memory-for-sequential-access tradeoff. -> [C01 solution](solutions/capstones/c01-conv2d-naive-im2col.md)
2. **Softmax** - numerically stable (max-subtraction first), then explain the fixed-point variant and *where precision dies*. -> [C03 solution](solutions/capstones/c03-softmax-stable-and-int8.md)

If you only get through one, do Conv2D.

### Block 9 (60 min) - Numerics Q&A rehearsal

Rehearse these answers aloud until they're fluent. This is an oral-exam round disguised as a coding round:
- Why int8 accumulation must be int32.
- Rounding modes and which your runtime uses.
- Why `exp()` overflows and why max-subtraction fixes it.
- Why per-channel scales beat per-tensor for weights.
- **fp32 is usually not the bottleneck - memory bandwidth is.** Reason in bytes moved, not FLOPs. This reframe impresses more than any problem you solve.
- Denormal/NaN propagation cost on some cores.

### Block 10 (45 min) - Weak-spot sweep

Reread your own notes. Re-solve, from scratch, the three problems that hurt most. Stop an hour before bed.

---

## Senior swaps

For a senior loop, the coding bar is similar but the follow-ups and the design/depth round are heavier. Make these swaps - they keep the time budget the same:

| Block | Drop | Add instead | Why |
|-------|------|-------------|-----|
| 1 | 201, 29 | [D07 quantize multiplier](solutions/drills/d07-quantize-multiplier.md) | "Where do `mult` and `shift` come from?" is the standard senior follow-up to D02 |
| 3 | 26, 74 | [566 Reshape](solutions/tier6-senior/0566-reshape-the-matrix.md) + [304 Integral image](solutions/tier6-senior/0304-range-sum-query-2d-immutable.md) | Zero-copy views and O(1) box filters come up in vision roles |
| 6 | 232, 641 | [D08 lock-free SPSC queue](solutions/drills/d08-spsc-lockfree-queue.md) | ISR -> task handoff with correct memory ordering is the senior ring-buffer question |
| 7 | 198, 322 | [210 Topological order](solutions/tier6-senior/0210-course-schedule-ii.md) + [1011 Pipeline partitioning](solutions/tier6-senior/1011-capacity-to-ship-packages-within-d-days.md) | Operator scheduling and splitting a model across stages |
| 8 | Softmax (C03) | [C08 tiled int8 GEMM](solutions/capstones/c08-tiled-int8-gemm.md) *or* [C11 system design](solutions/capstones/c11-edge-ai-system-design.md) | Pick C11 if the loop has a design round; otherwise C08 |
| 9 | - | Rehearse the [senior depth topics](embedded-ai-cpp-prep.md#senior-depth-round---topics-you-must-be-able-to-talk-through) (roofline, PTQ vs QAT, per-layer accuracy debugging, DMA + cache, validation) | Half a senior loop is discussion |

Also prepare **two** STAR stories with numbers (a performance win and a hard bug) - see [behavioral-and-design.md](https://github.com/haonguy3n/embedded-interview/blob/main/behavioral-and-design.md).

---

## What to skip (deliberately)

Hard graph/DP ([42](https://leetcode.com/problems/trapping-rain-water/), [23](https://leetcode.com/problems/merge-k-sorted-lists/), [460](https://leetcode.com/problems/lfu-cache/)), tries beyond [208](https://leetcode.com/problems/implement-trie-prefix-tree/), union-find, segment trees, [295](https://leetcode.com/problems/find-median-from-data-stream/), [297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/), [4](https://leetcode.com/problems/median-of-two-sorted-arrays/). If asked, reason from first principles - that scores better than a memorized half-answer. (Solutions exist for all of these in [`solutions/`](solutions/README.md) for after the interview.)

Also skip: solving problems in a browser with autocomplete on. Type into a file.

---

## Interview-day mechanics

- **Say the constraint before the code.** "No allocation in the inner loop, int32 accumulators, power-of-two capacity" - setting constraints out loud is graded.
- **Ask about constraints.** Dynamic allocation allowed? Target endianness? Fixed-point or float? Interviewers leave this deliberately vague to see if you ask.
- **Reason in complexity *and* bytes moved.** Both, every time.
- **When stuck, brute force first, then optimize out loud.** Never sit silent.
- If a problem is clearly outside your 48-hour prep, say what the pattern is and solve it plainly. Honest pattern recognition beats flailing.
