# Modern C++ (11/14/17/20) — what interviewers probe

## Q: What is RAII?
Resource Acquisition Is Initialization: tie a resource's lifetime to an object's scope.
Constructor acquires, destructor releases — including on exception or early return.
Everything else in modern C++ follows from it.
```cpp
struct CriticalSection {                 // works on bare metal too
    uint32_t pm;
    CriticalSection() : pm(__get_PRIMASK()) { __disable_irq(); }
    ~CriticalSection() { __set_PRIMASK(pm); }
};
{ CriticalSection cs; shared++; }        // always restored
```
Same shape as `lock_guard`, `unique_ptr`, `ifstream`, a GPIO/clock enable, a `fd` wrapper.

## Q: Smart pointers — which and when?
| | Ownership | Cost |
|---|---|---|
| `unique_ptr<T>` | exclusive, movable not copyable | zero overhead (same as raw ptr) |
| `shared_ptr<T>` | shared, refcounted | atomic refcount + control block |
| `weak_ptr<T>` | non-owning observer | breaks `shared_ptr` cycles |
- `make_unique` / `make_shared` — exception safe, `make_shared` puts the control block
  and object in one allocation (but keeps memory alive as long as any `weak_ptr` lives).
- `unique_ptr<T, Deleter>` for C resources: `unique_ptr<FILE, decltype(&fclose)>`.
- Raw pointers are still fine as **non-owning** parameters. Passing `shared_ptr` by value
  everywhere is a common code-review smell.

## Q: Move semantics — explain to me
An rvalue reference `T&&` binds to temporaries. A move constructor steals the internals
(pointer, size) and leaves the source valid-but-unspecified, instead of deep-copying.
```cpp
Buf(Buf&& o) noexcept : p(o.p), n(o.n) { o.p = nullptr; o.n = 0; }
```
- `std::move` **does not move** — it's a cast to `T&&`, permission to move.
- `std::forward<T>` preserves value category in a template (perfect forwarding).
- Mark move ops `noexcept` or `std::vector` will copy instead of move when it reallocs.
- A named parameter of type `T&&` is an **lvalue** inside the function; you must `move` it.
- Copy elision / RVO: `return Buf(...)` doesn't copy or move at all (guaranteed in C++17).

## Q: lvalue / rvalue / xvalue?
lvalue = has an identity, you can take its address. prvalue = pure temporary.
xvalue = "expiring", the result of `std::move`. rvalue = prvalue ∪ xvalue.
`T&&` in a deduced template context is a **forwarding reference**, not an rvalue ref.

## Q: `const` vs `constexpr` vs `consteval` vs `constinit`
- `const` — read-only, may be runtime initialized.
- `constexpr` — *can* be evaluated at compile time (variable: is; function: may be).
- `consteval` (C++20) — must be compile time.
- `constinit` (C++20) — must be constant-initialized (kills the static-init-order fiasco).
In firmware, `constexpr` is how you compute lookup tables, CRC tables, and baud-rate
dividers with zero flash cost for the computation.

## Q: `auto`, `decltype`, structured bindings
```cpp
auto x = 1;                            // int, drops const/ref
const auto& r = v[0];                  // no copy
decltype(auto) f();                    // preserve exactly
for (auto& [key, val] : map) { }       // C++17
```

## Q: Lambdas
```cpp
auto add = [base](int x) mutable -> int { return base + x; };
[&]   // capture all by reference — dangling risk if it outlives the scope
[=]   // by value (copies), `this` capture is by pointer! use [*this] in C++17
```
A capture-less lambda converts to a plain function pointer — so it can be a C callback
or an ISR handler. `std::function` type-erases and may heap-allocate → often banned in
firmware; use a template parameter or `etl::delegate`/`function_ref` instead.

## Q: Templates
```cpp
template <typename T, size_t N> class RingBuffer { T buf[N]; };
template <class... A> void log(A&&... a);          // variadic
if constexpr (std::is_integral_v<T>) { }           // C++17 compile-time branch
template <class T> concept Sensor = requires(T t){ { t.read() } -> std::same_as<int>; };
```
- Specialization (full and, for classes, partial), SFINAE / `enable_if`, now `concepts`.
- Template code is generated per instantiation → **binary size**. Watch it on a 256 KB part;
  measure with `nm --size-sort`.
- Two-phase lookup: dependent names need `typename` / `template` disambiguators.

## Q: Exceptions in embedded — yes or no?
Usually `-fno-exceptions`: unwind tables cost flash, throw latency is unbounded, and
there's rarely a recovery path. Then error handling is return codes, `std::optional`,
`expected` (C++23) / `tl::expected`, or a fatal handler. Know that `new` throws by
default — use `new (std::nothrow)` or override `operator new`.

## Q: Rvalue-safety of the standard containers you'd use
`std::array` (no heap — the embedded default), `std::vector` (heap, but you can `reserve`
once at init), `std::string_view`/`std::span` (non-owning views, zero copy — great for
parsing frames), `std::bitset`, `std::optional`, `std::variant` (tagged union, no heap).
`std::map` = red-black tree, node per element; `unordered_map` = hash table + buckets.
Both allocate a lot; prefer flat/static containers (ETL library) in firmware.

## Q: Casts — the four and when
```cpp
static_cast<T>(x)       // related types, explicit conversions, up/downcast w/o check
dynamic_cast<T*>(p)     // checked downcast, needs RTTI, returns nullptr on failure
const_cast<T>(x)        // add/remove const — modifying a truly const object is UB
reinterpret_cast<T>(x)  // bit reinterpretation — MMIO, network buffers; you're on your own
```
Never C-style cast in C++: it silently picks whichever of the above compiles.

## Q: `std::thread`, `mutex`, `atomic`, and the memory model
```cpp
std::atomic<int> n{0};
n.fetch_add(1, std::memory_order_relaxed);         // counter, no ordering needed
flag.store(true, std::memory_order_release);       // publishes prior writes
if (flag.load(std::memory_order_acquire)) use();   // sees them
```
- `lock_guard` / `unique_lock` / `scoped_lock` (multiple mutexes, deadlock-free).
- `condition_variable` — always wait with a predicate (spurious wakeups).
- `std::atomic<T>::is_lock_free()` — on Cortex-M0 there's no LDREX/STREX, so 32-bit atomics
  fall back to a lock. Check before assuming.
- Data race = UB. Two threads, one writes, no synchronization → nothing is guaranteed.

## Q: What's the static initialization order fiasco?
Order of construction of non-local statics **across translation units** is unspecified.
Fix: Meyers singleton (function-local static, initialized on first use, thread-safe since
C++11) or `constinit`/plain PODs. On MCUs, remember global ctors run from
`__libc_init_array` *before* `main` — hardware may not be initialized yet.

## Q: `enum` vs `enum class`
`enum class` is scoped and not implicitly convertible to int → no accidental comparisons
between two unrelated enums. Specify the underlying type for ABI/register work:
`enum class Mode : uint8_t { Idle, Run };`

## Q: `nullptr` vs `NULL` vs `0`
`nullptr` has type `nullptr_t`, so `f(nullptr)` picks the pointer overload; `NULL` is `0`
and picks `int`. Always `nullptr` in C++.

See also: [oop.md](oop.md), [cpp-memory.md](cpp-memory.md)
