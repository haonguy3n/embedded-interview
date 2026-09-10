# Solutions index

[<- Back to prep guide](../embedded-ai-cpp-prep.md) · [48-hour sprint](../48-hour-sprint.md)

123 worked solutions in C++20. Each was compiled with `g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined` (concurrency ones also with `-fsanitize=thread`) and its tests passed.

Every file has: problem paraphrase, key insight, LeetCode-signature solution, embedded / no-heap variant where it matters, complexity, pitfalls, senior interview follow-ups, and a paste-and-run **Quick test**.

## Tier 0 - Warm-up

| # | Title | Difficulty / type |
|---|---|---|
| 1 | [Two Sum](tier0-warmup/0001-two-sum.md) | Easy |
| 9 | [Palindrome Number](tier0-warmup/0009-palindrome-number.md) | Easy |
| 26 | [Remove Duplicates from Sorted Array](tier0-warmup/0026-remove-duplicates-from-sorted-array.md) | Easy |
| 88 | [Merge Sorted Array](tier0-warmup/0088-merge-sorted-array.md) | Easy |
| 121 | [Best Time to Buy and Sell Stock](tier0-warmup/0121-best-time-to-buy-and-sell-stock.md) | Easy |
| 136 | [Single Number](tier0-warmup/0136-single-number.md) | Easy |
| 191 | [Number of 1 Bits](tier0-warmup/0191-number-of-1-bits.md) | Easy |
| 283 | [Move Zeroes](tier0-warmup/0283-move-zeroes.md) | Easy |
| 905 | [Sort Array By Parity](tier0-warmup/0905-sort-array-by-parity.md) | Easy |

## Tier 1 - Bits & fixed-point

| # | Title | Difficulty / type |
|---|---|---|
| 29 | [Divide Two Integers](tier1-bits-fixed-point/0029-divide-two-integers.md) | Medium |
| 50 | [Pow(x, n)](tier1-bits-fixed-point/0050-powx-n.md) | Medium |
| 69 | [Sqrt(x)](tier1-bits-fixed-point/0069-sqrtx.md) | Easy |
| 137 | [Single Number II](tier1-bits-fixed-point/0137-single-number-ii.md) | Medium |
| 187 | [Repeated DNA Sequences](tier1-bits-fixed-point/0187-repeated-dna-sequences.md) | Medium |
| 190 | [Reverse Bits](tier1-bits-fixed-point/0190-reverse-bits.md) | Easy |
| 201 | [Bitwise AND of Numbers Range](tier1-bits-fixed-point/0201-bitwise-and-of-numbers-range.md) | Medium |
| 260 | [Single Number III](tier1-bits-fixed-point/0260-single-number-iii.md) | Medium |
| 338 | [Counting Bits](tier1-bits-fixed-point/0338-counting-bits.md) | Easy |
| 372 | [Super Pow](tier1-bits-fixed-point/0372-super-pow.md) | Medium |
| 393 | [UTF-8 Validation](tier1-bits-fixed-point/0393-utf-8-validation.md) | Medium |
| 477 | [Total Hamming Distance](tier1-bits-fixed-point/0477-total-hamming-distance.md) | Medium |

## Tier 2 - Arrays, windows, stencils

| # | Title | Difficulty / type |
|---|---|---|
| 11 | [Container With Most Water](tier2-arrays-stencils/0011-container-with-most-water.md) | Medium |
| 31 | [Next Permutation](tier2-arrays-stencils/0031-next-permutation.md) | Medium |
| 42 | [Trapping Rain Water](tier2-arrays-stencils/0042-trapping-rain-water.md) | Hard |
| 48 | [Rotate Image](tier2-arrays-stencils/0048-rotate-image.md) | Medium |
| 53 | [Maximum Subarray](tier2-arrays-stencils/0053-maximum-subarray.md) | Medium |
| 54 | [Spiral Matrix](tier2-arrays-stencils/0054-spiral-matrix.md) | Medium |
| 73 | [Set Matrix Zeroes](tier2-arrays-stencils/0073-set-matrix-zeroes.md) | Medium |
| 74 | [Search a 2D Matrix](tier2-arrays-stencils/0074-search-a-2d-matrix.md) | Medium |
| 152 | [Maximum Product Subarray](tier2-arrays-stencils/0152-maximum-product-subarray.md) | Medium |
| 209 | [Minimum Size Subarray Sum](tier2-arrays-stencils/0209-minimum-size-subarray-sum.md) | Medium |
| 239 | [Sliding Window Maximum](tier2-arrays-stencils/0239-sliding-window-maximum.md) | Hard |
| 240 | [Search a 2D Matrix II](tier2-arrays-stencils/0240-search-a-2d-matrix-ii.md) | Medium |
| 289 | [Game of Life](tier2-arrays-stencils/0289-game-of-life.md) | Medium |
| 560 | [Subarray Sum Equals K](tier2-arrays-stencils/0560-subarray-sum-equals-k.md) | Medium |
| 661 | [Image Smoother](tier2-arrays-stencils/0661-image-smoother.md) | Easy |
| 733 | [Flood Fill](tier2-arrays-stencils/0733-flood-fill.md) | Easy |

## Tier 3 - Systems / memory

| # | Title | Difficulty / type |
|---|---|---|
| 23 | [Merge k Sorted Lists](tier3-systems-memory/0023-merge-k-sorted-lists.md) | Hard |
| 146 | [LRU Cache](tier3-systems-memory/0146-lru-cache.md) | Medium |
| 208 | [Implement Trie (Prefix Tree)](tier3-systems-memory/0208-implement-trie-prefix-tree.md) | Medium |
| 225 | [Implement Stack using Queues](tier3-systems-memory/0225-implement-stack-using-queues.md) | Easy |
| 232 | [Implement Queue using Stacks](tier3-systems-memory/0232-implement-queue-using-stacks.md) | Easy |
| 460 | [LFU Cache](tier3-systems-memory/0460-lfu-cache.md) | Hard |
| 622 | [Design Circular Queue](tier3-systems-memory/0622-design-circular-queue.md) | Medium |
| 641 | [Design Circular Deque](tier3-systems-memory/0641-design-circular-deque.md) | Medium |
| 707 | [Design Linked List](tier3-systems-memory/0707-design-linked-list.md) | Medium |

## Tier 4 - DP, graphs, search

| # | Title | Difficulty / type |
|---|---|---|
| 45 | [Jump Game II](tier4-dp-graphs/0045-jump-game-ii.md) | Medium |
| 55 | [Jump Game](tier4-dp-graphs/0055-jump-game.md) | Medium |
| 62 | [Unique Paths](tier4-dp-graphs/0062-unique-paths.md) | Medium |
| 64 | [Minimum Path Sum](tier4-dp-graphs/0064-minimum-path-sum.md) | Medium |
| 72 | [Edit Distance](tier4-dp-graphs/0072-edit-distance.md) | Medium |
| 139 | [Word Break](tier4-dp-graphs/0139-word-break.md) | Medium |
| 198 | [House Robber](tier4-dp-graphs/0198-house-robber.md) | Medium |
| 200 | [Number of Islands](tier4-dp-graphs/0200-number-of-islands.md) | Medium |
| 215 | [Kth Largest Element in an Array](tier4-dp-graphs/0215-kth-largest-element-in-an-array.md) | Medium |
| 279 | [Perfect Squares](tier4-dp-graphs/0279-perfect-squares.md) | Medium |
| 300 | [Longest Increasing Subsequence](tier4-dp-graphs/0300-longest-increasing-subsequence.md) | Medium |
| 322 | [Coin Change](tier4-dp-graphs/0322-coin-change.md) | Medium |
| 518 | [Coin Change II](tier4-dp-graphs/0518-coin-change-ii.md) | Medium |
| 743 | [Network Delay Time](tier4-dp-graphs/0743-network-delay-time.md) | Medium |
| 787 | [Cheapest Flights Within K Stops](tier4-dp-graphs/0787-cheapest-flights-within-k-stops.md) | Medium |
| 994 | [Rotting Oranges](tier4-dp-graphs/0994-rotting-oranges.md) | Medium |
| 1143 | [Longest Common Subsequence](tier4-dp-graphs/1143-longest-common-subsequence.md) | Medium |

## Tier 6 - Senior additions

| # | Title | Difficulty / type |
|---|---|---|
| 7 | [Reverse Integer](tier6-senior/0007-reverse-integer.md) | Medium |
| 8 | [String to Integer (atoi)](tier6-senior/0008-string-to-integer-atoi.md) | Medium |
| 33 | [Search in Rotated Sorted Array](tier6-senior/0033-search-in-rotated-sorted-array.md) | Medium |
| 56 | [Merge Intervals](tier6-senior/0056-merge-intervals.md) | Medium |
| 84 | [Largest Rectangle in Histogram](tier6-senior/0084-largest-rectangle-in-histogram.md) | Hard |
| 138 | [Copy List with Random Pointer](tier6-senior/0138-copy-list-with-random-pointer.md) | Medium |
| 141 | [Linked List Cycle](tier6-senior/0141-linked-list-cycle.md) | Easy |
| 142 | [Linked List Cycle II](tier6-senior/0142-linked-list-cycle-ii.md) | Medium |
| 162 | [Find Peak Element](tier6-senior/0162-find-peak-element.md) | Medium |
| 206 | [Reverse Linked List](tier6-senior/0206-reverse-linked-list.md) | Easy |
| 207 | [Course Schedule](tier6-senior/0207-course-schedule.md) | Medium |
| 210 | [Course Schedule II](tier6-senior/0210-course-schedule-ii.md) | Medium |
| 268 | [Missing Number](tier6-senior/0268-missing-number.md) | Easy |
| 295 | [Find Median from Data Stream](tier6-senior/0295-find-median-from-data-stream.md) | Hard |
| 304 | [Range Sum Query 2D - Immutable](tier6-senior/0304-range-sum-query-2d-immutable.md) | Medium |
| 347 | [Top K Frequent Elements](tier6-senior/0347-top-k-frequent-elements.md) | Medium |
| 371 | [Sum of Two Integers](tier6-senior/0371-sum-of-two-integers.md) | Medium |
| 410 | [Split Array Largest Sum](tier6-senior/0410-split-array-largest-sum.md) | Hard |
| 566 | [Reshape the Matrix](tier6-senior/0566-reshape-the-matrix.md) | Easy |
| 621 | [Task Scheduler](tier6-senior/0621-task-scheduler.md) | Medium |
| 706 | [Design HashMap](tier6-senior/0706-design-hashmap.md) | Easy |
| 766 | [Toeplitz Matrix](tier6-senior/0766-toeplitz-matrix.md) | Easy |
| 867 | [Transpose Matrix](tier6-senior/0867-transpose-matrix.md) | Easy |
| 973 | [K Closest Points to Origin](tier6-senior/0973-k-closest-points-to-origin.md) | Medium |
| 981 | [Time Based Key-Value Store](tier6-senior/0981-time-based-key-value-store.md) | Medium |
| 1011 | [Capacity To Ship Packages Within D Days](tier6-senior/1011-capacity-to-ship-packages-within-d-days.md) | Medium |
| 1114 | [Print in Order](tier6-senior/1114-print-in-order.md) | Easy |
| 1115 | [Print FooBar Alternately](tier6-senior/1115-print-foobar-alternately.md) | Medium |
| 1117 | [Building H2O](tier6-senior/1117-building-h2o.md) | Medium |
| 1195 | [Fizz Buzz Multithreaded](tier6-senior/1195-fizz-buzz-multithreaded.md) | Medium |
| 1314 | [Matrix Block Sum](tier6-senior/1314-matrix-block-sum.md) | Medium |
| 2090 | [K Radius Subarray Averages](tier6-senior/2090-k-radius-subarray-averages.md) | Medium |

## Custom drills

| # | Title | Difficulty / type |
|---|---|---|
| D01 | [D01. Q15 fixed-point multiply with rounding](drills/d01-mul-q15.md) | Custom drill (no LeetCode equivalent) |
| D02 | [D02. Requantize int32 accumulator to int8 (TFLite / gemmlowp semantics)](drills/d02-requantize.md) | Custom drill (no LeetCode equivalent) |
| D03 | [D03. fp32 <-> bfloat16 conversion (truncate and round-to-nearest-even)](drills/d03-fp32-bf16.md) | Custom drill (no LeetCode equivalent) |
| D04 | [D04. Transpose an 8x8 bit matrix (bit-plane packing)](drills/d04-transpose-8x8-bitplanes.md) | Custom drill (no LeetCode equivalent) |
| D05 | [D05. Fixed-capacity ring buffer (no heap)](drills/d05-ring-buffer.md) | Custom drill (no LeetCode equivalent) |
| D06 | [D06. Arena (bump) allocator with mark / rewind](drills/d06-arena-allocator.md) | Custom drill (no LeetCode equivalent) |
| D07 | [D07. Quantized multiplier + affine quantization parameters](drills/d07-quantize-multiplier.md) | Custom drill (no LeetCode equivalent) |
| D08 | [D08. SPSC Lock-Free Ring Buffer](drills/d08-spsc-lockfree-queue.md) | Custom drill (senior) - no LeetCode equivalent |
| D09 | [D09. Fixed-Block Pool Allocator](drills/d09-pool-allocator.md) | Custom drill (senior) - no LeetCode equivalent |
| D10 | [D10. Tensor Arena Memory Planner (Greedy by Size)](drills/d10-tensor-memory-planner.md) | Custom drill (senior) - no LeetCode equivalent |
| D11 | [D11. int8 Activation LUT and Fixed-Point exp for Softmax](drills/d11-int8-activation-lut.md) | Custom drill (senior) - no LeetCode equivalent |
| D12 | [D12. SWAR int8 Wrapping and Saturating Add](drills/d12-swar-int8-saturating-add.md) | Custom drill (senior) - no LeetCode equivalent |
| D13 | [D13. CRC-32 and an Endian-Safe Tensor Blob Parser](drills/d13-crc32-endian-safe-parser.md) | Custom drill (senior) - no LeetCode equivalent |
| D14 | [D14. Ping-Pong Double Buffering with DMA (Tiled Convolution)](drills/d14-ping-pong-double-buffer.md) | Custom drill (senior) - no LeetCode equivalent |
| D15 | [D15. MMIO Register Access Patterns in C++](drills/d15-mmio-register-access.md) | Custom drill (senior) - no LeetCode equivalent |

## Capstones

| # | Title | Difficulty / type |
|---|---|---|
| C01 | [Capstone 1: Conv2D (NCHW fp32) - naive vs im2col + GEMM](capstones/c01-conv2d-naive-im2col.md) | Capstone (45-minute timed round) |
| C02 | [Capstone 2: int8 fully connected layer](capstones/c02-int8-fully-connected.md) | Capstone (45-minute timed round) |
| C03 | [Capstone 3: Softmax - numerically stable fp32 and integer-only int8](capstones/c03-softmax-stable-and-int8.md) | Capstone (45-minute timed round) |
| C04 | [Capstone 4: Top-k + Non-Max Suppression (NMS)](capstones/c04-topk-nms.md) | Capstone (45-minute timed round) |
| C05 | [Capstone 5: Similarity search - cosine top-k, AoS vs SoA, fp32 vs int8](capstones/c05-similarity-search-soa-aos.md) | Capstone (45-minute timed round) |
| C06 | [Capstone 6: Fixed-capacity LRU cache without STL containers or heap](capstones/c06-lru-fixed-capacity-no-stl.md) | Capstone (45-minute timed round) |
| C07 | [C07. Circular Queue with Selectable Overflow Policies](capstones/c07-circular-queue-overflow-policies.md) | Capstone (45-minute timed round) |
| C08 | [C08. Tiled int8 GEMM with a 4x4 Register Micro-Kernel](capstones/c08-tiled-int8-gemm.md) | Capstone (45-minute timed round) |
| C09 | [C09. Depthwise 3x3 Conv, int8 NHWC, Per-Channel Requantization](capstones/c09-depthwise-conv-int8-per-channel.md) | Capstone (45-minute timed round) |
| C10 | [C10. Streaming Keyword-Spotting Pipeline](capstones/c10-streaming-kws-pipeline.md) | Capstone (45-minute timed round) |
| C11 | [C11. System Design: Always-On Person-Detection Camera (MCU + NPU)](capstones/c11-edge-ai-system-design.md) | Capstone - system design (45-60 min) |

## Extras (sprint skip list)

| # | Title | Difficulty / type |
|---|---|---|
| 4 | [Median of Two Sorted Arrays](extras/0004-median-of-two-sorted-arrays.md) | Hard |
| 297 | [Serialize and Deserialize Binary Tree](extras/0297-serialize-and-deserialize-binary-tree.md) | Hard |
