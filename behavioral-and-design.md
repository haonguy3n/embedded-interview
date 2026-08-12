# System Design, Process & Behavioral Questions

## Design questions you'll actually get

### "Design a battery-powered sensor node that reports every 15 minutes for 2 years"
Structure the answer: **requirements → energy budget → hardware → firmware → comms →
update/security → test**.
- Energy budget first: capacity (mAh) ÷ average current. Compute sleep current × 15 min +
  wake current × active time. That arithmetic *is* the answer; everything else follows.
- MCU in deep sleep with RTC wakeup; sensor powered down between reads (a load switch,
  because "sleep mode" leakage adds up); radio dominates → send rarely, batch payloads,
  small payload, no chatty handshakes (LoRaWAN/BLE advertising vs Wi-Fi).
- Firmware: no busy-waits, DMA + sleep, no floating pins, watchdog, brown-out detection.
- OTA update path + rollback, signed images.
- Test: current profile on a power analyzer, temperature chamber, and a real 2-year
  extrapolation from measured cycles.

### "Design the firmware architecture for a motor controller / an instrument"
Layers: HAL (registers) → drivers → services → application, with the control loop in a
timer ISR or a high-priority task and everything else deferred. State machine for modes,
fault handling with defined safe states, parameter storage in NVM with CRC and defaults,
a command interface, and logging. Say what's **hard real-time** (the current loop at
10–20 kHz) and what isn't (UI, comms), and how you keep them from interfering.

### "How would you get 100 sensors' data to the cloud reliably?"
Edge buffering (ring buffer in flash so a network outage doesn't lose data), batching,
backoff and retry with jitter, idempotent messages with sequence numbers, time
synchronization (NTP, or timestamp at the edge with a monotonic clock and correct on
arrival), MQTT/TLS with per-device credentials, and provisioning at manufacturing.

### "Your device must never brick during a firmware update"
A/B slots, atomic commit flag, signature + hash verification before switching, bootloader
rollback on boot-count failure, and separate persistent data. Walk through what happens if
power drops at each step — that's the whole test.

---

## Process questions

**"How do you test firmware?"** — Layered: unit tests on the host for pure logic (HAL
injected/faked), integration tests on hardware, hardware-in-the-loop in CI, plus static
analysis (cppcheck, clang-tidy, MISRA), sanitizers on the host build, code coverage, and
power-cycle/soak testing. Testable firmware = dependency-injected drivers.

**"How do you do code review?"** — Check correctness first (concurrency, error paths,
buffer bounds, integer overflow), then resource use (stack, heap, flash, ISR latency),
then readability. Ask for the failure case, not the happy path.

**"How do you handle a bug you can't reproduce?"** — Instrument for the next occurrence
(persistent logs, reset-cause capture, watchdog dumps), narrow with statistics from the
field, and don't ship a speculative fix — say explicitly you'd rather ship better
diagnostics than a guess.

**"Tell me about a hard bug you fixed."** Have two ready: one hardware-adjacent (signal
integrity, timing, a race with an ISR) and one software (memory corruption, a leak, a
deadlock). Structure: symptom → what you ruled out and how → the evidence that cracked it →
root cause → fix → what you changed so the class of bug can't recur. Interviewers care
about the **method** and about you distinguishing "I fixed the symptom" from "I found the
root cause".

**"How do you work with hardware engineers?"** — Review schematics before layout (test
points, pull-ups, debug header, boot straps, a spare GPIO or two, an INT line for every
sensor), agree on the bring-up plan and what's testable, and bring evidence (scope
captures), not opinions, when something's wrong.

**"What do you do when the spec is ambiguous?"** — State the assumption, implement the
narrow interpretation, flag it early with the cost of each option. Don't silently pick.

**Safety/standards** (if the role mentions it): MISRA C, ISO 26262 / IEC 61508 / IEC 62304,
ASIL levels, requirements traceability, no dynamic allocation, no recursion, bounded loops,
tool qualification, and code coverage targets (statement/branch/MC-DC).

---

## Questions to ask *them* (shows seniority)
- What's the product's lifecycle and update story after shipping?
- How is firmware tested — is there a HIL rig or is it manual?
- Who owns the schematic review, and does firmware get a say before layout?
- Yocto/Buildroot/vendor BSP? How far behind mainline is the kernel?
- What's the boot time and power budget, and are they currently met?
- Biggest source of field returns so far?

---

## Red flags to avoid in answers
- Saying "I'd just use `malloc`/`printf`" in a real-time context without qualifying.
- Not asking about constraints (RAM, flash, power, cost, deadline) before designing.
- Blaming hardware without a scope capture.
- Claiming an unfamiliar technology; say "I haven't used it; here's the closest thing I
  have done and how I'd approach it."

See also: [embedded/debugging.md](embedded/debugging.md), [embedded/bus-selection.md](embedded/bus-selection.md)
