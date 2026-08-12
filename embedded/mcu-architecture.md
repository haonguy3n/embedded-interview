# MCU Architecture, Boot & Build (Cortex-M focused)

## Q: What happens from power-on to `main()`?
1. Power rails stable, POR releases reset, clock source starts (internal RC first).
2. Core reads the **vector table** at the boot address: word 0 = initial **SP**,
   word 1 = **Reset_Handler** address.
3. `Reset_Handler` (startup file): optionally set the vector table offset (`VTOR`),
   configure clocks/PLL and flash wait states, then
   - copy `.data` from flash (LMA) to RAM (VMA),
   - zero `.bss`,
   - call `__libc_init_array` (C++ global constructors / `__attribute__((constructor))`),
   - call `main()`.
4. `main()` never returns; if it does, an infinite loop.
On a Linux-class SoC it's different: BootROM → SPL/first-stage (init DRAM) → U-Boot →
kernel. See [../linux/boot.md](../linux/boot.md).

## Q: Explain a linker script
Defines **memory regions** and maps **input sections** into **output sections** with load
and virtual addresses.
```ld
MEMORY {
  FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
  RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}
SECTIONS {
  .isr_vector : { KEEP(*(.isr_vector)) } > FLASH
  .text   : { *(.text*) *(.rodata*) } > FLASH
  .data   : { _sdata = .; *(.data*) _edata = .; } > RAM AT> FLASH   /* VMA RAM, LMA FLASH */
  _sidata = LOADADDR(.data);
  .bss    : { _sbss = .; *(.bss*) *(COMMON) _ebss = .; } > RAM
  ._stack : { . = . + 0x1000; } > RAM
}
```
- **VMA** = where it runs, **LMA** = where it's stored. `AT>` creates the difference that
  the startup copy loop resolves.
- `KEEP()` stops `--gc-sections` from discarding the vector table.
- Add `ASSERT(...)` to fail the build on RAM/flash overflow.
- `-ffunction-sections -fdata-sections -Wl,--gc-sections` to strip unused code.
- `arm-none-eabi-size`, the `.map` file, and `nm --size-sort` tell you where the flash went.

## Q: Harvard vs von Neumann?
Von Neumann: one bus for code and data (simpler, cheaper). Harvard: separate buses (fetch
and load in the same cycle → faster). Cortex-M3/M4 are "modified Harvard" — separate I- and
D-buses into one unified address space, so you *can* execute from RAM and read constants
from flash.

## Q: RISC vs CISC, pipelining, superscalar
RISC: fixed-width instructions, load/store architecture, many registers, easier to pipeline
(ARM, RISC-V). CISC: variable length, memory operands (x86 — internally decoded to
micro-ops anyway). Pipeline: fetch/decode/execute (3 stages on M3, 6 on M7 which is also
superscalar and branch-predicting). Hazards → stalls; a mispredicted branch or an
unaligned/flash-wait-state access costs cycles. This is why "instruction counting" fails
on M7 and works on M0.

## Q: Memory types on an MCU
Flash (NOR, XIP, wait states at high clocks — needs an ART/prefetch cache), SRAM,
TCM (tightly coupled, zero wait, no DMA on some parts), CCM, backup SRAM (kept on VBAT),
EEPROM or emulated EEPROM, external QSPI flash / SDRAM. Know which are DMA-reachable and
which are cached.

## Q: Cortex-M register/mode basics
R0–R12, SP (MSP/PSP), LR, PC, xPSR. Two stacks: **MSP** for handler mode/kernel, **PSP**
for threads (that's how an RTOS isolates task stacks). Handler vs Thread mode,
privileged vs unprivileged. `PRIMASK`/`BASEPRI`/`FAULTMASK` mask interrupts. NVIC handles
priorities and tail-chaining. `SysTick` is the standard 24-bit tick timer. `SVC` for
syscalls, `PendSV` for context switching, `WFI`/`WFE` for sleep.

## Q: MPU vs MMU
MPU: a handful of regions with attributes (RW/RO/NX, cacheable, shareable) — protection
only, no address translation, no virtual memory. Use it to catch stack overflow, make
`.text` read-only, mark a DMA buffer non-cacheable, and sandbox tasks.
MMU: page tables, virtual→physical translation, per-process address spaces — required for
Linux (no-MMU Linux exists via uClinux but is niche).

## Q: Clock tree and why it bites you
HSI/HSE → PLL → SYSCLK → AHB prescaler → APB1/APB2 prescalers → peripheral clocks, each
individually gated. Symptoms of getting it wrong: peripheral registers read back 0 or the
core hard-faults (clock not enabled), UART baud is off by a factor (wrong PCLK assumed),
timers tick at 2× (APB timer clock doubling rule), flash wait states too low → random
crashes at high clock. Always verify with MCO output on a pin or a scope.

## Q: Low-power modes and how you actually save power
Sleep (core off, peripherals on) → Stop (clocks off, RAM retained, wake on EXTI/RTC) →
Standby (everything off, wake resets the chip, only backup domain survives).
Practical levers: sleep in the idle task (`WFI`), use DMA so the CPU stays asleep, reduce
clock when idle, disable unused peripheral clocks and GPIO pull-ups, avoid floating inputs
(they oscillate and burn current), use the RTC for long timeouts, and **measure** with a
current probe — the answer is always a forgotten pull-up or a chatty sensor.
Energy per operation matters more than instantaneous current: racing to sleep often beats
running slowly.

## Q: Watchdog
Independent WDT on its own oscillator (survives a PLL failure); window WDT catches
"too-fast" kicks. Kick from a supervisor that verifies the system's health, not from a
timer ISR. Save and report the **reset cause**.

## Q: Bootloader / firmware update — how would you design one?
Two slots (A/B) plus a bootloader in a protected sector. Update writes to the inactive
slot, verifies CRC/signature, sets a "pending" flag in a non-volatile area, reboots;
the bootloader validates and switches, with a rollback if the app doesn't confirm
("watchdog-confirmed boot"). Must be power-fail safe at every step — the flag write is the
atomic commit point. Sign the image (ECDSA) and verify in the bootloader for secure boot;
chain from a ROM root-of-trust. Consider encrypted images to protect IP, and read-out
protection (RDP) to block debug access.

## Q: Debug interfaces
JTAG (5 pins, chain multiple devices) vs **SWD** (2 pins: SWDIO/SWCLK). SWO/ITM for
printf-style trace out one pin, ETM/ETB for full instruction trace, and RTT for fast
bidirectional debug over the debug port. Semihosting works but **blocks** if no debugger is
attached — never ship it.

## Q: Toolchain trivia they may ask
`arm-none-eabi-gcc` (bare metal, newlib/newlib-nano) vs `arm-linux-gnueabihf-gcc`
(Linux, glibc). `-mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard`,
`--specs=nano.specs` (small printf), `-Og -g3` for debuggable builds, `-flto`,
`objcopy -O binary/ihex` to make the flashable image.

See also: [interrupts.md](interrupts.md), [rtos.md](rtos.md), [debugging.md](debugging.md)
