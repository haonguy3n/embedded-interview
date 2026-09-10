# D06. Arena (bump) allocator with mark / rewind

**Type:** Custom drill (no LeetCode equivalent) · **Pattern:** Linear allocation / static memory planning

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Write an arena allocator for an inference runtime: `alloc(n, align = 16)` bumps an offset in a fixed buffer and
returns `nullptr` when it does not fit; `reset()` frees everything at once; `mark()` / `rewind(m)` release a LIFO
scope of scratch allocations (per-layer temporaries). No `malloc`, no exceptions. Example: in a 1 KiB arena,
`alloc(1)` then `alloc(1)` return `base` and `base + 16`.

## Constraints / assumptions
- Alignment is a power of two (default 16 for SIMD loads; 64 for cache lines/DMA); invalid alignment -> `nullptr`.
- Must not overflow for absurd sizes (`n` near `SIZE_MAX`) - a wrapped bounds check hands out memory you do
  not own.
- Individual frees are not supported; objects placed in the arena must be trivially destructible (or destroyed
  by the caller) because the arena never runs destructors.

## Approach
- **Align the address, not the offset.** `pad = (align - (addr & (align-1))) & (align-1)`, where
  `addr = base + off`. If the buffer is only 4-aligned, aligning the offset gives a misaligned pointer.
- **Overflow-safe bounds check.** Never compute `off + pad + n` (can wrap). Check
  `pad > cap - off || n > cap - off - pad` - every subtraction is known non-negative.
- **Failure is atomic:** on `nullptr` the offset is unchanged.
- **mark / rewind:** a mark is just the current offset; rewinding to it frees everything allocated after it.
  `ScratchScope` does this in its destructor (RAII), so an early `return` inside a layer cannot leak scratch.
- **high_water():** peak offset - run the model once on the host and size the arena from it.

**Review fix - the shared-pool bug.** The guide's sketch declared the pool as
`alignas(16) static inline uint8_t pool[64*1024];` inside `class Arena`. A `static` data member exists once per
*class*, not per object: every `Arena` instance bumps its own offset through the **same** 64 KiB, so two arenas
(e.g. model A and model B, or persistent vs scratch) silently hand out overlapping memory - corruption that only
shows up when both are live. It also fixes the size for every user at compile time. Fixes, in order of
preference for embedded:
1. **Caller-provided buffer** (`Arena(void* buf, size_t cap)`, as above) - the application decides placement:
   a linker section in fast SRAM/TCM, a DMA-capable region, or an external PSRAM buffer. This is what TFLite Micro
   does (`MicroInterpreter(model, resolver, tensor_arena, arena_size)`).
2. **Per-instance member pool** (`StaticArena<Bytes>`): the array is a non-static member, so each instance owns
   distinct storage; make instances `static` / global so 64 KiB does not land on the stack.
3. A template parameter tag (`template <class Tag, size_t Bytes>`) if you really want one static pool per *kind*
   of arena - explicit, and still distinct per tag.

## Code
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <new>
#include <type_traits>

// Bump allocator over a caller-provided buffer. Not thread-safe; no per-allocation free.
class Arena {
public:
    Arena(void* buf, std::size_t cap) noexcept : base_(static_cast<std::byte*>(buf)), cap_(cap) {}
    Arena(const Arena&) = delete;                  // copies would hand out the same bytes twice
    Arena& operator=(const Arena&) = delete;

    // Returns nullptr on OOM or bad alignment; never throws, never calls malloc.
    void* alloc(std::size_t n, std::size_t align = 16) noexcept {
        if (align == 0 || (align & (align - 1)) != 0) return nullptr;   // must be a power of two
        // Align the *address*, not the offset: the buffer itself may be less aligned than `align`.
        std::uintptr_t cur = reinterpret_cast<std::uintptr_t>(base_) + off_;
        std::size_t pad = (align - (cur & (align - 1))) & (align - 1);
        // Overflow-safe: compare against remaining space instead of computing off_ + pad + n.
        if (pad > cap_ - off_ || n > cap_ - off_ - pad) return nullptr;
        void* p = base_ + off_ + pad;
        off_ += pad + n;
        if (off_ > peak_) peak_ = off_;
        return p;
    }

    // Typed helper: checks count * sizeof(T) for overflow, starts the objects' lifetime.
    template <class T> T* alloc_array(std::size_t count) noexcept {
        static_assert(std::is_trivially_destructible_v<T>, "arena never runs destructors");
        if (count > SIZE_MAX / sizeof(T)) return nullptr;
        void* p = alloc(count * sizeof(T), alignof(T) > 16 ? alignof(T) : 16);
        if (!p) return nullptr;
        T* t = static_cast<T*>(p);
        for (std::size_t i = 0; i < count; ++i) ::new (t + i) T;   // default-init: no-op for scalars
        return t;
    }

    void reset() noexcept { off_ = 0; }
    std::size_t mark() const noexcept { return off_; }
    void rewind(std::size_t m) noexcept { assert(m <= off_); off_ = m; }

    std::size_t used() const noexcept { return off_; }
    std::size_t capacity() const noexcept { return cap_; }
    std::size_t high_water() const noexcept { return peak_; }   // size your arena from this

private:
    std::byte* base_;
    std::size_t cap_;
    std::size_t off_ = 0;
    std::size_t peak_ = 0;
};

// RAII scratch scope: everything allocated inside is released at scope exit (LIFO only).
class ScratchScope {
public:
    explicit ScratchScope(Arena& a) noexcept : a_(a), m_(a.mark()) {}
    ~ScratchScope() { a_.rewind(m_); }
    ScratchScope(const ScratchScope&) = delete;
    ScratchScope& operator=(const ScratchScope&) = delete;
private:
    Arena& a_;
    std::size_t m_;
};

// Arena that owns its pool: the pool is a per-instance member, so two instances never share memory.
template <std::size_t Bytes>
class StaticArena {
public:
    Arena& get() noexcept { return arena_; }
private:
    alignas(64) std::byte pool_[Bytes];    // declared before arena_, so it exists when arena_ is built
    Arena arena_{pool_, Bytes};
};

// ---------------------------------------------------------------- tests
static bool aligned(const void* p, std::size_t a) { return reinterpret_cast<std::uintptr_t>(p) % a == 0; }

int main() {
    alignas(64) static std::byte buf[1024];
    Arena a(buf, sizeof buf);

    void* p1 = a.alloc(1);
    void* p2 = a.alloc(1);
    assert(p1 == buf && aligned(p2, 16) && static_cast<std::byte*>(p2) == buf + 16);
    void* p3 = a.alloc(10, 64);
    assert(aligned(p3, 64) && static_cast<std::byte*>(p3) == buf + 64);
    assert(a.alloc(8, 3) == nullptr && a.alloc(8, 0) == nullptr);   // bad alignment
    assert(a.alloc(SIZE_MAX) == nullptr);                           // no wraparound
    assert(a.alloc(SIZE_MAX - 5, 1) == nullptr);
    assert(a.alloc_array<int>(SIZE_MAX / 2) == nullptr);            // count * size overflow
    std::size_t before = a.used();
    assert(a.alloc(2000) == nullptr && a.used() == before);         // failed alloc changes nothing

    // Exact fit, then OOM.
    a.reset();
    assert(a.alloc(1024) == buf && a.alloc(1, 1) == nullptr);
    a.reset();
    assert(a.alloc(0) == buf && a.alloc(1) == buf);                // n == 0: valid but not unique

    // Misaligned base: alignment is applied to the address.
    Arena m(buf + 3, 100);
    void* q = m.alloc(4, 16);
    assert(aligned(q, 16) && static_cast<std::byte*>(q) == buf + 16);
    assert(m.alloc(100) == nullptr);

    // mark / rewind and scoped scratch.
    a.reset();
    float* weights = a.alloc_array<float>(16);                      // persistent
    assert(weights && aligned(weights, 16));
    std::size_t persistent = a.used();
    {
        ScratchScope s(a);
        int* tmp = a.alloc_array<int>(100);
        assert(tmp && a.used() > persistent);
        tmp[99] = 1;
    }
    assert(a.used() == persistent && a.high_water() >= persistent + 400);

    // Two StaticArenas: distinct pools (the static-inline-pool bug would make these alias).
    static StaticArena<256> s1, s2;
    void* x = s1.get().alloc(16);
    void* y = s2.get().alloc(16);
    assert(x && y && x != y);
    assert(s1.get().alloc(241) == nullptr && s2.get().alloc(240) != nullptr);
    std::puts("ok");
}
```
Build: `g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d06.cpp` - alignment (incl. misaligned
base), exact fit, OOM, `SIZE_MAX` sizes, `count * sizeof(T)` overflow, bad alignment, scoped rewind, and two
`StaticArena`s returning distinct memory.

## Complexity & bytes moved
O(1) alloc: an AND, a couple of compares, an add. Zero per-allocation header, zero fragmentation within a
scope; waste is only alignment padding (< `align` per call). `reset`/`rewind` are one store - freeing a whole
layer's scratch costs nothing.

## Pitfalls
- `static` pool member shared across instances (above). Copying an `Arena` object has the same effect - copies
  are deleted.
- Bounds check written as `off + n <= cap` wraps for huge `n`; `count * sizeof(T)` also wraps - check both.
- Aligning the offset instead of the pointer when the backing buffer is less aligned than requested.
- Rewinding to a mark taken *after* a `reset()` or out of LIFO order: dangling pointers. Assert in debug.
- Placing non-trivially-destructible objects (e.g. `std::vector`) in the arena: destructors never run, their
  own heap memory leaks.
- `alloc(0)` returns a valid pointer that may equal the next allocation - do not use pointers as identities.
- A big pool as a local variable in `main` or a task: stack overflow on an MCU. Make it static/global and
  place it with a linker section.

## Interview angle / follow-ups
- *What happens when alloc fails?* It returns `nullptr` and changes nothing; the caller must check. In an
  inference runtime all allocation happens at **init** (tensor planning in `AllocateTensors()`), so failure is
  a deterministic startup error ("arena too small, need N bytes" - report `high_water()` or the requested
  size), never a mid-inference surprise. No silent fallback to `malloc` in a real-time path; in debug builds
  `assert`/trap so it is caught on the bench. The fix is a bigger arena, a better memory plan (reuse
  activation buffers whose lifetimes do not overlap), or splitting persistent vs scratch arenas.
- *Why not malloc?* Non-deterministic time, fragmentation over long uptimes, per-block headers, often not
  certified; many MCU projects link without a heap at all.
- *Two-ended arena?* TFLM allocates persistent data from the tail and per-inference scratch from the head of the
  same buffer - one region, two bump pointers growing toward each other.
- *Thread safety?* Per-thread arenas, or `std::atomic<size_t>` offset with `fetch_add` (then alignment needs a
  CAS loop).
- *How do you pick the size?* Offline memory planner (greedy by tensor size over lifetime intervals) gives the
  exact peak; add a margin and verify with `high_water()` on target.
