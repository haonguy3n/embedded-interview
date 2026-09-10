# Capstone 4: Top-k + Non-Max Suppression (NMS)

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md)

## Task
An object detector outputs many candidate boxes `(x1, y1, x2, y2, score)` that heavily overlap. Implement greedy
Non-Max Suppression: keep the highest-scoring box, drop every remaining box whose IoU with it exceeds a threshold,
repeat. Then make it production-ready for an edge device: score threshold + top-k prefilter, an in-place
zero-allocation variant, class-aware NMS, and an integer-coordinate variant.

## Clarifying questions to ask first
- Box format: corners `(x1,y1,x2,y2)` or center `(cx,cy,w,h)`? Normalized floats or pixel ints? Validated `x1<=x2`?
- IoU threshold semantics: suppress on `>` or `>=`? Max output count? Score threshold?
- Class-agnostic or per-class (class-aware)? Multi-label boxes (one box, several class scores)?
- How many candidates? (SSD-MobileNet: ~1917 anchors x 90 classes; YOLO: thousands.) Drives the prefilter.
- Can I reorder/overwrite the input buffer? Any heap allowed in the post-processing?
- Tie-breaking for equal scores - must match a reference implementation exactly?

## Constraints / assumptions
- Corner format, `x1 <= x2`, `y1 <= y2`. Zero-area boxes have IoU 0 with everything (no divide by zero).
- Suppress when `IoU > thr`; touching boxes (shared edge) have IoU 0.
- Output: kept boxes in descending score order, at most `max_out`.
- Greedy semantics: a suppressed box never suppresses anything (the "chain" test).

## Approach
1. **IoU**: intersection width/height = `min(right edges) - max(left edges)`, clamp at 0; `union = areaA + areaB -
   inter`. Early-out on no overlap.
2. **Reference**: sort indices by score (index tiebreak for determinism), keep a `suppressed` flag per box, greedy
   scan: for each unsuppressed box `i`, keep it and mark every later box with `IoU > thr`. `O(n^2)` IoUs worst case
   (no overlaps at all), `O(n log n)` sort.
3. **Prefilter** (biggest real-world win): drop boxes below `score_thr` (a linear pass), then keep only the top
   `pre_k` with `std::nth_element` (`O(n)` average) and sort just those (`O(k log k)`); `std::partial_sort` does both
   in `O(n log k)`. NMS then costs `O(k * kept)` instead of `O(n^2)`.
4. **In-place, zero-allocation**: sort the box array itself, then compact survivors to the front. Key observation:
   a candidate only has to be tested against boxes already *kept* (suppressed ones never suppress), so no flag
   array is needed and the cost is `O(n * kept)` - with `max_out = 10..100` that is effectively linear. Writing to
   `b[kept]` is safe because `kept <= i`.
5. **Class-aware**: skip IoU when classes differ. (Alternative trick used by torchvision's `batched_nms`: offset each
   box by `cls * (max_coord + 1)` so boxes of different classes can never overlap, then run class-agnostic NMS once.)
6. **Integer boxes**: `IoU > num/den` <=> `inter * den > num * union` (all positive), computed in int64 - exact,
   no division, no FPU. Suitable for quantized detector heads that emit int16 pixel coordinates.

## Code
```cpp
// nms.cpp - greedy Non-Max Suppression: reference, top-k prefilter, in-place (no alloc),
// class-aware, and integer-coordinate variants.
// g++ -std=c++20 -Wall -Wextra -O2 nms.cpp && ./a.out
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <numeric>
#include <random>
#include <vector>

struct Box {
    float x1, y1, x2, y2;  // x1 <= x2, y1 <= y2 (corner format)
    float score;
    int cls;
};

inline float area(const Box& b) { return (b.x2 - b.x1) * (b.y2 - b.y1); }

inline float iou(const Box& a, const Box& b) {
    const float iw = std::min(a.x2, b.x2) - std::max(a.x1, b.x1);
    const float ih = std::min(a.y2, b.y2) - std::max(a.y1, b.y1);
    if (iw <= 0.0f || ih <= 0.0f) return 0.0f;  // disjoint or touching
    const float inter = iw * ih;
    const float uni = area(a) + area(b) - inter;
    return uni > 0.0f ? inter / uni : 0.0f;      // degenerate boxes
}

// Descending score; index tiebreak makes the result deterministic.
inline auto by_score_desc(const Box* b) {
    return [b](int i, int j) { return b[i].score > b[j].score || (b[i].score == b[j].score && i < j); };
}

// ---------------------------------------------------------------------------
// 1) Reference greedy NMS. Returns kept indices in descending-score order.
//    class_aware: boxes of different classes never suppress each other.
// ---------------------------------------------------------------------------
std::vector<int> nms(const std::vector<Box>& b, float iou_thr, int max_out,
                     bool class_aware = false) {
    const int n = static_cast<int>(b.size());
    std::vector<int> order(n);
    std::iota(order.begin(), order.end(), 0);
    std::sort(order.begin(), order.end(), by_score_desc(b.data()));
    std::vector<uint8_t> suppressed(n, 0);  // indexed by position in 'order'
    std::vector<int> keep;
    for (int i = 0; i < n && static_cast<int>(keep.size()) < max_out; ++i) {
        if (suppressed[i]) continue;          // suppressed boxes never suppress others
        const Box& bi = b[order[i]];
        keep.push_back(order[i]);
        for (int j = i + 1; j < n; ++j) {
            if (suppressed[j]) continue;
            const Box& bj = b[order[j]];
            if (class_aware && bi.cls != bj.cls) continue;
            if (iou(bi, bj) > iou_thr) suppressed[j] = 1;
        }
    }
    return keep;
}

// ---------------------------------------------------------------------------
// 2) Score threshold + top-k prefilter: typical detectors emit thousands of anchors,
//    most with tiny scores. nth_element is O(n); only the survivors get sorted.
// ---------------------------------------------------------------------------
std::vector<int> nms_topk(const std::vector<Box>& b, float score_thr, int pre_k,
                          float iou_thr, int max_out) {
    std::vector<int> cand;
    for (int i = 0; i < static_cast<int>(b.size()); ++i)
        if (b[i].score >= score_thr) cand.push_back(i);
    const auto cmp = by_score_desc(b.data());
    if (static_cast<int>(cand.size()) > pre_k) {
        std::nth_element(cand.begin(), cand.begin() + pre_k, cand.end(), cmp);
        cand.resize(pre_k);
    }
    std::sort(cand.begin(), cand.end(), cmp);  // or partial_sort in one step
    std::vector<int> keep;
    for (int idx : cand) {                     // check only against kept boxes
        if (static_cast<int>(keep.size()) >= max_out) break;
        bool ok = true;
        for (int k : keep) if (iou(b[k], b[idx]) > iou_thr) { ok = false; break; }
        if (ok) keep.push_back(idx);
    }
    return keep;
}

// ---------------------------------------------------------------------------
// 3) In-place, zero-allocation NMS: sort the array itself, then compact the kept
//    boxes to the front. A candidate only needs testing against KEPT boxes
//    (suppressed ones never suppress), so no flag array is needed. Returns count.
// ---------------------------------------------------------------------------
int nms_inplace(Box* b, int n, float iou_thr, int max_out, bool class_aware = false) {
    std::sort(b, b + n, [](const Box& p, const Box& q) { return p.score > q.score; });
    int kept = 0;
    for (int i = 0; i < n && kept < max_out; ++i) {
        bool ok = true;
        for (int k = 0; k < kept; ++k) {
            if (class_aware && b[k].cls != b[i].cls) continue;
            if (iou(b[k], b[i]) > iou_thr) { ok = false; break; }
        }
        if (ok) b[kept++] = b[i];  // kept <= i, so we never overwrite an unvisited box
    }
    return kept;
}

// ---------------------------------------------------------------------------
// 4) Integer / quantized boxes: int16 pixel coords, int score. IoU > num/den is
//    tested as inter*den > num*union in int64 - no division, no float.
// ---------------------------------------------------------------------------
struct BoxQ { int16_t x1, y1, x2, y2; int16_t score; };

inline bool iou_gt(const BoxQ& a, const BoxQ& b, int num, int den) {
    const int32_t iw = std::min(a.x2, b.x2) - std::max(a.x1, b.x1);
    const int32_t ih = std::min(a.y2, b.y2) - std::max(a.y1, b.y1);
    if (iw <= 0 || ih <= 0) return false;
    const int64_t inter = int64_t{iw} * ih;
    const int64_t aa = int64_t{a.x2 - a.x1} * (a.y2 - a.y1);
    const int64_t ab = int64_t{b.x2 - b.x1} * (b.y2 - b.y1);
    return inter * den > int64_t{num} * (aa + ab - inter);
}

int nms_inplace_q(BoxQ* b, int n, int num, int den, int max_out) {
    std::sort(b, b + n, [](const BoxQ& p, const BoxQ& q) { return p.score > q.score; });
    int kept = 0;
    for (int i = 0; i < n && kept < max_out; ++i) {
        bool ok = true;
        for (int k = 0; k < kept && ok; ++k) ok = !iou_gt(b[k], b[i], num, den);
        if (ok) b[kept++] = b[i];
    }
    return kept;
}

// ---------------------------------------------------------------------------
// Tests
// ---------------------------------------------------------------------------
int main() {
    // IoU basics.
    const Box A{0, 0, 10, 10, 0.9f, 0}, B{1, 1, 11, 11, 0.8f, 0}, C{20, 20, 30, 30, 0.7f, 0};
    assert(std::abs(iou(A, B) - 81.0f / 119.0f) < 1e-6f);
    assert(iou(A, C) == 0.0f);
    assert(iou(A, A) == 1.0f);
    assert(iou(A, Box{10, 0, 20, 10, 0, 0}) == 0.0f);  // touching edge
    assert(iou(Box{5, 5, 5, 5, 0, 0}, Box{5, 5, 5, 5, 0, 0}) == 0.0f);  // zero area

    // Overlap suppression, input order irrelevant.
    {
        std::vector<Box> v{C, B, A};
        auto k = nms(v, 0.5f, 100);
        assert((k == std::vector<int>{2, 0}));  // A then C; B suppressed
    }
    // Chain: A suppresses B; B would suppress C, but suppressed boxes don't suppress.
    {
        std::vector<Box> v{{0, 0, 10, 10, 0.9f, 0}, {5, 0, 15, 10, 0.8f, 0}, {10, 0, 20, 10, 0.7f, 0}};
        // IoU(A,B) = IoU(B,C) = 50/150 = 0.333, IoU(A,C) = 0
        assert((nms(v, 0.3f, 100) == std::vector<int>{0, 2}));
        assert((nms(v, 0.4f, 100) == std::vector<int>{0, 1, 2}));
        assert((nms(v, 0.3f, 1) == std::vector<int>{0}));   // max_out cap
        Box w[3] = {v[2], v[0], v[1]};
        assert(nms_inplace(w, 3, 0.3f, 100) == 2);
        assert(w[0].score == 0.9f && w[1].score == 0.7f);
    }
    // Class-aware: identical boxes of different classes both survive.
    {
        std::vector<Box> v{A, {0, 0, 10, 10, 0.95f, 1}, B};
        assert((nms(v, 0.5f, 100) == std::vector<int>{1}));
        assert((nms(v, 0.5f, 100, true) == std::vector<int>{1, 0}));
        Box w[3] = {v[0], v[1], v[2]};
        assert(nms_inplace(w, 3, 0.5f, 100, true) == 2);
    }
    // Empty input.
    assert(nms({}, 0.5f, 10).empty());
    assert(nms_inplace(nullptr, 0, 0.5f, 10) == 0);

    // Randomized: all variants agree (distinct scores, integer coords so the int path is comparable).
    std::mt19937 rng(7);
    std::uniform_int_distribution<int> pos(0, 60), sz(1, 25);
    for (int trial = 0; trial < 200; ++trial) {
        const int n = 1 + trial % 60;
        std::vector<int> sc(n);
        std::iota(sc.begin(), sc.end(), 1);
        std::shuffle(sc.begin(), sc.end(), rng);
        std::vector<Box> v(n);
        std::vector<BoxQ> q(n);
        for (int i = 0; i < n; ++i) {
            const int x = pos(rng), y = pos(rng), w = sz(rng), h = sz(rng);
            v[i] = {float(x), float(y), float(x + w), float(y + h), sc[i] / 100.0f, 0};
            q[i] = {int16_t(x), int16_t(y), int16_t(x + w), int16_t(y + h), int16_t(sc[i])};
        }
        const int max_out = 1 + trial % 15;
        const auto ref = nms(v, 0.5f, max_out);
        assert(nms_topk(v, 0.0f, n, 0.5f, max_out) == ref);   // no prefilter pruning
        std::vector<Box> w = v;
        const int k = nms_inplace(w.data(), n, 0.5f, max_out);
        assert(k == static_cast<int>(ref.size()));
        for (int i = 0; i < k; ++i) assert(w[i].score == v[ref[i]].score);
        const int kq = nms_inplace_q(q.data(), n, 1, 2, max_out);  // thr = 1/2
        assert(kq == k);
        for (int i = 0; i < kq; ++i) assert(q[i].score / 100.0f == w[i].score);
        // Prefilter: kept boxes all come from the top pre_k candidates.
        const auto pk = nms_topk(v, 0.2f, 10, 0.5f, max_out);
        for (int idx : pk) assert(v[idx].score >= 0.2f);
    }
    std::puts("ok");
}
```

## Complexity & bytes moved
| Variant | Time | Extra memory |
|---|---|---|
| Reference (flags) | `O(n log n + n^2)` worst, `O(n log n + n * kept)` typical | `n` ints + `n` bytes |
| Threshold + top-k | `O(n + k log k + k * kept)` | `k` ints |
| In-place | `O(n log n + n * kept)` | none (sort is in-place introsort) |
| Integer | same as in-place; int64 mul instead of fp divide | none |

- Box is 24 B (fp32 + class); 2000 boxes = 48 KB - sorting indices (4 B) moves less data than sorting boxes,
  but the in-place variant wins when RAM, not bandwidth, is the constraint. An int16 box with int16 score is 10 B.
- IoU cost: ~4 min/max, 3 mul, 1 divide. The integer compare removes the divide (tens of cycles on Cortex-M).
- Precompute areas once per box when `n * kept` is large (saves 2 mul per IoU).

## Pitfalls
- Letting suppressed boxes suppress others (skip them in the inner loop) - changes results vs every reference.
- `std::sort` is not stable: equal scores give implementation-dependent order. Add an index tiebreak (reference
  version) or `std::stable_sort` when outputs must match another implementation bit for bit.
- Division by zero for degenerate (zero-area) boxes; negative widths from unvalidated boxes (clamp or reject).
- Center-format input used as corners. Convert once: `x1 = cx - w/2`, etc.
- Class-agnostic NMS where class-aware was expected: a person box suppresses an overlapping bicycle box.
- `>=` vs `>` at the threshold; `int16` overflow when computing areas in int16 (promote to int32/int64).
- Prefiltering with top-k *after* NMS instead of before (no speedup), or applying `max_out` before NMS.

## Follow-ups a senior interviewer asks (with answers)
- **Soft-NMS?** Instead of deleting an overlapping box, decay its score: `s *= exp(-IoU^2 / sigma)` (Gaussian) or
  `s *= (1 - IoU)` (linear) and re-select the max each round. Helps crowded scenes (overlapping people) at
  `O(n^2)` with a re-scan per step; boxes are dropped only when the score falls under a threshold.
- **Why not just keep top-k without NMS?** Duplicates: one object produces many high-scoring overlapping boxes.
- **Parallelize / vectorize?** Compute the IoU of the current kept box against all remaining candidates as one SIMD
  pass (SoA coordinates: `x1[]`, `y1[]`, ... make this trivially vectorizable). GPU versions build an `n x n`
  IoU bitmask in parallel and do the greedy pass serially over the bitmask.
- **Fast NMS / Matrix NMS (YOLACT, SOLOv2)?** Compute the full IoU matrix, take column-wise max over higher-scoring
  boxes, suppress in one shot - allows suppressed boxes to suppress (slightly different results), but fully parallel.
- **Where does this run?** Usually on the CPU after the NPU, because it is branchy and data-dependent. Its latency
  can rival the backbone on an MCU if you skip the prefilter - measure it.
- **Quantized detector outputs?** Compare quantized scores directly against a quantized threshold (monotonic in
  the scale); decode only the top-k boxes to coordinates; do IoU in integers as shown.
- **Multi-class with 90 classes?** Per class: threshold then NMS on each class's (few) survivors; or the offset
  trick for one pass. TFLite's `TFLite_Detection_PostProcess` offers both "regular" (per class) and "fast" modes.
- **Memory budget?** In-place variant: zero bytes beyond the input. Reference: `n * 5` bytes. Pre-k indices: `4k`.
