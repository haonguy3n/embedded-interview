# Debugging Hardware & Firmware (the war-story questions)

Interviewers rarely want a tool list — they want your **method**. Say it out loud:
*reproduce → isolate (HW or SW?) → bisect → form one hypothesis → make one change →
verify → understand the root cause before you "fix" it.*

## Q: What tools do you use, and for what?
| Tool | Answers |
|---|---|
| Logic analyzer (Saleae etc.) | protocol decode, timing between events, "did the bus even move?" |
| Oscilloscope | analog reality: rise times, ringing, glitches, voltage levels, noise, power rails |
| Multimeter | continuity, rails, current draw |
| Current probe / power analyzer | battery life, "who is waking us up?" |
| GPIO toggle + scope | the cheapest, most trusted timing measurement in embedded |
| JTAG/SWD + GDB | breakpoints, watchpoints, register/memory inspection, core dumps |
| SWO/ITM/RTT | non-blocking trace output |
| ETM trace | "what executed before the crash" — the only real answer for rare corruption |
| `strace`/`ltrace`/`perf`/`ftrace` | Linux-side, see [../linux/linux-debugging.md](../linux/linux-debugging.md) |

## Q: The board is dead — nothing on the console. Walk me through it.
1. Power: measure every rail at the pins, in sequence order. Check current draw against
   expectation (near-zero = not running; very high = short/backpowering).
2. Reset: is NRST released? Is it oscillating (bad WDT, brownout)?
3. Clock: crystal oscillating? (probe with a 10x probe, or output the clock on MCO.)
4. Boot pins / boot mode straps.
5. Can the debugger connect? If not, is readout protection or a low-power mode blocking it?
   Connect-under-reset.
6. Toggle a GPIO as the first line of `Reset_Handler` — proves you're executing.
7. Only then look at the console UART (pin mux, baud, TX/RX swap, ground).

## Q: A bug that only happens after hours/days. How do you find it?
- Instrument first: a circular log in noinit RAM that survives reset, plus reset-cause
  capture. Then let it fail and read the black box.
- Suspects: counter/tick **rollover** (see the `(int32_t)(now - then)` idiom), heap
  fragmentation, a slow leak, stack growth via a rare path, a `uint16_t` that overflows at
  65535, watchdog interaction, temperature drift, an ADC that saturates.
- Accelerate it: raise the tick rate, shrink the buffer, run at temperature, fuzz the input.
- Bisect the firmware history if it used to work.

## Q: "It works in debug but fails in release" — causes?
Missing `volatile` (the optimizer caches or removes the read), a race that the debugger's
timing hides, uninitialized variables (debug builds may zero the stack), UB the optimizer
exploited, code depending on a delay that only existed at -O0, stack differences, or
semihosting/`printf` providing the timing. Fix the cause; do **not** "fix" it by lowering
optimization.

## Q: "It works on my board but not on the production units"
Component tolerance (pull-ups, crystal load caps), a different silicon revision or die
lot, temperature, supply droop under load, floating pins on the reject unit, ESD damage,
or an assembly difference (missing 0 Ω, wrong footprint rotation). Ask for the failing unit
and compare against a good one on the scope — the difference is usually visible.

## Q: How do you debug memory corruption?
- Watchpoint on the address (`watch *(uint32_t*)0x2000_1234`) — the debugger stops at the
  writer. This is the single most effective technique and interviewers like to hear it.
- MPU region to trap writes to a region.
- Canaries around the suspect buffer, checked periodically.
- Turn on ASan/valgrind if it's Linux userspace.
- Check DMA destinations and lengths; check for an off-by-one in an ISR ring buffer.

## Q: Stack overflow — how do you detect it?
Paint the stack with a pattern at boot and scan for the high-water mark; RTOS overflow
hooks; an MPU guard region (or an unmapped guard page on Linux); `-fstack-usage` static
analysis. Symptoms: corrupted locals, HardFault with a nonsense PC, variables changing
"by themselves".

## Q: Intermittent I2C/SPI failures — HW or SW?
Put the analyzer on it and answer the question with evidence: if the waveform is malformed
(slow rise, wrong levels, ringing) it's hardware; if the waveform is clean but the
sequence is wrong (missing repeated START, wrong register, CS dropped early) it's software.
Then check the boring stuff: pull-ups, grounds, cable length, level shifting, and whether
an ISR is stalling the driver.

## Q: How do you profile firmware without a profiler?
DWT cycle counter around a section; GPIO toggle + scope for duty cycle; a periodic sampling
timer that records PC into a histogram (poor man's `perf`); count worst-case per-loop time
and log the max. On Linux: `perf record`, `perf top`, flame graphs.

## Q: How do you test firmware without hardware?
Layer it: separate pure logic from HAL behind an interface, unit-test the logic on the host
(Unity/Ceedling/GoogleTest), fake the HAL, run a QEMU or Renode simulation for
integration, and use a hardware-in-the-loop rig in CI for the rest. "Testable firmware
means dependency-injected drivers" is a strong answer.

## Q: What do you log, and how, in a production embedded device?
Levels, timestamps from a monotonic source, module tags, and a bounded ring in RAM/flash
that survives reset. Log **events and IDs**, not formatted strings (saves flash and
bandwidth — decode on the host). Never log inside an ISR synchronously. Include the reset
cause, firmware version and a crash dump (fault registers + stacked frame) on every boot.

## Q: A GDB session on an MCU — the commands
```
target extended-remote :3333    # openocd / pyocd / JLinkGDBServer
monitor reset halt
load ; file firmware.elf
break main ; continue
info registers ; x/16xw 0x20000000
watch g_flag
bt                              # needs a valid frame; after a fault, reconstruct from MSP/PSP
p/x *(volatile uint32_t*)0xE000ED28   # CFSR
```
`addr2line -e firmware.elf 0x08001234` maps a PC to source. Keep the `.elf` and `.map` of
every shipped build — you cannot debug a crash report without them.

See also: [mcu-architecture.md](mcu-architecture.md), [i2c.md](i2c.md), [spi.md](spi.md)
