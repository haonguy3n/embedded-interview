# Linux Memory Management

## Q: Virtual memory — why?
Isolation (a process can't see another's memory), a uniform flat address space regardless
of physical fragmentation, demand paging and overcommit, copy-on-write `fork`, shared
libraries and shared memory mapped once physically, and mmap'd file I/O.
MMU translates page-by-page (4 KB base; 2 MB/1 GB huge pages) via multi-level page tables;
the **TLB** caches translations, a miss costs a page-table walk.

## Q: What's in a process's address space?
`cat /proc/<pid>/maps`: text, rodata, data/bss, heap (brk), mmap region (libraries,
anonymous mappings, thread stacks), main stack, vdso/vvar. Kernel space is mapped in every
process but inaccessible from user mode (and with KPTI, largely unmapped during user
execution to mitigate Meltdown).

## Q: Page fault types
- **Minor** — the page is in memory, just needs a mapping (CoW write, page-cache hit,
  first touch of an anonymous page → zero page).
- **Major** — must read from disk/swap. Orders of magnitude slower.
- **Invalid** — SIGSEGV.
`ps -o min_flt,maj_flt`, `perf stat -e page-faults`.

## Q: RSS vs VSZ vs PSS vs shared
- **VSZ** — total virtual reservation; nearly meaningless (includes untouched mappings).
- **RSS** — resident pages, but shared pages are counted in *every* process.
- **PSS** — shared pages divided by sharers → what you want for "how much does this process
  really use". `/proc/<pid>/smaps_rollup`, `smem`.
- Sum of RSS across processes overcounts massively; that's a classic trick question.

## Q: Page cache, dirty pages, writeback
File reads/writes go through the page cache; "free" memory being small is normal and fine
(`free -h`: look at **available**, not free). Dirty pages are flushed by writeback threads
per `vm.dirty_ratio`/`dirty_background_ratio`/`dirty_expire_centisecs`. `sync`, `fsync(fd)`,
`fdatasync`, `O_DIRECT` (bypass the cache), `posix_fadvise`, `madvise`.
On embedded flash devices, tuning dirty ratios and using `sync` at the right times is the
difference between clean shutdowns and corrupted filesystems.

## Q: Overcommit and the OOM killer
Linux hands out more virtual memory than it has (`vm.overcommit_memory` 0=heuristic,
1=always, 2=strict with `overcommit_ratio`). When it can't back a page it invokes the OOM
killer, which scores tasks (`oom_score`, tunable via `oom_score_adj`) and kills one.
On an embedded device: prefer strict overcommit or cgroup v2 `memory.max`/`memory.high`
so the *right* process dies (or none does), and check `dmesg` for the OOM report which
includes an RSS table of all tasks.

## Q: `kmalloc` vs `vmalloc` vs `get_free_pages` (kernel side)
- `kmalloc` — physically contiguous, fast, size-limited (a few MB max, practically ≤128 KB),
  **DMA-able**. Flags: `GFP_KERNEL` (may sleep), `GFP_ATOMIC` (interrupt context, no sleep),
  `GFP_DMA`.
- `vmalloc` — virtually contiguous only, larger sizes, slower, **not DMA-safe**, uses TLB
  entries.
- `__get_free_pages`/`alloc_pages` — page granularity, buddy allocator.
- `kmem_cache_create`/slab — fixed-size object pools, low fragmentation (`/proc/slabinfo`).
- `devm_kzalloc` — device-managed, freed automatically when the device is removed; use it in
  drivers to eliminate a whole class of leaks.

## Q: Swap on an embedded system?
Usually **off** — writing to eMMC/NAND wears it out and swap latency ruins determinism.
Alternatives: `zram` (compressed RAM block device — very common on embedded/Android),
`zswap`, or just size the RAM correctly. Use `mlockall(MCL_CURRENT|MCL_FUTURE)` for
real-time processes so nothing can be evicted.

## Q: `mmap` — what does it give you?
```c
void *p = mmap(NULL, len, PROT_READ|PROT_WRITE, MAP_SHARED, fd, offset);
```
Flags: `MAP_SHARED` (writes go to the file/other processes) vs `MAP_PRIVATE` (CoW),
`MAP_ANONYMOUS` (no file — this is how malloc gets big blocks), `MAP_FIXED`,
`MAP_POPULATE` (prefault — good for RT), `MAP_LOCKED`.
Embedded uses: register access via `/dev/mem` or UIO, shared memory, zero-copy frame
buffers, loading a large read-only asset without copying. `offset` must be page-aligned.
`munmap`, `msync`, `mprotect`, `mremap` round it out.

## Q: How does a driver map device memory to user space?
Implement `.mmap` in `file_operations` and call `remap_pfn_range()` (or `dma_mmap_coherent`
for DMA buffers) with `pgprot_noncached(vma->vm_page_prot)`. UIO and vfio do this
generically so you can write a user-space driver.

## Q: Why is `/dev/mem` restricted?
It exposes all physical memory — a root-equivalent hole. `CONFIG_STRICT_DEVMEM` limits it
to device regions. Prefer a proper driver, UIO, or `/dev/gpiochip*`-style interfaces in
production.

## Q: Memory zones and highmem
`ZONE_DMA`/`ZONE_DMA32` (devices with limited addressing), `ZONE_NORMAL`,
`ZONE_HIGHMEM` (32-bit only: RAM above the ~896 MB directly-mapped window, needs temporary
kmap). On 64-bit ARM there's no highmem — a good "do you know why this used to matter"
question.

## Q: How do you reserve memory for a device at boot?
Device tree `reserved-memory` node (CMA region or a static carveout), `mem=` /
`memmap=` bootargs, or `dma_declare_coherent_memory`. **CMA** gives the kernel movable use
of the region until the driver needs it contiguously — the standard answer for camera and
video buffers.

## Q: Tools
`free -h`, `vmstat 1`, `/proc/meminfo`, `/proc/<pid>/{status,maps,smaps_rollup}`, `pmap -x`,
`smem`, `slabtop`, `page-types`, `perf mem`, `valgrind massif`, `heaptrack`,
`echo 3 > /proc/sys/vm/drop_caches` (test only, never a fix).

See also: [../c/memory-management.md](../c/memory-management.md), [device-drivers.md](device-drivers.md)
