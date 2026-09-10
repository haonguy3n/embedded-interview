# C10. Streaming Keyword-Spotting Pipeline

**Type:** Capstone (45-minute timed round)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

Related: [C07. Queue overflow policies](c07-circular-queue-overflow-policies.md) ·
[D08. SPSC lock-free queue](../drills/d08-spsc-lockfree-queue.md)

## Task
Build the always-on part of a keyword spotter as it runs on an MCU:

1. int16 audio at 16 kHz arrives in DMA-sized chunks and goes into a ring buffer.
2. Framing: 30 ms windows (480 samples) every 20 ms (320 samples) - 10 ms overlap.
3. Per frame, a compact feature vector (here: Hann window + Goertzel log-power in 8 bands, quantized to int8).
4. A sliding window of 49 frames (~1 s) feeds a model (stubbed) every 2 hops.
5. Posterior smoothing (moving average), then a detector with threshold **hysteresis** and a **refractory period** so
   one spoken keyword produces exactly one event.

Test with synthetic tone bursts: detections at the expected times, none for distractors, no repeated firing.

## Clarifying questions to ask first
- DMA block size and whether it is a ping-pong (half/complete) interrupt? Does the ISR copy or do we process in place?
- What features does the model expect (log-mel, MFCC, count, frame/hop, input scale and zero point)?
  Features must match training bit-for-bit in scale, or accuracy silently collapses.
- Inference stride (every hop, every 2 hops)? What is the model's latency on the target - is it < stride?
- Latency requirement from end of keyword to event? False-accept budget (e.g. < 1 per 24 h) vs false-reject?
- What happens on overrun - drop audio, or is it an error that resets the stream?
- Is there a wake-on-sound front-end (VAD / analog low-power detector) gating this pipeline?

## Constraints / assumptions
- No heap in the pipeline (fixed arrays); the test harness uses `std::vector`.
- Single context for the demo; on target the ring is SPSC with atomic indices (ISR producer, task consumer).
- Float features are fine on an M4F/M55 (FPU); a q15 CMSIS-DSP version is a drop-in change.
- The stub model scores "1 kHz energy dominant over the last 500 ms"; it has the same interface as an int8 model:
  `int8[49][8]` in, one `uint8` posterior out.

## Approach
- **Ring + overlap:** `peek(480)` then `consume(320)` - overlap falls out for free, samples are copied once into the
  frame scratch and never shifted. DMA chunk size is decoupled from the hop (tested with 37, 256, 320, 1000).
- **Goertzel** computes one DFT bin in O(N) with one multiply per sample, ideal when you need a handful of bands and
  have no FFT library. (A real front-end uses a 512-point RFFT and 40 mel filters; same structure.)
- **Features in the model's quantization:** `int8 = round(2 * dB)` - 0.5 dB/LSB, zp 0 - so the window is the model
  input tensor with no conversion pass.
- **Feature window:** shift by one frame with `memmove` (384 B/hop - cheaper than making the model handle a rotated
  ring), newest frame at the end.
- **Smoothing:** running-sum moving average over the last 4 posteriors (O(1) per update).
- **Detector:** fire when `armed && smoothed >= hi && refractory elapsed`; disarm; re-arm only when
  `smoothed < lo`. Hysteresis prevents chatter around the threshold; refractory caps the event rate even for a
  pathological input. The test proves both are needed: with hysteresis disabled, a 2 s burst fires twice.

## Code
```cpp
#include <algorithm>
#include <array>
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <numbers>
#include <vector>

// ---------------- configuration (16 kHz, 30 ms window, 20 ms hop) ----------------
constexpr int kFs = 16000;
constexpr int kWin = 480;              // 30 ms
constexpr int kHop = 320;              // 20 ms -> 10 ms overlap
constexpr int kBands = 8;
constexpr int kFrames = 49;            // ~1 s of context: (49-1)*20 ms + 30 ms = 990 ms
constexpr int kInferEveryHops = 2;     // one inference per 40 ms
constexpr int kSmoothN = 4;            // posterior moving average over 4 inferences (160 ms)
constexpr float kBandHz[kBands] = {300, 500, 800, 1000, 1500, 2000, 3000, 4000};
constexpr int kKeywordBand = 3;        // the stub model's "keyword" is 1 kHz energy

// ---------------- sample ring (DMA ISR produces, pipeline task consumes) ----------------
// Single-context demo; on target make head/tail std::atomic with acquire/release (see D08).
template <std::size_t N>
class SampleRing {
    static_assert((N & (N - 1)) == 0, "power of two");
    std::array<int16_t, N> buf_{};
    std::size_t head_ = 0, tail_ = 0;  // free-running: size = tail - head
public:
    std::size_t size() const { return tail_ - head_; }
    std::size_t write(const int16_t* src, std::size_t n) {    // returns samples accepted
        n = std::min(n, N - size());
        for (std::size_t i = 0; i < n; ++i) buf_[(tail_ + i) & (N - 1)] = src[i];
        tail_ += n;
        return n;
    }
    void peek(int16_t* dst, std::size_t n) const {             // copy oldest n without consuming
        for (std::size_t i = 0; i < n; ++i) dst[i] = buf_[(head_ + i) & (N - 1)];
    }
    void consume(std::size_t n) { head_ += n; }
};

// ---------------- per-frame features: Hann window + Goertzel log-power per band ----------------
class FeatureExtractor {
    std::array<float, kWin> hann_{};
    std::array<float, kBands> coeff_{};
public:
    FeatureExtractor() {
        for (int n = 0; n < kWin; ++n)
            hann_[n] = 0.5f - 0.5f * std::cos(2.f * std::numbers::pi_v<float> * n / (kWin - 1));
        for (int b = 0; b < kBands; ++b)
            coeff_[b] = 2.f * std::cos(2.f * std::numbers::pi_v<float> * kBandHz[b] / kFs);
    }
    // int8 feature = round(2 * dB), i.e. 0.5 dB per LSB: already in the model's input quantization.
    void compute(const int16_t* frame, int8_t* out) const {
        std::array<float, kWin> x;
        for (int n = 0; n < kWin; ++n) x[n] = hann_[n] * (frame[n] * (1.f / 32768.f));
        for (int b = 0; b < kBands; ++b) {
            float s1 = 0.f, s2 = 0.f;                         // Goertzel recurrence: 1 mul + 2 add / sample
            for (int n = 0; n < kWin; ++n) {
                const float s0 = x[n] + coeff_[b] * s1 - s2;
                s2 = s1; s1 = s0;
            }
            const float power = s1 * s1 + s2 * s2 - coeff_[b] * s1 * s2;
            const float db = 10.f * std::log10(power + 1e-6f);
            out[b] = int8_t(std::clamp(std::lround(2.f * db), -128L, 127L));
        }
    }
};

// ---------------- stub model: stands in for an int8 DS-CNN on the NPU/CMSIS-NN ----------------
// Input [kFrames][kBands] int8, output posterior 0..255 for "keyword".
// Rule: fraction of the last 25 frames (500 ms) where the 1 kHz band is loud and dominant.
uint8_t stub_model(const int8_t (&win)[kFrames][kBands]) {
    constexpr int kLook = 25;
    int hits = 0;
    for (int f = kFrames - kLook; f < kFrames; ++f) {
        const int kw = win[f][kKeywordBand];
        bool dominant = kw > 20;                           // > 10 dB
        for (int b = 0; b < kBands; ++b)
            if (b != kKeywordBand && win[f][b] + 12 > kw) dominant = false;   // 6 dB margin
        hits += dominant;
    }
    return uint8_t(hits * 255 / kLook);
}

// ---------------- posterior smoothing + hysteresis + refractory ----------------
struct DetectorCfg { int hi = 200, lo = 80, refractory_infers = 25; };   // 25 * 40 ms = 1 s

class Detector {
    DetectorCfg cfg_;
    std::array<uint8_t, kSmoothN> hist_{};
    int sum_ = 0, idx_ = 0, filled_ = 0;
    bool armed_ = true;
    int since_fire_ = 1 << 20;
public:
    explicit Detector(DetectorCfg c) : cfg_(c) {}
    // Returns true exactly once per keyword occurrence.
    bool update(uint8_t posterior) {
        sum_ += posterior - hist_[idx_];                    // O(1) running sum
        hist_[idx_] = posterior;
        idx_ = (idx_ + 1) % kSmoothN;
        filled_ = std::min(filled_ + 1, kSmoothN);
        const int smoothed = sum_ / filled_;
        ++since_fire_;
        if (!armed_ && smoothed < cfg_.lo) armed_ = true;  // re-arm only after the score really drops
        if (armed_ && smoothed >= cfg_.hi && since_fire_ >= cfg_.refractory_infers) {
            armed_ = false;
            since_fire_ = 0;
            return true;
        }
        return false;
    }
};

// ---------------- pipeline ----------------
class KwsPipeline {
    SampleRing<2048> ring_;                                 // 128 ms of audio, 4 KB
    FeatureExtractor fe_;
    int8_t win_[kFrames][kBands] = {};                      // sliding feature window, 392 B
    int frames_ = 0;
    uint64_t frame_end_sample_ = kWin;                      // absolute index of current frame's end
    Detector det_;
public:
    uint64_t overruns = 0;
    std::vector<double> detections_ms;                      // test/telemetry only

    explicit KwsPipeline(DetectorCfg c = {}) : det_(c) {}

    // Called from the task context with each DMA half-buffer.
    void on_audio(const int16_t* chunk, std::size_t n) {
        const std::size_t w = ring_.write(chunk, n);
        overruns += n - w;                                   // DropNewest: count, never block
        int16_t frame[kWin];
        while (ring_.size() >= kWin) {
            ring_.peek(frame, kWin);
            ring_.consume(kHop);                             // overlap: keep last 160 samples
            std::memmove(win_[0], win_[1], sizeof(win_) - sizeof(win_[0]));   // shift 48 frames (384 B)
            fe_.compute(frame, win_[kFrames - 1]);
            ++frames_;
            if (frames_ >= kFrames && frames_ % kInferEveryHops == 0) {
                if (det_.update(stub_model(win_)))
                    detections_ms.push_back(double(frame_end_sample_) * 1000.0 / kFs);
            }
            frame_end_sample_ += kHop;
        }
    }
};

// ---------------- synthetic test signal ----------------
struct Burst { double t0, t1, hz; };

std::vector<int16_t> synth(double seconds, const std::vector<Burst>& bursts) {
    std::vector<int16_t> s(std::size_t(seconds * kFs));
    uint32_t lcg = 12345;
    for (std::size_t n = 0; n < s.size(); ++n) {
        lcg = lcg * 1664525u + 1013904223u;
        double v = double(int32_t(lcg >> 16) % 401 - 200);   // +-200 LSB noise floor
        const double t = double(n) / kFs;
        for (const Burst& b : bursts)
            if (t >= b.t0 && t < b.t1) v += 8000.0 * std::sin(2 * std::numbers::pi * b.hz * t);
        s[n] = int16_t(std::clamp(v, -32768.0, 32767.0));
    }
    return s;
}

std::vector<double> run(const std::vector<int16_t>& s, DetectorCfg cfg, std::size_t chunk) {
    KwsPipeline p(cfg);
    for (std::size_t i = 0; i < s.size(); i += chunk)
        p.on_audio(s.data() + i, std::min(chunk, s.size() - i));
    assert(p.overruns == 0);
    return p.detections_ms;
}

int main() {
    const std::vector<Burst> bursts = {
        {1.0, 3.0, 1000},   // long keyword-like burst: must fire exactly once
        {3.5, 4.1, 3000},   // distractor at the wrong frequency: no fire
        {4.5, 4.58, 1000},  // 80 ms click: too short, no fire
        {5.2, 5.8, 1000},   // second keyword: one fire
    };
    const auto sig = synth(6.5, bursts);

    for (std::size_t chunk : {256u, 320u, 1000u, 37u}) {    // DMA sizes unrelated to the hop
        const auto det = run(sig, DetectorCfg{}, chunk);
        for (double t : det) std::printf("chunk %4zu: detection at %.0f ms\n", chunk, t);
        assert(det.size() == 2);
        assert(det[0] > 1300 && det[0] < 1800);             // ~0.5 s of evidence + smoothing lag
        assert(det[1] > 5500 && det[1] < 6000);
    }
    // Without hysteresis (re-arm immediately) the refractory period alone expires mid-burst -> double fire.
    const auto no_hyst = run(sig, DetectorCfg{200, 256, 25}, 256);
    assert(no_hyst.size() == 3);
    // Silence: never fires.
    assert(run(synth(3.0, {}), DetectorCfg{}, 256).empty());
    std::puts("c10 ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined c10.cpp`. Output: detections at 1450 ms and
5650 ms for every chunk size (bursts start at 1000 ms and 5200 ms: 400 ms of evidence + smoothing lag).

## Complexity & bytes moved
Per 20 ms hop: copy 480 samples out of the ring (960 B), 480 window multiplies, 8 x 480 Goertzel steps (~3.8 k MAC),
8 `log10`, a 384 B `memmove`; every second hop one model call. Everything is O(1) in stream length.

**Real-time budget per hop (estimates, not measurements):**

| Stage | Work | Cortex-M4F @ 80 MHz | Cortex-M55 + Ethos-U55 @ ~200 MHz |
|---|---|---|---|
| DMA into ping-pong buffer, ring write | 320 samples | ~5 us (copy) | ~2 us |
| Window + Goertzel, 8 bands (this code) | ~4.3 k MAC + 8 log | ~0.1-0.2 ms | < 0.1 ms |
| Real front-end: 512 RFFT + 40 mel + log (+DCT) | ~40-60 k cycles | ~0.6 ms | ~0.2 ms (Helium) |
| Model DS-CNN-S class (~2.7 M MAC, ~40 KB int8) per 40 ms | ~1 MAC/cycle (CMSIS-NN) | ~35 ms - too tight; use 80 ms stride or smaller model | ~1-2 ms on NPU |
| Smoothing + detector | ~20 ops | ~0 | ~0 |

Rule: worst-case (features + model) must be below the inference stride with margin (target < 50% duty so the core
can sleep, and so the ring never overflows). The ring size is the slack: 2048 samples = 128 ms, so the consumer may
stall up to ~100 ms before `overruns` increments.

**Latency (onset to event)** = evidence needed by the model (~400 ms here) + smoothing lag (~(N-1)/2 inferences = 60 ms)
+ frame length (30 ms) + DMA chunk (16 ms) + compute. User-perceived latency is measured from end of keyword:
typical target < 200-300 ms, which is why real models are trained to fire near the end of the word.

**Memory budget (SRAM, estimates for the real system):**

| Buffer | Size | Notes |
|---|---|---|
| DMA ping-pong | 2 x 256 x 2 B = 1 KB | ISR/DMA owned |
| Sample ring | 2048 x 2 B = 4 KB | 128 ms slack |
| Frame scratch | 960 B int16 + 1.9 KB float | stack, transient |
| Hann table | 1.9 KB float (960 B q15) | can be `const` in flash |
| Feature window | 49 x 8 = 392 B (49 x 10 MFCC = 490 B) | is the model input tensor |
| Posterior history + detector | < 16 B | |
| Model weights (int8) | ~40-80 KB | flash, XIP |
| Tensor arena | ~20-40 KB | from the TFLM/Vela memory planner |
| **Total SRAM** | **~30-50 KB** | fits a 128 KB part with room for the app |

## Where the int8 model slots in
- Replace `stub_model(win_)` with: point (or copy) the window into the TFLM input tensor, `Invoke()`, read the int8
  softmax output. TFLite int8 softmax uses scale 1/256, zp -128, so `posterior = q + 128` gives exactly our 0..255.
- The feature quantization (0.5 dB/LSB, zp 0 here) **must equal the input tensor's scale/zp** from training. Assert it
  at init from the model metadata; a mismatch does not crash, it just destroys accuracy.
- With an NPU, the model runs asynchronously: kick inference on window `t`, keep extracting features for `t+1`
  meanwhile (double-buffer the window).

## Pitfalls
- **Chunk size tied to hop** - code that assumes one DMA chunk == one hop breaks when the BSP changes the block size.
- **Resetting state on overrun silently** - a dropped block shifts all subsequent frames; count it, and either
  resync (flush the window) or zero-fill the gap.
- **Detector without hysteresis** chatters around the threshold; **without refractory** a long utterance or noise
  burst can generate a stream of events. Test both explicitly (done above).
- `log(0)` - add an epsilon; clamp features to int8 instead of wrapping.
- Moving average `sum / filled` at startup: without `filled` the first outputs are biased low (or high with
  garbage history). Also do not run the model until the window is full (first second of audio).
- Float accumulation of Goertzel over long windows is fine at N = 480; at thousands of samples consider
  double or q31 because the recurrence is marginally stable.
- ISR and task sharing the ring with non-atomic indices - works in the demo, races on target.

## Follow-ups a senior interviewer asks
- **Why not run the model every hop?** Posterior changes slowly; halving the rate halves compute and power with
  negligible detection loss. Go further with **streaming models** (stateful convs / TCN with cached activations)
  that process only the newest frame instead of re-running 49 frames - typically 10-20x less compute.
- **How do you tune `hi`, `lo`, N, refractory?** On a labeled stream: sweep thresholds to hit the false-accept target
  (e.g. < 1 FA per 24 h of background audio), then pick the lowest false-reject point. Smoothing N trades latency
  for FA rate. Refractory ~ keyword duration.
- **Power?** Duty-cycle: DMA fills the ring while the core sleeps; wake per 40 ms, compute ~1-2 ms, sleep. Better:
  a hardware VAD or a tiny energy detector gates the whole pipeline; the model runs only when there is sound.
- **Fixed-point front-end?** q15 window + q15 RFFT (CMSIS-DSP `arm_rfft_q15`) with block scaling, log via a
  small table/`CLZ`-based log2. Must be matched in the training pipeline or retrained on the fixed-point features.
- **How do you test it?** Golden feature vectors from the Python training front-end compared frame-by-frame
  (tolerance per bin), recorded WAV streams replayed through the same chunking code on host and HIL, and long
  background-noise runs to measure false accepts per hour.
