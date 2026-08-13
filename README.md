# Embedded C/C++ Linux — Interview Prep

Q&A notes for embedded developer interviews (firmware + embedded Linux). Each file is one
topic, written as the questions interviewers actually ask plus the answer you'd give.

## C
| File | Covers |
|---|---|
| [c/pointers.md](c/pointers.md) | pointer types, decl parsing, arrays vs pointers, function pointers, `volatile`/`restrict`, classic puzzles |
| [c/c-basics.md](c/c-basics.md) | storage classes, `volatile`/`const`, padding, integer promotion, sections, preprocessor, UB |
| [c/memory-management.md](c/memory-management.md) | layout, malloc internals, pools, stack sizing, alignment, DMA cache coherency, leaks |
| [c/bit-manipulation.md](c/bit-manipulation.md) | register macros, bit tricks, ring buffer, critical sections, fixed point, tick rollover |

## C++
| File | Covers |
|---|---|
| [cpp/oop.md](cpp/oop.md) | four pillars, vtables, virtual dtor, rule of 0/3/5, diamond, SOLID, patterns, C++ in firmware |
| [cpp/cpp-modern.md](cpp/cpp-modern.md) | RAII, smart pointers, move semantics, templates/concepts, lambdas, atomics, exceptions |
| [cpp/cpp-memory.md](cpp/cpp-memory.md) | new vs malloc, placement new, object layout, POD/trivial, mangling, container invalidation |

## Embedded
| File | Covers |
|---|---|
| [embedded/bus-selection.md](embedded/bus-selection.md) | **I2C vs SPI vs UART vs CAN — when and why**, bandwidth math, real trade-offs |
| [embedded/i2c.md](embedded/i2c.md) | protocol, pull-ups, clock stretching, arbitration, bus recovery, Linux i2c-dev/regmap |
| [embedded/spi.md](embedded/spi.md) | modes, CS handling, DMA, bring-up checklist, spidev + DT |
| [embedded/uart.md](embedded/uart.md) | framing, baud error, flow control, RS-232/485, DMA+IDLE, termios |
| [embedded/can.md](embedded/can.md) | arbitration, bit timing, error states/bus-off, CAN FD, SocketCAN, LIN |
| [embedded/interrupts.md](embedded/interrupts.md) | ISR rules, latency, priorities, edge vs level, HardFault debug, Linux top/bottom half |
| [embedded/dma.md](embedded/dma.md) | modes, double buffering, cache coherency, Linux DMA API, classic bugs |
| [embedded/rtos.md](embedded/rtos.md) | scheduling, mutex vs semaphore, deadlock, priority inversion, stack sizing, tickless |
| [embedded/mcu-architecture.md](embedded/mcu-architecture.md) | boot flow, linker scripts, MPU vs MMU, clock tree, low power, bootloader/OTA |
| [embedded/debugging.md](embedded/debugging.md) | method + tools, dead board, heisenbugs, memory corruption, HIL testing |

## Linux
| File | Covers |
|---|---|
| [linux/linux-basics.md](linux/linux-basics.md) | everything-is-a-file, permissions, links, commands, static vs dynamic, BusyBox |
| [linux/processes-threads.md](linux/processes-threads.md) | fork/exec, zombies, pthreads, sync primitives, scheduling classes, PREEMPT_RT, signals |
| [linux/ipc.md](linux/ipc.md) | pipes, sockets, shm, mq, epoll, fd passing, dma-buf, D-Bus, netlink |
| [linux/linux-memory.md](linux/linux-memory.md) | virtual memory, page faults, RSS/PSS, page cache, OOM, kmalloc vs vmalloc, mmap |
| [linux/kernel-modules.md](linux/kernel-modules.md) | module skeleton, kernel vs user space, oops decoding, locking, no stable ABI |
| [linux/device-drivers.md](linux/device-drivers.md) | char drivers, ioctl, sysfs, device model/probe, ioremap, poll, gpiod, UIO |
| [linux/device-tree.md](linux/device-tree.md) | why DT, syntax, compatible/reg/phandles, overlays, common mistakes |
| [linux/boot.md](linux/boot.md) | BootROM→SPL→U-Boot→kernel→init, initramfs, boot time, secure boot, A/B updates, systemd |
| [linux/filesystems.md](linux/filesystems.md) | inodes, ext4/UBIFS/squashfs/overlayfs, power-fail safety, flash wear, MTD/UBI |
| [linux/networking.md](linux/networking.md) | TCP/UDP, sockets, framing, ip/ethtool/tcpdump, MAC+PHY, MQTT, TLS on devices |
| [linux/linux-debugging.md](linux/linux-debugging.md) | gdb/core dumps, strace, perf, ftrace, eBPF, USE method, RT latency hunting |
| [linux/build-systems.md](linux/build-systems.md) | Yocto vs Buildroot, recipes, cross toolchains, CMake/Make, reproducibility, licensing |

## Algorithms
| File | Covers |
|---|---|
| [algorithms/leetcode-patterns.md](algorithms/leetcode-patterns.md) | the 10 patterns that cover most rounds + complexity cheat sheet |
| [algorithms/embedded-coding-problems.md](algorithms/embedded-coding-problems.md) | ring buffer, memcpy, CRC, debounce, FSM parser, fixed point, pool allocator |

## Coding rules
How to write code a senior approves — judgement rather than syntax, drawn from two real
embedded C++ trees that deliberately disagree with each other. See
[coding-rules/README.md](coding-rules/README.md).

| File | Covers |
|---|---|
| [coding-rules/functions-and-classes.md](coding-rules/functions-and-classes.md) | when to extract a function, when something deserves a class, when an interface earns its keep, composition vs inheritance, backend selection without `#ifdef` |
| [coding-rules/readable-code.md](coding-rules/readable-code.md) | naming, the comment policy, guard clauses, `const`/`explicit`/`override`, header hygiene, pre-PR checklist |
| [coding-rules/errors-and-ownership.md](coding-rules/errors-and-ownership.md) | exceptions vs error values, `Expected<T>`, static factory vs two-phase init, RAII, ownership in signatures, never faking a guarantee |
| [coding-rules/concurrency-and-resources.md](coding-rules/concurrency-and-resources.md) | fd-driven event loops, where locks go, `atomic` vs mutex vs `volatile`, queue depth and backpressure, fd ownership |
| [coding-rules/testing-and-review.md](coding-rules/testing-and-review.md) | testing the part with no hardware in it, tests that cannot fail, watchdogs, sanitizers, what to look for in review |
| [coding-rules/module-and-api-design.md](coding-rules/module-and-api-design.md) | dependency direction, board facts as data, public headers, DRY with real bug stories, deciding what *not* to build |

## Soft / design
[behavioral-and-design.md](behavioral-and-design.md) — system design prompts, process
questions, "hardest bug" structure, questions to ask them.

---

### Suggested order if you're short on time
1. [c/pointers.md](c/pointers.md) + [c/c-basics.md](c/c-basics.md) + [c/bit-manipulation.md](c/bit-manipulation.md)
2. [embedded/bus-selection.md](embedded/bus-selection.md) then [embedded/i2c.md](embedded/i2c.md) / [embedded/spi.md](embedded/spi.md)
3. [embedded/interrupts.md](embedded/interrupts.md) + [embedded/rtos.md](embedded/rtos.md)
4. [linux/processes-threads.md](linux/processes-threads.md) + [linux/device-drivers.md](linux/device-drivers.md) + [linux/boot.md](linux/boot.md)
5. [cpp/oop.md](cpp/oop.md) if the JD says C++
6. [algorithms/embedded-coding-problems.md](algorithms/embedded-coding-problems.md) the night before
