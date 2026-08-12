# Memory Management (C, embedded + Linux)

## Q: Describe the memory layout of a running C program
```
high  +------------------+
      | env / argv       |
      | stack            |  grows down, per-thread
      |    |             |
      |    v             |
      |                  |
      |    ^             |
      | heap             |  grows up (brk) / mmap regions
      | .bss             |  zero-init globals
      | .data            |  init globals
      | .rodata          |  literals, const
      | .text            |  code
low   +------------------+
```
On an MCU: `.text/.rodata` in flash, `.data` copied flash→RAM by startup, `.bss` zeroed,
stack at top of RAM growing down, heap after `.bss` growing up. They collide silently.

## Q: `malloc/calloc/realloc/free`
- `calloc(n, sz)` zeroes and checks `n*sz` overflow. `malloc` doesn't zero.
- `realloc(p, 0)` is implementation-defined; `realloc(NULL, n) == malloc(n)`.
- `realloc` may move the block — **never** `p = realloc(p, n)` without a temp, you leak
  on failure.
- `free(NULL)` is legal and a no-op. Double free / free of non-malloc pointer = UB.
- Where does the memory come from? glibc: `brk` for small, `mmap` for ≥ `MMAP_THRESHOLD`
  (128 KB default). Freed memory usually is **not** returned to the OS.

## Q: Why is dynamic allocation discouraged in embedded/real-time?
1. **Fragmentation** — long-running system eventually fails a valid-size alloc.
2. **Non-deterministic latency** — malloc is not O(1), often takes a lock.
3. **No recovery path** — what do you do when it returns NULL on an ECU?
Alternatives: static allocation, fixed-size **memory pools / slab**, ring buffers,
stack allocation with known bounds. MISRA/AUTOSAR ban heap after init.

## Q: Write a simple fixed-block pool allocator
```c
typedef struct blk { struct blk *next; } blk_t;
static blk_t *free_list;

void pool_init(void *mem, size_t blk_sz, size_t n) {
    char *p = mem;
    free_list = NULL;
    for (size_t i = 0; i < n; i++, p += blk_sz) {
        ((blk_t *)p)->next = free_list;
        free_list = (blk_t *)p;
    }
}
void *pool_alloc(void) {
    blk_t *b = free_list;
    if (b) free_list = b->next;
    return b;                       // O(1), no fragmentation
}
void pool_free(void *p) { ((blk_t *)p)->next = free_list; free_list = p; }
```
(Make it interrupt-safe with a critical section or a lock-free CAS.)

## Q: Stack vs heap
| | Stack | Heap |
|---|---|---|
| Alloc | move SP, O(1) | allocator, O(?) |
| Lifetime | scope | manual |
| Size | fixed at thread create (8 MB default on Linux, KBs on MCU) | large |
| Fragmentation | none | yes |
| Thread safety | per-thread | needs lock |

## Q: How do you size a stack on an MCU?
- Static analysis: `-fstack-usage` / `objdump` call graph, GCC `-Wstack-usage=N`.
- Runtime: fill the stack with a pattern (0xDEADBEEF) at boot, later scan for the
  high-water mark. FreeRTOS `uxTaskGetStackHighWaterMark()`.
- Hardware: MPU region or stack-limit register (ARMv8-M `MSPLIM`) to trap overflow.
Beware: ISRs use the stack too (MSP on Cortex-M), and so does `printf` (can be 500+ bytes).

## Q: Classic memory bugs and the tools that find them
| Bug | Tool |
|---|---|
| leak | valgrind memcheck, ASan `LeakSanitizer`, `mtrace` |
| buffer overflow | ASan, valgrind, `-fstack-protector`, MPU |
| use-after-free | ASan, valgrind |
| uninitialized read | MSan, valgrind |
| data race | TSan, helgrind |
| stack overflow | guard page (Linux), MPU/canary (MCU) |
Compile with `-g -fsanitize=address,undefined` in CI; it's cheap and catches most of them.

## Q: Memory leak in a long-running embedded Linux daemon — how do you find it?
1. Confirm: `/proc/<pid>/status` VmRSS trend, `smem`, `pmap -x`.
2. Is it heap or mappings? `/proc/<pid>/smaps`, `malloc_stats()`.
3. `valgrind --leak-check=full` if you can afford 20x slowdown, else ASan build, else
   `LD_PRELOAD` a malloc tracer / heaptrack.
4. Glibc caveat: RSS can grow from fragmentation with no leak — try `malloc_trim()`,
   or `MALLOC_ARENA_MAX=2` for thread-heavy apps.

## Q: What is memory alignment and why does it matter?
CPU fetches naturally-aligned words. Misaligned: extra cycle on x86, **fault** on many
ARM/MIPS configs, and never atomic. `alignas`/`__attribute__((aligned(N)))`,
`posix_memalign`, `aligned_alloc`. DMA buffers usually must be cache-line aligned
(32/64 B) so a cache maintenance op doesn't clobber a neighbour.

## Q: Cache coherency with DMA — the classic embedded Linux question
- **CPU → device (TX)**: clean/flush the cache before starting DMA, else the device reads
  stale RAM.
- **Device → CPU (RX)**: invalidate the cache before reading, else the CPU sees stale lines.
- Linux API: `dma_map_single()/dma_unmap_single()` with `DMA_TO_DEVICE`/`FROM_DEVICE`,
  or coherent (uncached) memory via `dma_alloc_coherent()`.
- Never touch a buffer while it's mapped to the device.

## Q: `mmap` — what is it and when do you use it?
Maps a file or anonymous memory into the process address space. Uses: zero-copy file I/O,
shared memory between processes, **and in embedded, `/dev/mem` or a UIO device to reach
hardware registers from user space**:
```c
int fd = open("/dev/mem", O_RDWR | O_SYNC);
volatile uint32_t *gpio = mmap(NULL, 0x1000, PROT_READ|PROT_WRITE,
                               MAP_SHARED, fd, 0x3F200000);
```
`O_SYNC` gets you an uncached mapping — mandatory for device registers.

## Q: Virtual memory basics they'll ask
MMU translates virtual→physical per page (4 KB typical) via page tables; TLB caches the
translations. Benefits: isolation, no fragmentation of the physical space, demand paging,
CoW `fork`, shared libraries. Page fault → kernel maps a page or SIGSEGV.
MPU (Cortex-M) is not an MMU: it only enforces permissions on regions, no translation.

## Q: What's copy-on-write?
`fork()` shares parent pages read-only; the first write traps and copies just that page.
Makes `fork+exec` cheap. Same mechanism backs `MAP_PRIVATE` file mappings.

## Q: OOM killer
Linux overcommits (`/proc/sys/vm/overcommit_memory`); when it can't back the promise it
kills a process by `oom_score`. Tune with `oom_score_adj`. On an embedded box, prefer
turning overcommit off or using cgroups memory limits so the *right* thing dies.

See also: [../linux/linux-memory.md](../linux/linux-memory.md), [pointers.md](pointers.md)
