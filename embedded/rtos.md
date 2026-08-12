# RTOS (FreeRTOS / Zephyr / real-time concepts)

## Q: What makes an OS "real-time"?
**Determinism**, not speed. A bounded, known worst-case response time. Hard real time =
missing a deadline is a failure (airbag, motor commutation). Soft = degraded quality
(audio glitch). Firm = the result is useless after the deadline but not catastrophic.

## Q: RTOS vs Linux vs bare-metal superloop
| | Superloop | RTOS | Linux |
|---|---|---|---|
| Determinism | good if simple | µs, bounded | ms, best effort (PREEMPT_RT: ~10s µs) |
| Footprint | ~0 | 5–20 KB | 4+ MB RAM, MMU |
| Complexity | grows badly | tasks/priorities | full userspace, drivers, networking |
| Use when | one job, tight cost | multiple timed activities | connectivity, filesystems, UI |
Superloop + interrupts + a state machine handles a surprising amount; add an RTOS when you
have several activities with different rates and blocking I/O.

## Q: Scheduling algorithms
- **Preemptive priority** — what an RTOS actually does. Highest ready task runs.
- **Round robin / time slicing** — among equal priorities.
- **Cooperative** — tasks yield voluntarily; no preemption bugs, but one bad task hangs all.
- **Rate Monotonic (RMS)** — static priorities by rate (shorter period = higher priority).
  Optimal among fixed-priority schemes. Schedulable if
  `Σ(Ci/Ti) ≤ n(2^(1/n) − 1)` (→ 0.693 as n→∞). This is a favourite exam question.
- **EDF** — dynamic, deadline nearest first, schedulable up to 100% utilization, but
  behaves badly under overload and is rare in small RTOSes.

## Q: Task states
`Running → Ready → Blocked (waiting on a queue/semaphore/delay) → Suspended → Deleted`.
The **idle task** runs at priority 0, frees deleted tasks' memory, and is where you put
`WFI` for low power (tickless idle).

## Q: What's in a TCB and what happens on a context switch?
TCB: stack pointer, priority, state, task-local storage, event list item, name.
Switch: save current registers on its stack, store SP in the TCB, pick the highest-priority
ready task, restore its SP and registers, return. On Cortex-M this is done in **PendSV**
at the lowest priority so it can't preempt an ISR; `SysTick` drives the tick and requests
PendSV. Typical cost: ~100 cycles.

## Q: Semaphore vs mutex — the question everyone asks
| | Mutex | Semaphore |
|---|---|---|
| Purpose | mutual exclusion | signalling / counting resources |
| Ownership | yes, only the taker releases | no, anyone can give |
| Priority inheritance | yes | no |
| From an ISR | **no** (can't own from an ISR) | yes (`xSemaphoreGiveFromISR`) |
| Recursive | optional | no |
Binary semaphore ≈ mutex without ownership → use it for ISR→task signalling, not for
protecting data.

## Q: Other synchronization primitives
- **Queue** — the RTOS workhorse: copies data, blocks with timeout, safe from an ISR.
- **Event flags / task notifications** — cheap (a 32-bit word in the TCB; FreeRTOS
  notifications are ~45× faster than a semaphore and need no separate object).
- **Mailbox** — queue of length 1, overwriting.
- **Critical section** — disable interrupts; shortest, hardest hammer.
- **Spinlock** — SMP only; pointless on a single core with preemption disabled.

## Q: Deadlock — the four conditions and how you avoid it
Mutual exclusion, hold-and-wait, no preemption, circular wait. Break any one:
- Always take locks in a **global order**.
- Use timeouts (`xSemaphoreTake(m, pdMS_TO_TICKS(100))`) and handle failure.
- Don't call unknown code while holding a lock.
- One lock per subsystem, or lock-free structures for producer/consumer.
Livelock = tasks keep changing state without progress. Starvation = a low-priority task
never runs (fix: aging, or don't design it that way).

## Q: Race condition — define and give a fix
Two contexts access shared state concurrently and at least one writes; result depends on
timing. Fix in order of preference: don't share (message passing), make it immutable,
make the access atomic, then lock.

## Q: What are the "FromISR" APIs about?
ISR-safe variants that never block and return whether a higher-priority task was woken:
```c
BaseType_t woken = pdFALSE;
xQueueSendFromISR(q, &data, &woken);
portYIELD_FROM_ISR(woken);      // switch immediately on ISR exit, don't wait for the tick
```
Skipping the yield means your "urgent" task waits up to a full tick.

## Q: How do you size a task's stack? Detect overflow?
Fill pattern + `uxTaskGetStackHighWaterMark()`, `configCHECK_FOR_STACK_OVERFLOW = 2`
(canary word check on every switch), or an MPU region per task (FreeRTOS-MPU, Zephyr
userspace). Remember: ISRs may run on the task stack on some ports; `printf`/float
formatting is a stack hog.

## Q: Tick rate — trade-offs?
Higher tick = finer delay granularity, more context-switch overhead and more wakeups
(worse for battery). 1 kHz is the common default. Timing precision better than a tick
requires a hardware timer, not `vTaskDelay`. **Tickless idle** stops the tick and
reprograms a wakeup timer — essential for coin-cell devices.

## Q: `vTaskDelay` vs `vTaskDelayUntil`
`vTaskDelay(n)` = "sleep n ticks from now" → drifts by however long your work took.
`xTaskDelayUntil(&last, n)` = fixed-period wakeup, no drift. Use it for control loops.

## Q: Interrupt latency vs scheduling latency in an RTOS
Worst-case = longest critical section + higher-priority ISRs + ISR body + scheduler
dispatch. Every `taskENTER_CRITICAL` in every driver contributes. This is why RTOS vendors
publish "maximum interrupt disable time".

## Q: Watchdog strategy in a multitask system
Don't kick the WDT from a timer ISR — that proves nothing. Have each critical task set its
own "alive" bit; a supervisor task ANDs them and only then kicks the hardware WDT.
Use the windowed WDT (too-early kicks also fault) and record the reset cause
(`RCC_CSR` / `WWDG` flags) into non-volatile storage for post-mortem.

## Q: Zephyr specifics worth knowing
Devicetree-driven configuration, Kconfig, west build system, unified kernel (threads +
work queues + `k_msgq`/`k_sem`/`k_mutex`), device model with `DEVICE_DT_INST_DEFINE`,
POSIX and networking subsystems built-in. It's the RTOS interviewers increasingly ask about
because it looks like the kernel.

## Q: How do you prove timing on a real system?
GPIO toggles + logic analyzer (cheapest and most trusted), cycle counter (`DWT->CYCCNT`),
SEGGER SystemView / Percepio Tracealyzer for task traces, or `ftrace`/`cyclictest` on
Linux-RT.

See also: [interrupts.md](interrupts.md), [../linux/processes-threads.md](../linux/processes-threads.md)
