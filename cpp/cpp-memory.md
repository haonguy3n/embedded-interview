# C++ Memory, Objects & ABI

## Q: `new/delete` vs `malloc/free`
| | `new` | `malloc` |
|---|---|---|
| Runs ctor/dtor | yes | no |
| Returns | typed pointer | `void*` |
| On failure | throws `bad_alloc` | returns NULL |
| Overridable | yes (`operator new`) | via linker tricks |
| Sizing | computed by compiler | you pass bytes |
Never mix: `new[]` ↔ `delete[]`, `new` ↔ `delete`, `malloc` ↔ `free`. `delete` on a
`new[]` array = UB (the array cookie holding the count is skipped).

## Q: Placement new — what and why?
```cpp
alignas(Driver) static uint8_t storage[sizeof(Driver)];
Driver *d = new (storage) Driver(args);   // construct in existing memory, no allocation
d->~Driver();                             // must call dtor explicitly
```
This is how you get C++ objects with **zero heap** — the standard firmware trick, and how
`std::vector` separates allocation from construction.

## Q: Overriding `operator new` for embedded
```cpp
void* operator new(size_t n) { return pool_alloc(n); }
void  operator delete(void *p) noexcept { pool_free(p); }
void  operator delete(void *p, size_t) noexcept { pool_free(p); }  // sized, C++14
```
Or ban it entirely: declare them and don't define them → link error if anyone allocates.

## Q: Object layout — what does a class actually cost?
- Non-virtual, no bases: members in declaration order, C-struct padding rules.
- One vptr per object for the first polymorphic class in the hierarchy.
- Empty class: `sizeof == 1` (distinct addresses). Empty **base**: usually 0 via EBO,
  or `[[no_unique_address]]` in C++20.
- Virtual inheritance adds offsets/pointers, non-trivial layout.
- Inspect it: `g++ -fdump-lang-class` or `clang -Xclang -fdump-record-layouts`.

## Q: What is a POD / trivial / standard-layout type?
- **Trivially copyable** → `memcpy` is legal on it, safe to DMA, safe in a union.
- **Standard layout** → C-compatible layout, `offsetof` works, safe across an ABI boundary.
- **POD** = both. Check with `std::is_trivially_copyable_v<T>`, `is_standard_layout_v<T>`.
Anything with a vptr is neither → **never `memcpy` a polymorphic object**.

## Q: Name mangling and `extern "C"`
C++ encodes types into symbol names to support overloading (`_Z3fooi`). `extern "C"`
disables it so C code can link (also required for ISR vector entries defined in C++ and
referenced from an assembly vector table). `c++filt` demangles.

## Q: Why do I get "undefined reference to vtable for X"?
You declared a virtual function and never defined it. The vtable is emitted in the TU
that defines the **first non-inline virtual** ("key function"). Fix: define it, or
`= default` the destructor out of line.

## Q: Memory leaks in C++ — how do they still happen with smart pointers?
- `shared_ptr` **cycles** (parent↔child) → use `weak_ptr` for the back-reference.
- Raw `new` in an argument list with an exception between.
- Capturing `this` in a lambda stored on an object that outlives you.
- A `unique_ptr` with a custom deleter that doesn't actually free.
Tools: ASan/LSan, valgrind, `-fsanitize=address`.

## Q: Dangling references — the common ones
```cpp
std::string_view sv = std::string("temp");   // dangles immediately
const auto& r = f().member;                  // lifetime extension does NOT apply here
auto lam = [&x]{ return x; };                // x dies, lambda escapes
```
Lifetime extension works only for binding a **temporary directly** to a const ref/rvalue ref.

## Q: `std::vector` growth and iterator invalidation
Growth is geometric (×1.5 or ×2) → amortized O(1) `push_back`, but any reallocation
invalidates **all** iterators, pointers, and references. `erase` invalidates from that
point on. `reserve()` up front in firmware so you allocate exactly once at init.
`deque`/`list`/`map` have different rules — know that `list`/`map` only invalidate the
erased element.

## Q: Alignment in C++
`alignof(T)`, `alignas(64)`, `std::aligned_storage` (deprecated C++23 → use
`alignas(T) std::byte[sizeof(T)]`), `std::align`. Needed for DMA buffers, cache-line
padding to avoid false sharing, and SIMD.

## Q: False sharing
Two threads writing different variables that share a 64-byte cache line ping-pong the
line between cores. Fix: pad/align to `std::hardware_destructive_interference_size`.

## Q: `volatile` in C++ — is it useful for threads?
No. It gives no atomicity and no cross-thread ordering. Use `std::atomic`. `volatile`
remains correct for **MMIO** and for `sig_atomic_t`-style ISR flags on a single core.
C++20 deprecated compound `volatile` operations (`v++`) for exactly this confusion.

## Q: Stack usage of C++ features on an MCU
Exceptions (unwind), RTTI (`typeid`), `std::function` (may heap-allocate), iostreams
(huge — `printf` alternatives like `printf`-lite or `fmt` compiled out are preferred).
`-fno-exceptions -fno-rtti -fno-threadsafe-statics -ffunction-sections -Wl,--gc-sections`
is the standard firmware flag set.

See also: [oop.md](oop.md), [cpp-modern.md](cpp-modern.md),
[../c/memory-management.md](../c/memory-management.md)
