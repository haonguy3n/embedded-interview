# DMA

## Q: What is DMA and why use it?
A dedicated engine that moves data between memory and peripherals (or memory↔memory)
without CPU involvement. Benefits: CPU freed (or asleep), no per-byte interrupt, higher
sustained throughput, lower and more predictable latency for other work.
Cost: setup overhead (for a 4-byte transfer, `memcpy` wins), bus contention with the CPU,
cache coherency problems, and much harder debugging.

## Q: Transfer modes
- **Peripheral → memory** (UART/SPI/ADC RX), **memory → peripheral** (TX), **mem → mem**.
- **Normal** (stop at the end) vs **circular** (auto-reload — the basis of continuous ADC
  sampling and UART RX ring buffers).
- **Single vs burst** (4/8/16 beats — better bus efficiency to SDRAM).
- **Scatter-gather / linked-list descriptors** — a chain of transfers; how Ethernet and USB
  controllers work.
- **Double buffering / half-transfer interrupt** — process the first half while the second
  fills. This is *the* pattern for audio and ADC streams; know it.

## Q: How do you configure a DMA transfer? (typical MCU)
Source address + increment, destination address + increment, data width (byte/half/word,
must match the peripheral register width), count, direction, priority, channel/request
line (which peripheral triggers it), circular flag, interrupt enables
(half-transfer / transfer-complete / transfer-error). Then enable the peripheral's
"DMA request" bit — the most commonly forgotten step.

## Q: Cache coherency with DMA — explain it
The DMA engine talks to RAM (or the bus fabric); the CPU talks through its cache. So:
- **Before a memory→peripheral (TX) transfer**: **clean/flush** the cache so the data
  actually reached RAM.
- **Before/after a peripheral→memory (RX) transfer**: **invalidate** the cache so the CPU
  doesn't read stale lines.
- Buffers must be **cache-line aligned and line-size padded**, or an invalidate on your
  buffer destroys a neighbouring variable that shares the line.
- Alternatives: mark the region non-cacheable via MPU/MMU, or use `dma_alloc_coherent()`
  on Linux.
Cortex-M7/A with D-cache is where people first hit this ("works on M4, breaks on M7").

## Q: Linux DMA API — what do you need to say?
```c
/* streaming: buffer you already own, mapped for one transfer */
dma_addr_t dma = dma_map_single(dev, buf, len, DMA_TO_DEVICE);
/* ... start hardware ... */
dma_unmap_single(dev, dma, len, DMA_TO_DEVICE);

/* coherent/consistent: long-lived, uncached, for descriptor rings */
void *cpu = dma_alloc_coherent(dev, size, &dma_handle, GFP_KERNEL);
```
Key points: never touch the buffer while it's mapped to the device; use
`dma_sync_single_for_cpu/for_device` if you must; set `dma_set_mask_and_coherent()` to
declare addressing capability; the returned `dma_addr_t` is a **bus address**, which may
differ from the physical address (IOMMU or a bus offset); DMA needs physically contiguous,
non-highmem memory (`kmalloc`/`dma_alloc_coherent`, **not** `vmalloc`).
The dmaengine framework (`dma_request_chan`, `dmaengine_prep_slave_sg`, `dma_async_issue_pending`)
is used by peripheral drivers on SoCs.

## Q: What's an IOMMU / SMMU and why care?
Address translation and protection for devices, the MMU equivalent for DMA. Lets you give
a device a contiguous virtual view of scattered pages, enables safe device pass-through to
VMs and user space (VFIO), and prevents a buggy or hostile device from DMAing over kernel
memory (DMA attacks). Also why `dma_addr_t != phys_addr_t`.

## Q: DMA bugs you should be able to name
- Forgot the cache maintenance (works when optimizations/caches are off).
- Buffer on the **stack** that went out of scope before the transfer finished.
- Buffer in a memory region the DMA controller cannot reach (e.g. CCM RAM on STM32F4 is
  not reachable by DMA1, TCM on M7).
- Wrong data width → every other byte, or a bus fault.
- Race between "transfer complete" and dropping SPI CS (shift register still busy).
- Circular buffer overrun: you didn't read fast enough and the data was overwritten
  silently — DMA never tells you, so track head/tail and check.
- Two peripherals on the same DMA request line/stream.

## Q: How do you know how many bytes arrived in a circular RX DMA?
Read the remaining-count register (`NDTR`/`CNDTR`) to compute the write index, compare with
your read index. Combine with a UART **IDLE-line interrupt** to get "message complete"
without knowing the length in advance.

## Q: Does DMA slow down the CPU?
Yes — bus arbitration. If DMA and CPU want the same SRAM bank or the same AHB matrix port,
one waits. Mitigate by placing DMA buffers in a different SRAM bank from hot code/data,
using bursts, and setting sensible channel priorities. On big systems this is memory
bandwidth contention, visible as jitter.

See also: [interrupts.md](interrupts.md), [../c/memory-management.md](../c/memory-management.md),
[../linux/device-drivers.md](../linux/device-drivers.md)
