# OOP in C++ (interview core)

## The four pillars — and the answer they want
- **Encapsulation** — bundle data + behaviour, hide the representation behind an interface.
  In embedded terms: the driver owns the register writes, callers don't.
- **Abstraction** — expose *what*, hide *how*. Pure virtual interface / opaque handle.
- **Inheritance** — reuse and, more importantly, subtyping ("is-a").
- **Polymorphism** — one interface, many implementations. Compile-time (overloading,
  templates) and run-time (virtual functions).

## Q: How are virtual functions implemented?
Each polymorphic class has a **vtable**: an array of function pointers, one per virtual
function, stored in `.rodata`. Each object of that class gets a hidden **vptr** as its
first member, set by the constructor to point at its class's vtable.
`p->foo()` compiles to: load vptr → load slot N → indirect call.

Costs: +1 pointer per object (4/8 bytes), one extra indirection per call, no inlining,
i-cache/branch-predictor pressure. That's why MISRA/AUTOSAR profiles restrict them and
why some firmware teams ban dynamic polymorphism entirely.

```cpp
struct Base { virtual void f(); int x; };   // sizeof == 16 (vptr + int + pad) on 64-bit
struct Plain{ void f(); int x; };           // sizeof == 4
```

## Q: Why must a base class destructor be virtual?
```cpp
Base *p = new Derived;
delete p;   // Base dtor non-virtual -> UB, Derived's dtor never runs -> leak
```
Rule: **polymorphic base → public virtual dtor, or protected non-virtual dtor**
(the latter says "don't delete through this pointer").

## Q: Can a constructor be virtual? Why not?
No. The vptr is set *by* the constructor; to dispatch virtually you'd need the object to
already exist. Workaround = virtual `clone()` / factory method.
Corollary: **calling a virtual function from a constructor or destructor** dispatches to
the *current* class's version, not the derived override. Classic trap.

## Q: Virtual function vs pure virtual vs abstract class vs interface
```cpp
class Sensor {                       // abstract: cannot instantiate
public:
    virtual ~Sensor() = default;
    virtual int  read() = 0;         // pure virtual
    virtual void calibrate() { }     // virtual with default impl
};
```
Interface = all pure virtual, no state. A pure virtual **can** have a body
(`void Sensor::calibrate() = 0 { ... }` style, called explicitly) — trick question.

## Q: Overloading vs overriding vs hiding
- **Overloading** — same name, different parameters, same scope. Resolved at compile time.
- **Overriding** — derived redefines a *virtual* with the same signature. Runtime.
- **Hiding** — derived declares *any* member with that name → all base overloads become
  invisible. Fix with `using Base::f;`.
Use `override` and `final` (C++11) so a signature typo is a compile error instead of a
silent new function.

## Q: Static vs dynamic polymorphism
```cpp
// dynamic: vtable, runtime cost, binary-size friendly
void poll(Sensor &s) { s.read(); }

// static: CRTP, zero runtime cost, code bloat per type
template <class D> struct SensorBase { int read() { return static_cast<D*>(this)->read_impl(); } };
struct Temp : SensorBase<Temp> { int read_impl(); };
```
Embedded rule of thumb: many types × little code → templates; few types × lots of code →
virtual.

## Q: Multiple inheritance & the diamond problem
```cpp
struct A { int x; };
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {};      // one A thanks to `virtual`; without it, D::x is ambiguous
```
Virtual inheritance adds a vbase pointer/offset and makes layout non-trivial.
Prefer: one concrete base + several pure-virtual interfaces (the Java model).

## Q: Access specifiers and inheritance types
| Member \ Inherit | public | protected | private |
|---|---|---|---|
| public | public | protected | private |
| protected | protected | protected | private |
| private | inaccessible | inaccessible | inaccessible |
`public` = "is-a". `private`/`protected` inheritance = "implemented-in-terms-of" —
usually composition is the better answer.

## Q: Composition vs inheritance
Prefer composition. Inheritance couples you to the base's implementation and breaks
encapsulation; it's justified when you genuinely need substitutability (LSP) or you must
override virtuals. "Is-a" vs "has-a".

## Q: What are the special member functions? Rule of 0/3/5
```cpp
class T {
    T();                        // default ctor
    ~T();                       // dtor
    T(const T&);                // copy ctor
    T& operator=(const T&);     // copy assign
    T(T&&) noexcept;            // move ctor      (C++11)
    T& operator=(T&&) noexcept; // move assign
};
```
- **Rule of 3** — if you write one of dtor/copy-ctor/copy-assign, you probably need all 3.
- **Rule of 5** — add the two moves.
- **Rule of 0** — best: own resources via RAII members (`unique_ptr`, `vector`) and write
  *none* of them.
Declaring a destructor suppresses the implicit moves (silent perf regression).

## Q: Write a copy-assignment operator correctly
```cpp
Buf& Buf::operator=(const Buf& o) {
    if (this == &o) return *this;            // self-assignment
    char *tmp = new char[o.n];               // allocate BEFORE releasing (exception safety)
    std::memcpy(tmp, o.p, o.n);
    delete[] p; p = tmp; n = o.n;
    return *this;                            // return ref for chaining
}
// better: copy-and-swap
Buf& operator=(Buf o) noexcept { swap(*this, o); return *this; }
```

## Q: Shallow vs deep copy
Default copy is member-wise (shallow) — two objects owning one pointer → double free.
Either deep-copy, or make ownership explicit with `unique_ptr` (non-copyable) /
`shared_ptr` (ref-counted).

## Q: `static` members
One instance shared by all objects; must be *defined* outside the class (or `inline`
C++17). Static member functions have no `this`, so they can be used as C callbacks:
```cpp
class Driver {
    static void isr_trampoline(void *ctx) { static_cast<Driver*>(ctx)->on_irq(); }
    void on_irq();
};
```
That trampoline is *the* standard answer for "how do you hook a C ISR to a C++ object".

## Q: `const` member functions, `mutable`, overloading on const
```cpp
int  get() const;         // promises not to modify observable state; this is `const T*`
mutable std::mutex m_;    // modifiable even in a const method
const T& at(size_t) const;
      T& at(size_t);      // overload set on constness
```

## Q: What does `explicit` do?
Blocks implicit one-argument conversions: `void f(Buf); f(10);` compiles without it.
Default to `explicit` on single-arg constructors.

## Q: `friend`
Grants access to privates. Not inherited, not transitive, not symmetric. Legit uses:
`operator<<`, tightly-coupled pair of classes, test access. Overuse = broken encapsulation.

## Q: Virtual vs non-virtual dispatch with default arguments
Default arguments are bound **statically** (by the pointer's declared type), the function
body dynamically. So overriding a default argument gives you a Frankenstein call —
never redeclare defaults in an override.

## Q: SOLID (asked in senior interviews)
- **S**ingle responsibility — one reason to change.
- **O**pen/closed — extend without modifying.
- **L**iskov substitution — a derived must be usable wherever the base is (no
  "throw NotImplemented" overrides).
- **I**nterface segregation — many small interfaces beat one fat one.
- **D**ependency inversion — depend on abstractions; inject the HAL so you can unit test
  with a fake I2C bus instead of hardware.

## Q: Design patterns you'll actually be asked about in embedded
- **Singleton** — the one hardware instance. Beware init order and testability;
  Meyers singleton (`static T inst;` inside a function) is thread-safe since C++11.
- **Observer** — event/callback dispatch.
- **State machine** — states as objects or as a table; table-driven usually wins in firmware.
- **Factory** — create the right driver from a device-tree/ID.
- **Adapter / Facade** — wrap a vendor HAL.
- **RAII / scope guard** — critical sections, mutex locks, peripheral clock enable.

## Q: C vs C++ for embedded — what does C++ cost?
Costs: exceptions and RTTI (usually disabled with `-fno-exceptions -fno-rtti`),
vtables, template code bloat, static-init order fiasco, `operator new`.
Free wins: `constexpr`, strong typing, RAII, namespaces, templates, `enum class`,
references. Most firmware shops use "embedded C++": no exceptions, no RTTI, no heap
after init, no multiple inheritance except pure interfaces.

See also: [cpp-modern.md](cpp-modern.md), [cpp-memory.md](cpp-memory.md)
