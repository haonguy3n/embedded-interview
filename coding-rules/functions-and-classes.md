# When to write a function, a class, or an interface

Two developers ship the same feature. One writes 40 lines someone reads in a minute; the
other writes 400 that need a meeting. The difference is not talent, it is a handful of
decisions made at the right moment.

Every example here is from one of two real embedded C++ trees:

| Short name | Path | Character |
|---|---|---|
| **sentinel** | `~/Projects/embedded-base` | small, strict, errors-as-values, ~290 files |
| **firmware-base** | `~/Projects/firmware-base` | large, exceptions, ~9000 files, decades of history |

They disagree on big things. That is the point — where two serious teams disagree is where
you learn that a rule has a *reason* behind it, not just a preference.

---

## 1. When do I extract a function?

Extract when **one of these is true**, not when the function "feels long":

### a) You wrote it twice

The strongest signal, and the only one you can prove. `sentinel`'s `docs/coding-rules.md`
rule 7 records two real duplications that caused bugs:

> `V4L2CaptureDevice` contained a hand-written "keep the best N" selector with a fixed
> capacity of 6. `CandidateSelector` next to it already did the same job — and the
> hand-written copy invented a quality score when it was empty.

Two copies is not a style problem. The second copy **drifted** and grew a bug the first one
did not have. That is what duplication actually costs: not extra lines, but divergence.

Rule: **when you find the second copy, extract. Never write the third.**

### b) The block needs a name to be understood

If you are about to write a comment saying *what* the next ten lines do, those ten lines
are a function and the comment is its name.

```cpp
// bad: comment as a substitute for a name
// work out which UDC to bind, preferring the one the profile named
...15 lines...

// good: the name is the comment
expected::Expected<std::string> ResolveUdc(const FunctionFsSetup &setup);
```

`FunctionFsGadgetSetup.cpp:150` is that function. The call site now reads as prose.

### c) The block has a different reason to change

`FunctionFsDescriptors.cpp` builds a USB descriptor byte block. It touches no file
descriptor, opens nothing, and calls no syscall. `FunctionFsUsbGadget.cpp` does all the I/O.

They were split because they change for different reasons — one changes when the USB spec
or the product ids change, the other when the kernel interface changes.

The payoff is not tidiness, it is **testability**. The byte-assembly half has six real unit
tests (`FunctionFsDescriptorsTest.cpp`) that run on a laptop with no hardware. If the two
halves were one class, none of those tests could exist.

> **This is the highest-value refactor you can learn.** Separate *decide* from *do*.
> Pure logic that returns a value is testable; code that talks to the world is not.
> Push the I/O to the edges and the logic to the middle.

### d) The nesting is past three levels

Three levels of indentation means you are tracking three conditions at once. Extract the
inner block, or invert the condition and return early:

```cpp
// before
if (spec != nullptr) {
    if (spec->access & Access::Get) {
        auto value = spec->get(params);
        if (value.has_value()) {
            ...
        }
    }
}

// after — sentinel's AttributeRegistry::Get, actual code
const AttributeSpec *spec = Find(id);
if (const Status gate = Gate(spec, Access::Get); gate != Status::Ok) {
    return gate;
}
auto value = spec->get(params);
if (!value.has_value()) {
    return protocol::StatusOf(value.error()).value_or(Status::Failed);
}
out = std::move(*value);
return Status::Ok;
```

Guard clauses first, happy path last and unindented. Every failure is handled next to its
own test, and the reader never holds more than one condition in their head.

### Not reasons to extract

- **"Functions should be under N lines."** A 60-line `switch` that maps enum → string is
  perfectly readable. Splitting it makes it worse.
- **"It might be reused."** It won't be. Extract when the second caller actually appears.
- **"One function, one job" applied literally.** A function that does one thing at *its own
  level of abstraction* is right. `CreateGadget` writes ids, strings, config, function,
  symlink and mount — six things, one job: "make the gadget exist".

---

## 2. When do I write a class?

A class earns its existence when it has **state with an invariant** — some fact that must
stay true, and that member functions cooperate to keep true.

Ask: *if I made all the data public and turned the methods into free functions, what could
a caller now break?* If the answer is "nothing", you do not have a class.

### The negative example

`firmware-base`, `Libs/Gpio/include/Gpio/GpioManager.h` — this is the whole class:

```cpp
class GpioManager
{
public:
	GpioManager();
	~GpioManager();
	Drv::IGpioPtr_t RequestGpio(uint32_t pinNumber, Config_t config);
};
```

And the whole implementation:

```cpp
Drv::IGpioPtr_t GpioManager::RequestGpio(uint32_t pinNumber, Config_t config)
{
	return (pinNumber > 0) ? std::make_unique<OwnedGpio>(pinNumber, config) : nullptr;
}
```

No members. No state. A defaulted constructor and destructor written out by hand. It is a
free function wearing a class costume, and every caller now has to construct and own a
`GpioManager` object that holds nothing, to call a function that could have been:

```cpp
Drv::IGpioPtr_t RequestGpio(uint32_t pinNumber, Config_t config);
```

**When you see `class X { public: X(); ~X(); Y DoThing(...); };` with no members, it is a
function.** Do not copy this shape.

(One legitimate exception: it is a seam for dependency injection — you intend to make it
virtual and swap it in tests. Then say so, and give it the interface.)

### The positive example

`sentinel`'s `AioWriteQueue` has a real invariant: *the kernel is reading from slot buffers
we own; a slot must not be reused until its write completes.* Break that and you corrupt a
USB transfer silently. Members (`slots_`, `available_`, `latched_`) exist only to hold that
invariant, and every method maintains it. That is a class.

### Rules of thumb

| Situation | Write |
|---|---|
| Data + functions that enforce a rule about it | class |
| Data with no rules — just fields travelling together | `struct`, all public, no methods |
| Behaviour with no data | free function in a namespace |
| Behaviour with no data, used in one `.cpp` only | free function in an anonymous namespace |

That last row is `firmware-base`'s guideline 5 and `sentinel` does the same thing: helpers
like `WriteAttribute` and `EnsureDirectory` live in an unnamed `namespace { }` at the top of
`FunctionFsGadgetSetup.cpp`. They are invisible outside the file, so the linker can inline
them and nobody can call them by accident.

**A struct with no methods is not a design failure.** `SelfSignedParams`, `FunctionFsSetup`,
`PlatformProfile` are all plain aggregates. Adding a getter for every field would be pure
noise.

---

## 3. When do I write an interface (pure virtual class)?

**When you have — or will genuinely have — a second implementation.**

Not "so it's testable later". Not "in case we change databases". One implementation behind
an interface is a file you have to open twice to read one function.

Both trees are strict about this and both arrive at the same shape:

```cpp
// firmware-base, Libs/Gpio/include/Gpio/IGpio.h — the entire file's content
class IGpio
{
public:
	virtual ~IGpio() = default;
	virtual void SetGpio(bool bOn) = 0;
	virtual bool GetGpio() const = 0;
};

using IGpioPtr_t = std::unique_ptr<IGpio>;
```

Two methods. That is a good interface: it says what a GPIO *is* and nothing about how any
particular one works. Implementations exist per architecture (`Arch/cv22`, `Arch/cv5x`,
`Arch/host`) and per source (`OwnedGpio` wraps sysfs).

`sentinel`'s `IGpio`, `ITpm`, `ICaptureDevice`, `IUsbGadget` are the same idea. `IUsbGadget`
has two real backends — an out-of-tree vendor driver and mainline FunctionFS — so it pays
for itself.

### The virtual destructor is not optional

```cpp
virtual ~IGpio() = default;
```

Without it, `delete pBase` on a derived object is undefined behaviour and you leak the
derived part. Every interface in both trees has it. **If an interview asks you one C++
question about inheritance, it will be this one.**

### Keep interfaces small — the segregation test

Count the pure virtuals. Then ask: *does every implementer need all of them?*

`firmware-base`'s TPM code shows this being fixed. `ITpmManager` had grown to ~20 methods
covering lifecycle, EC keys and RSA keys. The RSA half was split out:

```cpp
class ITpmManagerRsaKeysIf { /* 9 RSA methods */ };
class ITpmManager : public ITpmManagerRsaKeysIf { /* + lifecycle, EC */ };
```

Now code that only signs with RSA depends on the small one, and a test double only has to
implement nine methods instead of twenty. That is the Interface Segregation Principle with
a name you can point at in a real repo.

Rough guide: **1–5 methods is healthy. Past 10, look for the seam.**

### Composition beats inheritance

Both trees say this; `firmware-base` states it outright ("Prefer composition to inheritance.
When using inheritance, base classes should be pure virtual").

`OwnedGpio` is the model. It implements `IGpio` — the *only* inheritance, and from a pure
interface — and gets its behaviour by **holding** a `ScopedGpio`:

```cpp
class OwnedGpio : public IGpio
{
public:
	explicit OwnedGpio(int32_t pin, Config_t config)
		: m_pGpio(ConfigGpio(pin, config))
	{}

	void SetGpio(bool bOn) override { m_pGpio->SetValue(bOn); }
	bool GetGpio() const override { return m_pGpio->GetValue(); }
private:
	ScopedGpioPtr_t m_pGpio;
};
```

Fifteen lines. `OwnedGpio` is *not a kind of* `ScopedGpio`, it *has one*. Inheriting
implementation would have exposed `ScopedGpio`'s whole surface to every caller and welded
the two lifetimes together.

The test to apply: **inherit only to be substitutable, hold to reuse.**

---

## 4. Choosing the backend without `#ifdef`

Both trees hit the same problem — one interface, several hardware implementations — and both
solve it in the build system rather than the source. This convergence is worth noticing,
because the two teams share nothing else.

`firmware-base`, `Libs/Gpio/CMakeLists.txt`:

```cmake
function(Gpio_Add_Library Arch)
	add_library(${Arch}_Gpio src/Gpio/GpioCtrl.cpp)
	target_link_libraries(${Arch}_Gpio PUBLIC GpioCommon Eagle)
endfunction()

add_subdirectory(Arch/${ARCH})
```

Three directories — `Arch/cv22`, `Arch/cv5x`, `Arch/host` — each with its own `GpioCtrl.cpp`
implementing the same header.

`sentinel` does the same with `-DPLATFORM=` and a naming convention for the "not built"
case:

```
hal/tpm/MakeTpm.hpp              the declaration
hal/tpm/MakeTpm.cpp              real, when the NXP SDK is present
hal/tpm/MakeTpmUnsupported.cpp   returns an Error naming the missing SDK
```

`src/hal/CMakeLists.txt` compiles exactly one. No source file ever asks which one it got,
and the rule is checkable:

```sh
grep -rn '#if\|#ifdef' src --include='*.cpp' --include='*.hpp'   # only vendored uapi headers
```

**Why this beats `#ifdef`:** with `#ifdef`, only the enabled branch is compiled, so the other
branch rots — it stops compiling and nobody notices for a year. With separate files, every
branch is a real translation unit that some build somewhere compiles. It also keeps each
file readable: no source file is a maze of conditional blocks for hardware you do not have.

### The one rule about the "unsupported" file

It returns an **error naming what is missing**. It never returns a plausible-looking success.

`sentinel` learned this expensively: a `DummyCaptureDevice` used to stand in when the real
sensor pipeline was unavailable, and it reported `overall_score = 65` — a quality score for
a capture that never happened. On a product board. The whole class of stand-ins was deleted
because of that one number.

**A stub that lies is worse than a build error.** If it cannot do the job, say so in the
return value.

---

## 5. How big is too big?

Measured, not guessed:

| Tree | Files | Largest hand-written `.cpp` | Typical |
|---|---|---|---|
| sentinel | 287 | 891 (`WolfsslCrypto.cpp`) | ~80–150 |
| firmware-base | ~9000 | 3687 (`CertManager.cpp`) | varies widely |

`WolfsslCrypto.cpp` at 891 lines is a backend implementing one interface against one vendor
API — cohesive, and it is long because the API is. `CertManager.cpp` at 3687 is a class that
accumulated responsibilities over years, and it is the file people are nervous to edit.

Length is a symptom, not the disease. The real question is **how many reasons does this file
have to change?** One reason and 900 lines is fine. Six reasons and 300 lines is not.

Practical trigger: when you cannot describe the file in one sentence without "and", split
on the "and".

---

## 6. The senior habit, in one line each

- **Read the callers before you edit the function.** A guard in one shared place beats a
  guard in nine call sites — and patching only the caller in the ticket leaves the other
  eight broken.
- **Fix the root, not the symptom.** `sentinel`'s `SystemHandlers` took `IPowerControl &`
  and crashed on boards with no power control. The fix was not a null check — a reference
  *cannot express absence*. Changing it to a pointer made the missing case representable,
  and the check honest.
- **Prefer a type that cannot express the bug over a check that catches it.**
  `device::Attribute` derives its permission bits from the accessors you hand it, so a spec
  built through it cannot claim a permission it has no code for. The validator behind it is
  a safety net, not the design.
- **Delete more than you add.** The best review comment you will ever get is "this whole
  file can go".
- **Leave one runnable check behind.** Not a suite — one test that fails if the logic
  breaks. And run it against the *unfixed* code first: `sentinel` shipped a `Stop()` test
  that passed even after the method was gutted, because the loop was already stopped. A
  test that cannot fail is worse than no test, because it buys false confidence.

---

## Interview framing

If you are asked *"how do you decide when to make something a class?"*, the weak answer is
"when it models a real-world thing". The strong answer is:

> "When there is an invariant to protect. If I can make the fields public and turn the
> methods into free functions without anything breaking, it was never a class — it was a
> struct and some functions. I've seen the failure mode: a `GpioManager` with no members,
> a hand-written default constructor and one factory method, which every caller had to
> instantiate for no reason."

Concrete beats abstract. Every principle above has a file behind it — cite the file.
