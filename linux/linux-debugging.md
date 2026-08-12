# Linux Debugging & Profiling

## Q: Your process crashed in the field. What do you do?
1. **Core dump**: `ulimit -c unlimited`, `/proc/sys/kernel/core_pattern` (or
   `coredumpctl` with systemd). Then `gdb ./app core` → `bt full`, `info threads`,
   `thread apply all bt`.
2. Keep the **unstripped binary with debug symbols** for every release
   (`objcopy --only-keep-debug` + build-id), or the core is useless.
3. If you can't dump: a `SIGSEGV` handler using `backtrace_symbols_fd()` (async-signal-safe
   enough in practice) writing to a file, plus the faulting address from `siginfo`.
4. Reproduce under ASan/valgrind if you can.

## Q: gdb commands you must know
```
gdb ./app / gdb -p PID / gdb ./app core
break file.c:42 / break func if x==3 / tbreak
run / continue / next / step / finish / until
bt / bt full / frame N / up / down / info locals / info args
print var / p/x reg / x/16xb ptr / ptype / set var x=5
watch var / rwatch / awatch          # hardware watchpoints — best tool for corruption
info threads / thread N / thread apply all bt
info registers / disassemble / info sharedlibrary / info proc mappings
catch throw / catch syscall
```
Remote: `gdbserver :1234 ./app` on the target, `gdb-multiarch` + `target remote host:1234`
and `set sysroot` on the host. That's the standard cross-debugging setup — mention it.

## Q: strace / ltrace
`strace -f -tt -T -e trace=openat,read,write -p PID` — every syscall, its arguments,
return value and duration. Finds: missing files/permissions, wrong device path, blocking
calls, unexpected `EINTR`, config not being read. `ltrace` does library calls.
Huge slowdown, so not for production hot paths.

## Q: perf
```bash
perf top                                  # what's hot right now
perf record -g -F 999 -p PID -- sleep 10  # sample with call graphs
perf report / perf script | flamegraph.pl
perf stat -e cycles,instructions,cache-misses,context-switches ./app
perf trace / perf sched latency / perf lock
```
Answers "why is my CPU at 100%" and "why is this loop slow" (IPC, cache misses, branch
misses). Needs `perf_event_paranoid` and ideally frame pointers or DWARF unwinding.

## Q: ftrace / trace-cmd / LTTng / eBPF
- `ftrace`: `/sys/kernel/tracing` — `function`, `function_graph`, `irqsoff`, `preemptoff`,
  `wakeup_rt` tracers; tracepoints; `trace_printk`. The kernel-side answer to latency
  questions. `trace-cmd record -p function_graph -g my_func`.
- **eBPF/bpftrace**: `bpftrace -e 'kprobe:vfs_read { @[comm] = count(); }'`, plus the
  bcc tools (`execsnoop`, `opensnoop`, `biolatency`, `runqlat`, `offcputime`). The modern
  answer for production observability; mention it.
- LTTng for low-overhead full-system tracing on embedded with a host-side viewer.

## Q: The USE method — how to triage a slow system in 60 seconds
For each resource check **Utilization, Saturation, Errors**:
```
uptime; dmesg -T | tail; vmstat 1; mpstat -P ALL 1; pidstat 1;
iostat -xz 1; free -m; sar -n DEV 1; top
```
CPU-bound (high user %) → `perf`. I/O-bound (high `wa`, `D`-state procs) → `iostat`,
`biolatency`. Memory → paging/OOM. Lock contention → `offcputime`, `perf lock`.

## Q: My daemon hangs. Diagnose without a debugger.
`cat /proc/<pid>/status` (state), `/proc/<pid>/wchan` (kernel function it's sleeping in),
`/proc/<pid>/stack`, `/proc/<pid>/syscall`, `ls -l /proc/<pid>/fd`, then
`gdb -p` + `thread apply all bt` to see the deadlock. `D` state = stuck in the kernel,
usually I/O — look at the storage/network driver, not your code.

## Q: Sanitizers vs valgrind
ASan/UBSan/TSan/MSan: compile-time instrumentation, ~2× slowdown, best coverage of
memory and UB bugs — use them in CI. Valgrind: no recompile, ~20× slowdown, also catches
uninitialized reads out of the box; `helgrind`/`drd` for races, `massif` for heap profiling,
`callgrind` for instruction-level profiles. On a constrained target, cross-compile with
sanitizers or run the logic natively on the host.

## Q: Kernel-side debugging
`dmesg -w`, dynamic debug, `printk` levels, oops decoding + `faddr2line`, `kdump`/`crash`,
`kgdb` over serial, `lockdep`, `KASAN`, `kmemleak`, and `/proc/interrupts`,
`/proc/softirqs`, `/sys/kernel/debug/*`. See [kernel-modules.md](kernel-modules.md).

## Q: Latency spikes in a "real-time" application — how do you find them?
`cyclictest -m -p 90 -i 200 -h 400 -q` for the baseline; `ftrace`'s `irqsoff`/`preemptoff`
tracers, `hwlat` detector (SMI/firmware stalls), `perf sched latency`, and check:
CPU frequency scaling and C-states, page faults (use `mlockall`), IRQ affinity,
another process at the same RT priority, RT throttling, and any `printk` to a serial
console (slow, and it holds a lock).

## Q: How do you debug something you can't attach to (production, no console)?
Structured logging with levels and rate limiting, a persistent ring buffer, metrics
exported over the network, `pstore`/`ramoops` to keep the last kernel oops across reboot,
watchdog reset-cause reporting, and remote crash upload. Design for this before you ship —
that's the senior answer.

See also: [processes-threads.md](processes-threads.md), [../embedded/debugging.md](../embedded/debugging.md)
