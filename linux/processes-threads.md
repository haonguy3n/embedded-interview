# Linux Processes, Threads & Scheduling

## Q: Process vs thread
A process is an address space + resources (fds, signal handlers, PID) with at least one
thread. Threads within a process share the address space, fds, and signals but have their
own stack, registers, TID, `errno`, and scheduling entity. In the kernel both are
`task_struct`s created by `clone()` with different sharing flags (`CLONE_VM|CLONE_FILES|...`)
— Linux schedules *threads*.
Trade-off: threads are cheap to create and share data directly (fast, dangerous); processes
are isolated (a crash kills only one) and need explicit IPC.

## Q: `fork()` — what happens?
Creates a near-copy of the caller. Returns 0 in the child, the child's PID in the parent,
−1 on error. Memory is shared **copy-on-write**. The child inherits fds (shared file
offsets!), but not pending signals, timers, or other threads.
`vfork` (borrow the address space, only for immediate exec), `posix_spawn`, and
`clone3`/`CLONE_VFORK` are the variants. `fork()` in a multithreaded program is a minefield:
only the calling thread survives, so a mutex held by another thread stays locked forever —
after `fork` a child may only call **async-signal-safe** functions until `exec`.

## Q: `exec` family
Replaces the process image; PID stays, fds stay open unless marked `FD_CLOEXEC`.
`execl/execv/execle/execve/execlp/execvp` — l=list, v=vector, e=env, p=PATH.
`fork` + `exec` + `waitpid` is the shell model.

## Q: Zombie vs orphan
- **Zombie** — exited but the parent hasn't `wait()`ed; the exit status entry lingers.
  Fix: `wait`/`waitpid`, or `signal(SIGCHLD, SIG_IGN)`, or a `SIGCHLD` handler.
  Zombies use a PID slot, not memory; thousands of them exhaust the PID space.
- **Orphan** — parent died first; reparented to `init`/`systemd` (or the nearest
  subreaper), which reaps it. Harmless.
- Daemon: `fork`, `setsid`, `fork` again, `chdir("/")`, `umask`, close/redirect fds — or
  just let systemd do it (`Type=simple`, no forking).

## Q: Process states in `ps`
`R` running/runnable, `S` interruptible sleep, `D` **uninterruptible sleep** (usually
blocked in I/O — cannot be killed, and a pile of `D` means a storage/NFS problem),
`T` stopped, `Z` zombie, `I` idle kernel thread.

## Q: pthreads API you should be able to write from memory
```c
pthread_t t;
pthread_create(&t, NULL, worker, arg);
pthread_join(t, &ret);           // or pthread_detach(t) if you never join
pthread_mutex_lock(&m); ... pthread_mutex_unlock(&m);
pthread_cond_wait(&cv, &m);      // ALWAYS in a while(!predicate) loop
pthread_cond_signal(&cv);        // signal one / broadcast all
```
Not joining and not detaching leaks the thread's stack and TCB.

## Q: Why must `pthread_cond_wait` be in a loop?
Spurious wakeups are permitted, and another thread may have consumed the condition before
you were scheduled. The mutex is atomically released while waiting and reacquired on return.

## Q: Mutex vs spinlock vs semaphore vs rwlock vs RCU
- **Mutex** — sleeps; correct when the critical section can be long or can block.
- **Spinlock** — busy-waits; only correct in kernel/atomic context or for extremely short
  sections on SMP. Spinning while holding it and being preempted is a disaster (hence
  `spin_lock_irqsave` in ISR context).
- **Semaphore** — counting; signalling and resource pools.
- **rwlock** — many readers or one writer; risk of writer starvation.
- **RCU** (kernel) — lock-free reads, deferred reclamation; ideal for read-mostly data.
- **futex** is the syscall underneath: uncontended lock/unlock stays in user space
  (an atomic CAS) and only enters the kernel when it must block. That's why a modern
  mutex is ~20 ns uncontended.

## Q: Deadlock, race, priority inversion
Same as [../embedded/rtos.md](../embedded/rtos.md): consistent lock ordering, `trylock` with
backoff, timeouts, and lock-free/immutable data. Detect with `helgrind`, TSan,
`/proc/lockdep` (kernel `CONFIG_PROVE_LOCKING`), and `gdb thread apply all bt` on a hung
process.

## Q: Linux scheduling classes
- `SCHED_OTHER`/`CFS` (default): fair share weighted by **nice** (−20…19), no real-time
  guarantee. (EEVDF replaced CFS internals in 6.6+.)
- `SCHED_BATCH`, `SCHED_IDLE`.
- **`SCHED_FIFO`** — real-time priority 1–99, runs until it blocks or yields.
- **`SCHED_RR`** — FIFO with a time slice among equals.
- **`SCHED_DEADLINE`** — EDF with runtime/period/deadline; admission-controlled.
Real-time tasks always preempt CFS tasks. `chrt -f 80 ./app`, `nice`, `taskset` for CPU
affinity, `/proc/sys/kernel/sched_rt_runtime_us` (the 95% throttle that stops an RT task
from locking up the box).

## Q: How do you make Linux (more) real-time?
`PREEMPT_RT` (mainline since 6.12): threaded IRQs, sleeping spinlocks, priority-inherited
mutexes, high-resolution timers → worst-case latency in the tens of µs instead of ms.
Then: `SCHED_FIFO` with sensible priorities, **CPU isolation** (`isolcpus`, `nohz_full`,
IRQ affinity away from the isolated core), `mlockall()` to avoid page faults, pre-fault
and pre-allocate everything, no dynamic allocation in the loop, disable CPU frequency
scaling and deep C-states. Measure with `cyclictest -m -p 80 -i 200 -h 400`.
Honest answer: for hard microsecond-level determinism, use an MCU or a dedicated core
(AMP with OpenAMP/RPMsg), not Linux.

## Q: Context switch — what does it cost and what triggers it?
Save/restore registers + switch the page tables (TLB flush unless tagged ASIDs/PCID) +
cache pollution: ~1–5 µs effective. Triggered by blocking I/O, preemption at the end of a
slice, a higher-priority wakeup, a syscall that sleeps, or an interrupt.
Measure: `vmstat 1` (`cs` column), `perf stat -e context-switches`.

## Q: Thread-local storage and reentrancy
`__thread` / `thread_local`, `pthread_key_create`. `errno` is per-thread. Reentrant vs
thread-safe: `strtok` vs `strtok_r`, `localtime` vs `localtime_r`. Signal handlers must use
only async-signal-safe functions (`write` yes, `printf` no).

## Q: Signals — what do you need to know?
`kill(pid, SIGTERM)`, `sigaction` (prefer over `signal`), `SIGKILL`/`SIGSTOP` can't be
caught, `SIGCHLD`, `SIGPIPE` (write to a closed socket — ignore it and check `EPIPE`),
`SIGSEGV`/`SIGBUS`/`SIGILL`/`SIGFPE` for faults. Signals interrupt slow syscalls with
`EINTR` (use `SA_RESTART` or retry loops). In a multithreaded process a signal is delivered
to any thread that doesn't block it — the standard pattern is to block signals in all
threads and use `sigwait`/`signalfd` in a dedicated one.

## Q: How do you see what a process is doing right now?
`ps -eLf`, `top -H`, `/proc/<pid>/{status,maps,fd,stack,wchan,sched,task}`, `pidstat`,
`strace -f -p`, `gdb -p` + `thread apply all bt`, `perf top -p`.

See also: [ipc.md](ipc.md), [linux-memory.md](linux-memory.md), [linux-debugging.md](linux-debugging.md)
