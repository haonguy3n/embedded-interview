# Interrupts & ISRs

## Q: What happens, in hardware, when an interrupt fires?
1. Peripheral asserts its IRQ line → interrupt controller (NVIC/GIC) sees it pending.
2. If enabled and its priority beats the current level, the core finishes/abandons the
   current instruction and takes the exception.
3. Hardware pushes context. On Cortex-M: 8 registers (R0–R3, R12, LR, PC, xPSR) are stacked
   automatically, LR is set to an EXC_RETURN magic value, and the vector is fetched from
   the vector table. On other cores you save registers manually in the prologue.
4. ISR runs; you clear the peripheral's interrupt flag.
5. Return (`BX LR` with EXC_RETURN) pops the frame and resumes.
Cortex-M extras: **tail-chaining** (skip pop+push between back-to-back ISRs, ~6 cycles),
**late arriving** (a higher-priority IRQ preempts during stacking), lazy FP stacking.

## Q: Rules for writing an ISR
- **Short.** Set a flag / push to a queue, defer the work to the main loop or a task.
- **No blocking**: no `printf`, no `malloc`, no mutex, no busy-wait on another peripheral.
- **Clear the source flag**, or you re-enter forever. Read-back after the write on some
  peripherals to avoid a spurious re-entry due to write buffering.
- Shared variables: `volatile` **and** atomic access (critical section or an
  interrupt-safe primitive). `volatile` alone doesn't make `count++` safe.
- Reentrancy: any function called from both the ISR and main must be reentrant.
- Watch stack depth — the ISR runs on someone's stack (MSP on Cortex-M).
- Never return a value / take arguments; on some toolchains you need
  `__attribute__((interrupt))`.

## Q: How do main and an ISR share data safely?
| Case | Solution |
|---|---|
| single flag | `volatile bool` (single-byte write is atomic on the core) |
| counter | critical section, or `atomic_fetch_add` |
| multi-byte struct / 32-bit on an 8-bit MCU | disable IRQs briefly, or double-buffer |
| stream of bytes | **SPSC lock-free ring buffer** (see [../c/bit-manipulation.md](../c/bit-manipulation.md)) |
| ISR → RTOS task | queue/semaphore *FromISR* API + `portYIELD_FROM_ISR` |

## Q: What is interrupt latency? What affects it?
Time from the hardware event to the first instruction of the ISR. Contributors:
- longest disabled-interrupt window in the whole system (critical sections! flash
  programming! the RTOS scheduler!)
- higher-priority ISRs currently running (and whether nesting is allowed)
- instruction completion time (a slow `LDM`/divide)
- context save, vector fetch, flash wait states / cache misses on the vector table
- for RTOS work: latency + ISR runtime + scheduler dispatch = **response time**
Measure it: toggle a GPIO at the event and at ISR entry, look on a scope.

## Q: Interrupt priority, preemption, nesting
NVIC priority: **lower number = higher priority**. Split into preemption (group) and
sub-priority bits. Same preemption level → no nesting, they run in sub-priority order.
On Cortex-M, `BASEPRI` masks everything at or below a level (so you can keep a
"zero-latency" high-priority IRQ enabled inside a critical section) while `PRIMASK`
masks all. FreeRTOS requires ISRs that call `FromISR` APIs to be at or below
`configMAX_SYSCALL_INTERRUPT_PRIORITY`.

## Q: Level-triggered vs edge-triggered
- **Level** — asserted while the condition holds. Can't miss it; must clear the source or
  it re-fires immediately. Sharable between devices (wired-OR).
- **Edge** — fires on the transition. Can be **missed** if it arrives while masked/being
  cleared; the classic "lost interrupt" hang. Needs a re-check of the status register
  before exiting the handler.
Rule for GPIO EXTI: level triggering plus a slow-to-clear source can livelock the CPU.

## Q: What is a spurious interrupt?
Fired with no pending source: caused by clearing a flag too late (write buffer), by a
glitch/bouncing input, or by disabling at the peripheral while it's already pending in the
NVIC. Handle gracefully — read status, if nothing is set, just return.

## Q: What's the difference between an interrupt, an exception, a fault, and a trap?
Interrupt = asynchronous, external. Exception = the umbrella term on ARM. Fault =
synchronous error (bus fault, usage fault, MMU fault, divide-by-zero). Trap/`SVC`/`SWI` =
deliberate software-generated exception used for syscalls. NMI can't be masked.

## Q: How do you debug a HardFault?
Read the fault status registers: `CFSR` (`MMFSR`/`BFSR`/`UFSR`), `HFSR`, `MMFAR`/`BFAR`.
Then recover the stacked frame (from MSP or PSP per `EXC_RETURN` bit 2) to get the faulting
PC and LR, and `addr2line` it. Common causes: null/wild pointer, unaligned access, stack
overflow (check the stack pointer vs your limits), calling a function pointer that's zero,
executing from a non-executable region, accessing a peripheral whose clock is off (the
classic on STM32).

## Q: Top half / bottom half — how does Linux do this?
- **Top half** = the hard IRQ handler: acknowledge, minimal work, IRQs off, cannot sleep.
- **Bottom half** = deferred: `softirq` (fixed set), `tasklet` (deprecated), **`workqueue`**
  (process context, *can sleep* — use for I2C/SPI access), or **threaded IRQ**:
```c
devm_request_threaded_irq(dev, irq, NULL, my_thread_fn,
                          IRQF_ONESHOT | IRQF_TRIGGER_RISING, "mydev", priv);
```
`IRQF_SHARED` requires your handler to check "was it me?" and return `IRQ_NONE` if not.
In hard IRQ context: no `msleep`, no `mutex_lock`, no `copy_to_user`, no `kmalloc(GFP_KERNEL)`
— use `GFP_ATOMIC`, `spin_lock_irqsave`, and `IRQ_WAKE_THREAD`.

## Q: When do you use polling instead of interrupts?
Very high event rates (interrupt overhead exceeds the work — NAPI in network drivers
switches from IRQ to polling under load), very short deterministic waits, early boot before
the vector table exists, or when latency jitter matters more than CPU usage.

## Q: Interrupts vs DMA?
DMA removes the per-byte interrupt entirely and gives you one interrupt per buffer. Use it
for streaming (UART, SPI, ADC, I2S). See [dma.md](dma.md).

## Q: What is priority inversion and how do you fix it?
A low-priority task holds a mutex a high-priority task needs; a medium-priority task
preempts the low one → the high task waits indefinitely. (Mars Pathfinder, 1997.)
Fixes: **priority inheritance** (bump the holder to the waiter's priority — FreeRTOS
mutexes do this) or **priority ceiling** (holder runs at the resource's ceiling priority).
Avoid it entirely by not sharing resources across widely separated priorities.

See also: [rtos.md](rtos.md), [dma.md](dma.md), [mcu-architecture.md](mcu-architecture.md)
