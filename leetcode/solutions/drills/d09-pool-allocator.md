# D09. Fixed-Block Pool Allocator

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Build an allocator that hands out fixed-size blocks from a static buffer in O(1) and takes them back in O(1),
in any order. Typical uses on an edge device: message/event objects between tasks, network packet buffers,
per-request inference contexts, DMA descriptors. No heap, no fragmentation, deterministic timing.

## Constraints / assumptions
- Block size, block count and alignment are compile-time parameters; storage lives inside the object
  (put the object in `.bss` or a specific SRAM section).
- The free list must cost no extra memory per block: store the link inside the free block itself.
- Misuse must be detectable: foreign pointers and interior pointers always; double free and
  write-after-free in a debug configuration.
- Single context (task). Sharing with an ISR needs a critical section - see follow-ups.

## Approach
- **Stride.** `stride = round_up(max(BlockSize, sizeof(void*)), Align)`. The `max` guarantees a free block can
  hold the link; rounding to `Align` keeps every block aligned because the storage base is `alignas(Align)`.
- **Intrusive free list.** A free block's first bytes are a `Node{next}` (placement-new'd, so the object lifetime
  is well defined). `allocate` pops the head, `deallocate` pushes. Both are 3-4 instructions.
- **LIFO reuse.** The most recently freed block is handed out next: it is likely still in cache / TCM line buffers.
- **Validation on free** is nearly free: range check + `(p - base) % stride == 0` catches frees of foreign
  pointers and interior pointers (freeing `&obj.member` instead of `&obj`). With a power-of-two stride the modulo
  is a mask.
- **Debug mode** (template flag, zero cost when off):
  - *Allocation bitmap* (N/8 bytes): a free of a block whose bit is clear is a double free. Without it a double
    free makes the list cyclic and two later `allocate` calls return the same block - silent corruption.
  - *Poison canary*: freed blocks are filled with `0xDD`; on reallocation the bytes past the link are checked.
    A mismatch means someone wrote through a dangling pointer. Cheap, catches the most common embedded bug.

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d09.cpp && ./a.out
#include <array>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <new>
#include <utility>

enum class FreeStatus : std::uint8_t { Ok, Null, NotOwned, Misaligned, DoubleFree };

// Fixed-block pool: NumBlocks blocks of BlockSize bytes, each aligned to Align.
// Free blocks hold the free-list link in their own first bytes (intrusive), so the only
// metadata is one head pointer (+ an optional bitmap in Debug builds).
template <std::size_t BlockSize, std::size_t NumBlocks,
          std::size_t Align = alignof(std::max_align_t), bool Debug = false>
class Pool {
    struct Node { Node* next; };
    static_assert(NumBlocks > 0);
    static_assert(Align >= alignof(Node) && (Align & (Align - 1)) == 0, "Align: power of two >= pointer");
    static constexpr std::size_t kRaw = BlockSize < sizeof(Node) ? sizeof(Node) : BlockSize;
    static constexpr std::uint8_t kPoison = 0xDD;

public:
    static constexpr std::size_t kStride = (kRaw + Align - 1) & ~(Align - 1);  // every block aligned

    Pool() noexcept { reset(); }
    Pool(const Pool&) = delete;             // free list points into *this* object's storage
    Pool& operator=(const Pool&) = delete;

    void reset() noexcept {                 // O(N) once at boot; ascending order for locality
        head_ = nullptr;
        if constexpr (Debug) std::memset(storage_, kPoison, sizeof(storage_));
        for (std::size_t i = NumBlocks; i-- > 0;) push(block(i));
        used_bits_.fill(0);
        free_count_ = NumBlocks;
    }

    [[nodiscard]] void* allocate() noexcept {           // O(1)
        if (!head_) return nullptr;                     // exhausted: caller decides policy
        Node* n = head_;
        head_ = n->next;
        --free_count_;
        if constexpr (Debug) {
            const std::size_t i = index_of(n);
            assert(!test(i));
            set(i, true);
            auto* p = reinterpret_cast<unsigned char*>(n);
            for (std::size_t k = sizeof(Node); k < kStride; ++k)
                if (p[k] != kPoison) { ++uaf_writes_; break; }   // someone wrote after free
        }
        return n;
    }

    FreeStatus deallocate(void* p) noexcept {           // O(1)
        if (!p) return FreeStatus::Null;
        auto a = reinterpret_cast<std::uintptr_t>(p), b = reinterpret_cast<std::uintptr_t>(storage_);
        if (a < b || a >= b + sizeof(storage_)) return FreeStatus::NotOwned;
        if ((a - b) % kStride != 0) return FreeStatus::Misaligned;   // interior pointer
        if constexpr (Debug) {
            const std::size_t i = (a - b) / kStride;
            if (!test(i)) return FreeStatus::DoubleFree;
            set(i, false);
            std::memset(p, kPoison, kStride);                        // poison, then link
        }
        push(static_cast<unsigned char*>(p));
        ++free_count_;
        return FreeStatus::Ok;
    }

    // Typed helpers: construct in a block / destroy and return it.
    template <typename T, typename... Args>
    [[nodiscard]] T* create(Args&&... args) {
        static_assert(sizeof(T) <= BlockSize && alignof(T) <= Align);
        void* p = allocate();
        return p ? ::new (p) T(std::forward<Args>(args)...) : nullptr;
    }
    template <typename T>
    FreeStatus destroy(T* obj) noexcept {
        if (!obj) return FreeStatus::Null;
        obj->~T();
        return deallocate(obj);
    }

    std::size_t free_count() const noexcept { return free_count_; }
    std::size_t uaf_writes() const noexcept { return uaf_writes_; }
    bool owns(const void* p) const noexcept {
        auto a = reinterpret_cast<std::uintptr_t>(p), b = reinterpret_cast<std::uintptr_t>(storage_);
        return a >= b && a < b + sizeof(storage_) && (a - b) % kStride == 0;
    }

private:
    unsigned char* block(std::size_t i) noexcept { return storage_ + i * kStride; }
    std::size_t index_of(const void* p) const noexcept {
        return static_cast<std::size_t>(static_cast<const unsigned char*>(p) - storage_) / kStride;
    }
    void push(unsigned char* p) noexcept { head_ = ::new (p) Node{head_}; }  // link lives in the block
    bool test(std::size_t i) const noexcept { return used_bits_[i / 32] >> (i % 32) & 1u; }
    void set(std::size_t i, bool v) noexcept {
        if (v) used_bits_[i / 32] |= 1u << (i % 32); else used_bits_[i / 32] &= ~(1u << (i % 32));
    }

    alignas(Align) unsigned char storage_[kStride * NumBlocks];
    Node* head_ = nullptr;
    std::size_t free_count_ = 0;
    std::size_t uaf_writes_ = 0;
    // Bitmap costs N/8 bytes; sized 1 word in release builds so it vanishes into noise.
    std::array<std::uint32_t, Debug ? (NumBlocks + 31) / 32 : 1> used_bits_{};
};

// ---------------------------------------------------------------- tests
struct alignas(16) Msg { std::uint32_t id; float payload[3]; };

int main() {
    {   // basic: exhaust, alignment, uniqueness, LIFO reuse
        Pool<24, 8, 16> pool;
        static_assert(decltype(pool)::kStride == 32);
        void* ptrs[8];
        for (auto& p : ptrs) {
            p = pool.allocate();
            assert(p && reinterpret_cast<std::uintptr_t>(p) % 16 == 0 && pool.owns(p));
        }
        for (int i = 0; i < 8; ++i)
            for (int j = i + 1; j < 8; ++j) assert(ptrs[i] != ptrs[j]);
        assert(pool.allocate() == nullptr && pool.free_count() == 0);
        assert(pool.deallocate(ptrs[3]) == FreeStatus::Ok);
        assert(pool.allocate() == ptrs[3]);                        // LIFO: hot block reused
        for (auto p : ptrs) assert(pool.deallocate(p) == FreeStatus::Ok);
        assert(pool.free_count() == 8);
    }
    {   // tiny blocks are padded up to hold the link
        Pool<1, 4, alignof(void*)> tiny;
        static_assert(decltype(tiny)::kStride == sizeof(void*));
        assert(tiny.allocate() && tiny.allocate() && tiny.allocate() && tiny.allocate());
        assert(!tiny.allocate());
    }
    {   // misuse detection (release build still catches foreign / interior pointers)
        Pool<32, 4> pool;
        int local = 0;
        auto* p = static_cast<unsigned char*>(pool.allocate());
        assert(pool.deallocate(nullptr) == FreeStatus::Null);
        assert(pool.deallocate(&local) == FreeStatus::NotOwned);
        assert(pool.deallocate(p + 4) == FreeStatus::Misaligned);
        assert(pool.deallocate(p) == FreeStatus::Ok);
    }
    {   // debug: double free + write-after-free via poison canary
        Pool<32, 4, alignof(std::max_align_t), true> dbg;
        void* a = dbg.allocate();
        assert(dbg.deallocate(a) == FreeStatus::Ok);
        assert(dbg.deallocate(a) == FreeStatus::DoubleFree);     // list not corrupted
        assert(dbg.free_count() == 4);
        static_cast<unsigned char*>(a)[20] = 0x42;               // write after free
        void* b = dbg.allocate();                                // gets `a` back (LIFO)
        assert(b == a && dbg.uaf_writes() == 1);
        void* c = dbg.allocate();
        assert(c != a && dbg.uaf_writes() == 1);                 // clean block: no report
    }
    {   // typed create/destroy, randomized churn keeps the invariants
        Pool<sizeof(Msg), 64, alignof(Msg), true> pool;
        Msg* live[64] = {};
        std::uint32_t seed = 12345, n = 0;
        for (int step = 0; step < 100000; ++step) {
            seed = seed * 1664525u + 1013904223u;
            std::size_t slot = (seed >> 8) % 64;
            if (live[slot]) {
                assert(live[slot]->id == slot);
                assert(pool.destroy(live[slot]) == FreeStatus::Ok);
                live[slot] = nullptr; --n;
            } else {
                live[slot] = pool.create<Msg>(Msg{static_cast<std::uint32_t>(slot), {1, 2, 3}});
                assert(live[slot]); ++n;
            }
            assert(pool.free_count() == 64 - n);
        }
        assert(pool.uaf_writes() == 0);
    }
    std::puts("ok");
}
```

## Complexity & bytes moved
- `allocate` / `deallocate`: O(1), one load + one store of the link (plus O(stride) memset/check in Debug).
- `reset`: O(N) once at boot.
- Memory: `N * stride` + 1 pointer + 2 counters (+ `ceil(N/32)*4` bytes bitmap in Debug). Internal waste per
  block = `stride - BlockSize` (e.g. 24 B objects at 16 B alignment waste 8 B each - pick block sizes accordingly).

## Pool vs arena vs malloc

| Property | Pool (this) | Arena ([D06](./d06-arena-allocator.md)) | `malloc` / `new` |
|---|---|---|---|
| Sizes served | one fixed size | any | any |
| Free individual objects | yes, any order, O(1) | no - reset all at once (or LIFO markers) | yes |
| Alloc time | O(1), constant | O(1), a pointer bump | varies; search + split, can be O(n) or take a lock |
| External fragmentation | none (all blocks interchangeable) | none within a reset cycle | yes - long-running devices can fail with plenty of total free RAM |
| Internal waste | `stride - size` per block | alignment padding only | header (8-16 B) + size-class rounding |
| Metadata | 1 pointer (intrusive list) | 1 offset | per-block headers + global structures |
| Determinism / WCET | bounded, analysable | bounded, analysable | generally not certifiable (MISRA / DO-178 / ISO 26262 forbid heap after init) |
| Failure mode | returns `nullptr` when the class is exhausted | returns `nullptr` when the arena is full | `nullptr` / `bad_alloc` / heap corruption hard to trace |
| Best for | many same-size objects with independent lifetimes | per-inference scratch, tensors with phase lifetimes | host tools, init-time setup |

A common production pattern combines them: an arena (or a [tensor planner](./d10-tensor-memory-planner.md)) for
the model's activations, a few pools with size classes (32 / 128 / 512 B) for runtime messages, and heap use only
during init (then locked).

## Pitfalls
- Block smaller than a pointer: the link overwrites the neighbour. The `max(BlockSize, sizeof(Node))` fixes it.
- Storage not aligned: `alignas(Align)` on the array, and the stride must be a multiple of `Align`, otherwise
  block 1 is misaligned even if block 0 is fine (a hard fault for `LDRD`/`VLDR` on Cortex-M).
- Copying the pool: the list contains absolute pointers into the original storage. Copy/assign are deleted.
- Forgetting to run the destructor before returning the block (the typed `destroy` does both).
- A pointer from pool A freed into pool B: `owns()` / `NotOwned` catches it, a raw `free` would not.
- Poisoning in release: costs O(stride) per free; keep it behind the Debug flag.

## Interview angle / follow-ups
- *ISR + task sharing the pool?* Wrap push/pop in a PRIMASK critical section (a few cycles, bounded). A lock-free
  Treiber stack with CAS (`LDREX/STREX`) works but has the ABA problem: pop reads `head=A, next=B`, gets
  preempted, A is popped and pushed back with a different `next`, CAS succeeds with stale `B`. Fix with a tagged
  pointer (index + generation counter in one 32/64-bit word). On one core the critical section is simpler and faster.
- *Multiple sizes?* Array of pools by size class (like slab allocators); choose the class by `bit_ceil(size)`.
  Track high-water marks per class during testing to size them.
- *Why not `std::pmr`?* You can: wrap the pool in a `std::pmr::memory_resource` so containers use it. On MCUs
  the vtable + exceptions setup is often not worth it; a typed `create/destroy` is enough.
- *How do you size N?* Worst-case in-flight objects from the design (queue depths, max concurrent requests), then
  confirm with the high-water mark (`N - min(free_count)`) in stress tests, plus a margin.
- *Handles instead of pointers?* Return a 16-bit index + generation: smaller, survives relocation, and stale
  handles are detectable (generation mismatch) - common in game engines and RTOS object tables.
