# Linux Kernel Modules

## Q: What is a kernel module and why use one?
Object code (`.ko`) loadable into the running kernel at runtime. Lets you ship/update a
driver without rebuilding or rebooting, keeps the base image small, and speeds up
development. It runs with full kernel privileges — a bug is a panic, not a segfault.

## Q: The minimal module
```c
#include <linux/module.h>
#include <linux/init.h>

static int __init my_init(void) { pr_info("hello\n"); return 0; }
static void __exit my_exit(void) { pr_info("bye\n"); }

module_init(my_init);
module_exit(my_exit);
MODULE_LICENSE("GPL");            // non-GPL taints the kernel and loses EXPORT_SYMBOL_GPL
MODULE_AUTHOR("me");
MODULE_DESCRIPTION("demo");
```
Makefile:
```make
obj-m += mymod.o
all:
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules
```
Cross-compile: `make -C $KDIR M=$PWD ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- modules`.

## Q: Commands
`insmod mymod.ko`, `rmmod mymod`, `modprobe mymod` (resolves dependencies from
`modules.dep`), `lsmod`, `modinfo`, `depmod -a`, `dmesg`, `/proc/modules`,
`/sys/module/<name>/parameters/*`. Module params:
```c
static int debug = 0;
module_param(debug, int, 0644);
MODULE_PARM_DESC(debug, "enable debug");
```

## Q: Kernel space vs user space — the differences that matter
- No libc (kernel has its own `printk`, `kmalloc`, `strcpy`...), no floating point
  (without `kernel_fpu_begin`), small fixed stack (8–16 KB — no big locals, no recursion).
- No memory protection between modules; a bad pointer = **oops/panic**.
- Preemption and concurrency everywhere: SMP, interrupts, preemptible kernel.
- Must never sleep in atomic context (interrupt handler, spinlock held) — use `GFP_ATOMIC`.
- Copy data across the boundary explicitly: `copy_to_user`/`copy_from_user` (they can fault
  and sleep; check the return value — it's the number of **uncopied** bytes).

## Q: What's a "tainted" kernel?
A flag set when something reduces debuggability/support: proprietary module, forced module
load, a prior oops, unsigned module. `dmesg` prints the taint mask; upstream will ask you
to reproduce untainted.

## Q: `__init` / `__exit` / `__initdata`
Marks code that can be discarded after init to free memory. `EXPORT_SYMBOL()` /
`EXPORT_SYMBOL_GPL()` make a symbol available to other modules.

## Q: Kernel API stability
There is **no stable in-kernel ABI or API** — internal interfaces change between versions,
by design. Consequences: out-of-tree modules must be rebuilt per kernel (DKMS), and the
right long-term answer is to upstream your driver. The **user-space** ABI (syscalls,
`/proc`, `/sys`, ioctls) *is* stable — "we do not break user space."

## Q: How do you debug a kernel module?
- `printk`/`pr_debug` with log levels, `dev_dbg`/`dev_err` (adds device context),
  dynamic debug (`echo 'module mymod +p' > /sys/kernel/debug/dynamic_debug/control`).
- **Oops decoding**: read the message — faulting address, the `PC is at func+0x..`, the
  call trace, and the register dump. `decode_stacktrace.sh`, `addr2line` against `vmlinux`,
  `objdump -dS` and `scripts/faddr2line`.
- `ftrace` / `trace_printk`, `kprobes`/`kretprobes`, **eBPF/bpftrace**, `perf`.
- `KASAN`, `KMEMLEAK`, `lockdep`, `CONFIG_DEBUG_ATOMIC_SLEEP` — turn them on in a dev build.
- `kgdb`/`kdb` over serial, QEMU + gdb for real single-stepping, `crash` on a kdump vmcore.

## Q: Oops vs panic vs BUG vs WARN
`WARN_ON` prints a trace and continues; `BUG_ON` kills the context; an **oops** kills the
offending process and leaves the kernel in a questionable state; a **panic** halts
(configurable `panic=10` to auto-reboot, essential on embedded devices).

## Q: Concurrency primitives in the kernel
| | Sleeps? | Use |
|---|---|---|
| `spin_lock` | no | short sections; `_irqsave` variant when an ISR shares the data |
| `mutex` | yes | process context, longer sections |
| `semaphore` | yes | legacy; prefer mutex/completion |
| `completion` | yes | wait for "the thing finished" |
| `atomic_t` / `refcount_t` | no | counters |
| `RCU` | readers no | read-mostly lists |
| `seqlock` | no | rare writers, cheap readers (timekeeping) |
Rule: never sleep while holding a spinlock; never take a mutex in interrupt context.

## Q: Where do modules and firmware live?
`/lib/modules/$(uname -r)/`, blobs in `/lib/firmware` loaded by `request_firmware()`.
Module signing (`CONFIG_MODULE_SIG_FORCE`) and lockdown mode matter for secure boot.

## Q: Kernel build basics for embedded
`make ARCH=arm64 defconfig` / `menuconfig` / `savedefconfig`, `make Image dtbs modules`,
`make INSTALL_MOD_PATH=... modules_install`. Built-in (`y`) vs module (`m`) — built-in for
anything needed to mount the rootfs, modules for the rest. `initramfs` when the storage
driver must be a module.

See also: [device-drivers.md](device-drivers.md), [device-tree.md](device-tree.md)
