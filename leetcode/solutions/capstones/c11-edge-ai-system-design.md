# C11. System Design: Always-On Person-Detection Camera (MCU + NPU)

**Type:** Capstone - system design (45-60 min)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

Related: [C07. Queue overflow policies](c07-circular-queue-overflow-policies.md) ·
[C09. Depthwise int8 conv](c09-depthwise-conv-int8-per-channel.md) · [C10. Streaming KWS pipeline](c10-streaming-kws-pipeline.md)

## Prompt
"Design an always-on person-detection camera running on a battery-powered MCU + NPU (Cortex-M55 + Ethos-U55 class,
~1-2 MB SRAM, 8 MB flash)."

All numbers below are **order-of-magnitude estimates** for a plausible part; in the interview say so, and say how you
would measure them.

## 1. Requirements and clarifying questions
Ask these first; write the answers on the board as the spec you will design against.

| Question | Assumed answer (for this design) | Why it matters |
|---|---|---|
| Output: "person present" flag, or boxes/count? | Presence + coarse location (3x3 grid) | Classifier vs detector: 10x compute difference |
| Range and field of view? | 1-8 m, ~90 deg indoor/outdoor porch | Input resolution needed (person >= ~10 px tall) |
| Latency from person entering to event? | < 500 ms | Sensor wake-up time dominates, not inference |
| Accuracy target? | >= 90% recall, < 1 false event/day/device | Temporal voting, threshold tuning, dataset |
| Battery and lifetime? | 2x AA (~7.5 Wh), >= 1 year | Average power budget ~0.85 mW total |
| Activity level? | ~100 person-visits/day, busy scene 2000 wake triggers/day | Duty-cycle math |
| Connectivity? | BLE to hub (or LoRa); no images leave the device by default | Privacy, radio energy per event |
| Night operation? | Yes, IR LEDs + IR-cut filter | Grayscale model trained on IR data |
| Updates? | OTA model and firmware, fleet of 10k+ | A/B slots, signing, rollback |
| Environment? | -20..50 C, outdoor | Flash retention, sensor noise, battery derating |

## 2. Block diagram
```mermaid
flowchart LR
  PIR[PIR motion sensor] -->|GPIO wake IRQ| PMU[PMU / RTC]
  PMU --> MCU
  CAM[Image sensor 320x320 mono] -->|parallel/CSI + DMA| FB[Frame buffers x2 in SRAM]
  subgraph MCU[Cortex-M55 SoC]
    FB --> PRE[Crop, resize to 96x96, gamma: CPU + Helium]
    PRE --> ARENA[Tensor arena: input, activations]
    ARENA --> NPU[Ethos-U55 via TFLM custom op]
    NPU --> ARENA
    ARENA --> POST[Postprocess: score, grid, temporal voting]
    POST --> APP[Event logic + telemetry counters]
  end
  FLASH[(8 MB OSPI flash: code, weights XIP, A/B slots, log)] -->|XIP / DMA weight stream| NPU
  APP --> RADIO[BLE radio]
  RADIO -->|OTA chunks| FLASH
```

## 3. Data flow
1. **Wake:** PIR interrupt (or RTC heartbeat every ~30 s to catch stationary people) wakes the MCU from deep sleep.
2. **Capture:** power the sensor, let auto-exposure settle (a few frames), DMA a 320x320 8-bit frame into one of two
   frame buffers (ping-pong, so capture of frame t+1 overlaps inference on frame t).
3. **Preprocess:** crop to the region of interest, area-average downscale to 96x96 (or 160x160 for the detector),
   and map uint8 to int8 by `x - 128` - the model's input quantization is chosen at training time so that this
   is the entire preprocessing (normalization folded into the first layer).
4. **Inference:** TFLite Micro runs the Vela-compiled model; one `ethos-u` custom op executes the whole graph on the NPU,
   streaming weights from flash by DMA. CPU sleeps (WFI) until the NPU interrupt.
5. **Postprocess:** dequantize the person score (int8 -> probability via scale/zp), 3x3 grid map -> coarse location,
   **2-of-3 frame voting** to suppress single-frame false positives.
6. **Event:** on a rising edge of the voted decision, send a small BLE event (score, location, timestamp); update
   telemetry counters; go back to sleep, or keep running at 2-5 fps while a person remains (with a timeout).

## 4. Memory budget
Assume 1.5 MB SRAM usable (split into a fast TCM part and bulk SRAM) and 8 MB external OSPI flash with XIP.

**SRAM (estimates)**

| Item | Size | Notes |
|---|---|---|
| Frame buffers, 2 x 320x320 x 1 B | 200 KB | ping-pong; could shrink with sensor-side cropping/binning |
| Preprocessed input 96x96x1 | 9 KB | lives inside the arena (input tensor) |
| Tensor arena, stage-1 classifier (MobileNetV2-0.35 @ 96x96) | ~100-150 KB | from the offline planner (Vela/TFLM), not guessed |
| Tensor arena, stage-2 detector @ 160-192 px (optional) | ~300-500 KB | time-shared with stage 1 (never both live) |
| Hot weights copied to SRAM (optional) | 0-300 KB | first layers or whole small model if flash-bound |
| Firmware .data/.bss, RTOS, stacks | ~64-128 KB | stack high-water measured in HIL |
| BLE stack | ~40-60 KB | vendor dependent |
| Telemetry + log buffers, OTA chunk buffer | ~16 KB | |
| **Total** | **~0.6-1.1 MB** | leaves headroom in 1.5 MB; say "headroom target 25%" |

**Flash (8 MB)**

| Region | Size | Notes |
|---|---|---|
| Bootloader (MCUboot-style) | 64 KB | immutable, verifies signatures |
| Firmware slot A / B | 2 x 1 MB | code + TFLM + kernels; XIP |
| Model slot A / B | 2 x 1.5 MB | weights (int8, Vela-compressed) + manifest; XIP |
| Calibration/config, golden test vectors | 128 KB | per-device + per-model |
| Telemetry/event log (wear-levelled ring) | 512 KB | survives reboots |
| Spare / factory image | ~2.3 MB | recovery model + firmware |

**Weights in flash (XIP) vs SRAM:** a 250-500 KB int8 model does not need to live in SRAM. Ethos-U can read weights
directly from flash; OSPI at ~100-200 MB/s means a 300 KB model costs ~1.5-3 ms of weight streaming per inference,
which is fine at 1-5 fps. If a model is bandwidth-bound (small activations, huge weights), move the most frequently
re-read tensors to SRAM - Vela has memory modes for exactly this. Activations always live in SRAM; the planner packs
tensors whose lifetimes do not overlap into the same bytes, so the arena is the peak of live tensors, not the sum.

## 5. Latency and power
**Latency, PIR edge to event (estimates):**

| Step | Time | Note |
|---|---|---|
| Wake from deep sleep, clocks up | ~1 ms | |
| Sensor power-up + auto-exposure settle | 50-150 ms | **dominant**; keep sensor in standby, remember last exposure |
| Capture one frame | ~15-30 ms | depends on fps setting |
| Preprocess (crop/resize) | ~1 ms | Helium |
| Inference stage 1 on NPU | ~3-8 ms | ~10 M MAC model, partly weight-bandwidth-bound |
| Postprocess + voting (2 of 3 frames) | +2 frames ~60 ms | the accuracy/latency trade-off knob |
| BLE event | 10-50 ms | connection interval dependent |
| **Total** | **~150-300 ms** | under the 500 ms target |

**Power: cascade + duty cycling.** Budget: 7.5 Wh over one year = **~0.85 mW average**. The NPU is the efficient
part; the budget is lost in the sensor, idle leakage and the radio.

| State | Power (est.) | Duty / energy | Avg contribution |
|---|---|---|---|
| Deep sleep, SRAM retained, RTC | ~20-50 uW | always | ~30 uW |
| PIR sensor | ~10-20 uW | always | ~15 uW |
| Wake + capture + infer + sleep | ~40-60 mW for ~20-40 ms | ~1-2 mJ per inference | |
| Triggered inferences | 2000 wakes x 5 frames/day | ~15 J/day | ~170 uW |
| Heartbeat inference every 30 s | 2880/day | ~4 J/day | ~45 uW |
| BLE events + daily telemetry | ~200 x 30 mJ + 1 J | ~7 J/day | ~80 uW |
| **Total** | | | **~0.35 mW -> ~2 years on 2xAA** |

The design point this table makes: **inference energy is ~1 mJ; a single radio transmission of an image would be
10-100x that**. That is the argument for on-device inference. Cascade levels: PIR (uW, catches motion) -> tiny
classifier at 96x96 (~1 mJ, "is it a person?") -> optional detector at 160-192 px only when stage 1 says yes
(location, count) -> radio only on confirmed events.

## 6. Model choice and quantization
- **Stage 1:** Visual-Wake-Words-style classifier, MobileNetV2 width 0.35 at 96x96 grayscale, ReLU6, optional 3x3
  grid head. ~250-400 KB int8 weights, ~10 M MACs (estimate; MLPerf Tiny VWW is this class of model).
- **Stage 2 (optional):** a centroid/grid detector (FOMO-style) or SSDLite at 160-192 px; box decode + NMS on CPU.
- **Everything NPU-friendly:** conv, depthwise, add, ReLU/ReLU6, average pool, fully connected. Avoid ops that Vela
  cannot map (some resize modes, exotic activations, dynamic shapes). Check the Vela report: "CPU ops: 0" is a
  release gate.
- **Quantization:** full-integer int8 (Ethos-U executes int8/int16 only): **per-channel symmetric weights**
  (critical for depthwise layers, see C09), per-tensor asymmetric activations, int32 bias.
  - **PTQ first**, with a representative calibration set of a few hundred *field-like* images (day, night-IR, rain,
    backlight). If the int8 model loses more than ~1-2 points of recall at the target false-positive rate -> **QAT**
    (fake-quant fine-tuning), which typically recovers it.
  - Evaluate on the *deployed* int8 model through the reference interpreter, not the float model.
- **Operator fallback:** any op Vela cannot map becomes a separate TFLM operator run on the Cortex-M55 with CMSIS-NN
  (Helium) kernels. Each fallback splits the NPU command stream: NPU idles, the CPU wakes, data round-trips through
  the arena. One fallback in the middle of the net can double latency and energy; one at the very end (e.g. NMS or
  softmax) is cheap. Budget CPU kernels in flash and keep them tested even when unused (future models may need them).

## 7. OTA model updates
- **Package:** manifest + Vela-compiled model. Manifest fields: magic, format version, model version (monotonic),
  required firmware ABI / TFLM / Vela version, arena size needed, input shape and quantization (scale, zp),
  output interpretation, SHA-256 of payload, golden input/output vector, ECDSA-P256 or Ed25519 signature over all of it.
- **Transport:** chunks with per-chunk CRC32 and resume support (BLE links drop); write into the **inactive slot**
  while the device keeps running on the active one.
- **Verify before switching:** full SHA-256 + signature check; compatibility check (ABI, arena fits); then **load the
  model and run the golden vector** - output must match byte-for-byte.
- **Switch and trial:** mark the new slot "pending", switch (model-only update can hot-swap without reboot: stop the
  inference task, re-init the interpreter). Commit ("confirmed") only after N hours of healthy telemetry
  (no crashes, latency and score histogram within bounds). Watchdog reset or failed self-test while pending -> the
  bootloader/loader **rolls back** to the previous slot automatically.
- **Safety:** the active slot is never erased; slot flags written atomically (one flash word, or sequence-numbered
  records); anti-rollback counter prevents installing an older signed model with known issues; staged fleet rollout
  (1% -> 10% -> 100%) gated on telemetry.

```cpp
#include <cstdint>

// Minimal model-slot manifest (little-endian, 4-byte aligned, signature covers bytes [0, sig_offset)).
struct ModelManifest {
    uint32_t magic;              // 'MDL1'
    uint16_t format_version, min_fw_abi;
    uint32_t model_version;      // monotonic, anti-rollback
    uint32_t payload_size, arena_bytes;
    int32_t  in_zp;  float in_scale;   // must match what preprocessing produces
    uint8_t  sha256[32];
    uint32_t golden_in_offset, golden_out_offset;
    uint32_t sig_offset;         // Ed25519 signature follows
};
```

## 8. On-device telemetry and drift monitoring
Images stay on the device; statistics leave it.

| Metric | Why |
|---|---|
| Wakes by source (PIR, heartbeat), inferences, events | duty-cycle and battery model validation |
| Histogram of person score (16 bins), per day | **drift**: shift vs the validation-set histogram (PSI/KL on server) |
| Input stats: mean luminance, contrast, % saturated pixels | lens covered/dirty, IR failure, sensor degradation |
| PIR wakes without a person (ratio) | environment change (tree, heater), tuning the cascade |
| NPU latency min/avg/max, fallback op count | regressions after OTA, thermal effects |
| Arena/stack high-water, heap (should be 0) | memory safety margin in the field |
| Reset reasons, watchdog, brownout, battery voltage | reliability; low-battery policy |

Drift response: server compares fleet distributions against baseline; devices with anomalies can be asked (with
consent) to upload a few low-confidence frames for labeling, feeding the next model version (active learning).
On-device, a sustained drop in mean confidence or luminance anomaly raises a maintenance event.

## 9. Testing strategy
- **Kernel level:** every CPU kernel (conv, depthwise, FC, pooling) against golden vectors from the TFLite reference
  kernels: random shapes incl. odd sizes, C not a multiple of the vector width, extreme zero points. **Bit-exact**.
- **Model level:** same `.tflite` on host reference interpreter vs device (TFLM + NPU) for a few hundred inputs:
  bit-exact where the NPU guarantees it, otherwise within +-1 LSB with the mismatch rate tracked.
- **Preprocessing parity:** the #1 accuracy killer. Host implementation of crop/resize/gamma identical to the device
  one (shared C++ compiled into the Python pipeline, or golden images), compared byte-for-byte.
- **Accuracy:** held-out field dataset evaluated on the int8 model; per-slice metrics (night, distance, occlusion).
- **HIL:** device pointing at a monitor playing labeled video, automated scoring of events; power measured with a
  power analyzer per state and per event; 1-week soak tests; temperature chamber.
- **Fault injection:** power cut at every OTA phase, corrupted chunks, bad signature, model needing too-large arena,
  sensor I2C hang, NPU timeout, flash bit flip in the model slot.
- **CI gates per commit:** accuracy delta, latency, arena size, flash size, Vela CPU-op count, energy per inference.

## 10. Failure modes and mitigations

| Failure | Detection | Mitigation |
|---|---|---|
| Sensor I2C/DMA hang | frame timeout | power-cycle sensor, count, escalate to reset |
| NPU hang / fault | inference timeout IRQ | reset NPU, retry once, report; watchdog as last resort |
| Model corrupt in flash | SHA check at load | fall back to other slot / factory model |
| OTA interrupted by power loss | slot state flags | resume or discard; active slot untouched |
| New model worse in field | telemetry during trial | automatic rollback, halt staged rollout |
| False positives (pets, TV, posters) | FP reports, score stats | temporal voting, second stage, retrain with hard negatives |
| Night / glare / lens covered | luminance stats | IR illumination control, maintenance event |
| Battery low / brownout | ADC, BOR reset reason | reduce fps and heartbeat, notify, never start OTA below threshold |
| Arena too small for new model | manifest check before switch | reject update |
| Flash wear from logging | write counters | wear-levelled ring, batched writes |
| Stack overflow / memory corruption | MPU guard regions, canaries | fault handler logs PC/LR to retained RAM, reset |

## 11. What I'd say in the first 5 minutes
> "Let me pin down requirements first: presence or boxes, range, latency, battery life, night, connectivity, and fleet
> size. Assuming presence plus coarse location, < 500 ms, one year on 2xAA, BLE, and OTA across a large fleet.
>
> The dominant constraint is energy: 7.5 Wh over a year is under 1 mW average, so the camera and NPU must be off most
> of the time. I'd use a cascade: a PIR sensor at microwatts wakes the MCU, we grab a few frames, run a small int8
> classifier on the Ethos-U55 - about 1 mJ per inference - and only if it's confident across 2 of 3 frames do we wake
> the radio. Periodic heartbeat inference catches stationary people the PIR misses.
>
> Data path: sensor DMA into ping-pong frame buffers, resize to 96x96 grayscale, `x - 128` into the input tensor,
> Vela-compiled model entirely on the NPU with weights streamed from XIP flash, activations in a planned SRAM arena of
> ~150 KB. Postprocess and voting on the M55.
>
> Model: MobileNetV2-0.35 class, int8 with per-channel weights, PTQ first and QAT if we lose more than a point or two;
> the release gate is zero CPU-fallback ops. Then I'll cover OTA with A/B slots, signature and rollback, telemetry for
> drift, and how we test bit-exactness. Let me draw the block diagram and the memory budget."

## 12. Common follow-ups (with answers)
- **Why not stream video to the cloud?** Radio energy: a compressed frame over BLE is tens to hundreds of mJ vs ~1 mJ
  for local inference; plus privacy, latency and working offline. Send events and statistics, not pixels.
- **The new model needs a 700 KB arena but you have 500 KB free.** Options in order: reduce input resolution or
  width; let the planner reorder ops; stripe/patch-based execution of the first high-resolution layers (they dominate
  peak memory - MCUNetV2-style); drop the second frame buffer during inference; run stage 2 only when stage 1 fires so
  their arenas time-share.
- **Why int8 and not float16 or int16?** Ethos-U55 executes int8 (and int16 activations for sensitive layers); int8
  quarters the weight bandwidth vs float32 and is what the MAC array is built for. Use 16x8 for a few layers if
  PTQ hurts them (e.g. the first or last layer).
- **How do you guarantee device results match the training pipeline?** Bit-exact kernel tests, host-vs-device model
  tests on the same `.tflite`, and above all preprocessing parity (resize filter, color conversion, gamma).
- **An op isn't supported by the NPU - what happens?** It runs on the CPU via TFLM/CMSIS-NN; latency rises by the
  kernel's CPU time plus sync overhead. Fix it in the model (replace the op) rather than in firmware when possible.
- **How do you detect model drift without images?** Score histograms and input statistics compared against the
  validation baseline; confidence collapse and PIR-without-person ratios; opt-in sample collection for labeling.
- **How do you handle a bad OTA on 10k devices?** Staged rollout with automatic halt, per-device rollback on self-test
  or watchdog failure, anti-rollback counters for security fixes, and a factory recovery image.
- **Where is the latency really spent?** Sensor power-up and exposure settling, not inference. Keep the sensor in a
  standby mode with registers retained, reuse the last exposure, or use a sensor with a built-in motion mode.
- **What would you change for a mains-powered version?** Drop the cascade, run the detector at 5-15 fps continuously,
  bigger model (weights in SRAM), maybe Ethos-U65/U85 or a Cortex-A class SoC with more memory; power stops being the
  dominant constraint and accuracy/latency take over.
