# Module and API design

One level up from functions and classes: how modules depend on each other, what belongs in
a public header, and where configuration lives. These decisions are the expensive ones —
a badly-named function costs a minute to fix, a bad dependency direction costs a quarter.

Examples from `~/Projects/embedded-base` (**sentinel**) and `~/Projects/firmware-base`.

---

## 1. Dependencies point one way

Both trees layer the same way, and it is the layering worth copying:

```
apps/        the program: composes everything, owns main()
  ↓
device/      product logic: attributes, provisioning, protocol handlers
  ↓
hal/         hardware interfaces + backends (IGpio, ITpm, ICaptureDevice, IUsbGadget)
  ↓
common/      no domain knowledge at all (Error, Expected, Events, Io, Log, Path)
```

Arrows only point down. `common/` does not know a camera exists. `hal/` does not know what a
provisioning slot is. When you find yourself wanting an upward include — a HAL backend that
needs a product concept — that is the design telling you the concept belongs lower, or that
the dependency should be inverted with a callback or an interface.

### Composition happens at the top, once

The place where "which backend do I actually get" is decided should be one file, near
`main`, not scattered through the tree.

sentinel: `IPlatform::MakeSecureElement()`, `MakeCaptureDevice()`, `MakeUsbGadget()`. Each
board's `Platform.cpp` answers them from board facts, and everything downstream takes the
interface it was handed. `SystemHandlers` never asks which board it is on.

firmware-base: a `Service::Registry` that constructs and hands out services.

**Dependency injection does not need a framework.** It means: take your collaborators as
constructor parameters rather than constructing them yourself. That is it. A class that
`new`s its own dependencies cannot be tested and cannot be reused on a different board.

---

## 2. Board facts are data, not code

sentinel's rule 6:

> GPIO polarity, i2c paths, resolution, queue depths, endpoint numbers, request size limits —
> all of these are function parameters or `PlatformProfile` fields. None of them is a
> compile-time constant.

The failure this prevents is the one every embedded codebase has lived through: a constant
buried three levels down, correct for the board it was written on, silently wrong on the
next one, and impossible to find because it does not look like configuration.

```cpp
struct PlatformProfile {
    std::string usb_device_path;
    std::string usb_functionfs_mount;
    std::string se05x_i2c_device;
    uint16_t usb_vendor_id {0x1F63};
    uint16_t usb_product_id {0};
    ...
};
```

And the elegant part: **an empty field is a decision.**

- profile names an `se05x_i2c_device` → real secure element; empty → software TPM
- profile names a `usb_functionfs_mount` → FunctionFS backend; empty → vendor driver

No enum of backends, no `if (board == kSigmastar)`. The presence or absence of a board fact
selects the implementation, which means adding a board is filling in a struct rather than
editing a switch in nine places.

### Leave the calibration knob

Related and often forgotten: real hardware is never the ideal on paper. A clock drifts, a
sensor reads a few percent off, a PWM controller runs fast. When you model a physical
quantity, expose the correction as configuration even if today it is 1.0. You will need it,
and adding it later means a firmware update to a device in a customer's ceiling.

---

## 3. What goes in a public header

A header is a contract, a compile-time cost, and the thing people read instead of your code.
Put in it exactly what a caller needs and nothing else.

### Hide the vendor SDK

`Se05xTpm.hpp` uses **pimpl** — a pointer to a hidden implementation — so the header names no
NXP type and callers need no vendor include path:

```cpp
class Se05xTpm : public ITpm {
public:
    static expected::Expected<std::unique_ptr<Se05xTpm>> Open(const Se05xConfig &config);
    ~Se05xTpm();
    ...
private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};
```

If your header forces every consumer to find a vendor SDK, you have leaked your dependency
into everyone else's build. Pimpl costs one indirection and one allocation — cheap for a
device object, and it also stops a vendor header change from recompiling the world.

### Types that make the contract clear

```cpp
using CaptureDevicePtr = std::unique_ptr<ICaptureDevice>;
using ExpectedCaptureDevice = expected::Expected<CaptureDevicePtr>;

virtual ExpectedCaptureDevice MakeCaptureDevice() = 0;
```

The return type says three things at once: you get ownership, you might not get one at all,
and if you do not, there is an error explaining why. Compare with the version this replaced —
returning a `CaptureDevicePtr` that could be null — where "no capture device" and "here is
your device" looked identical at the call site and the reason was lost.

firmware-base does the same with `IGpioPtr_t`, `IServicePtr_t`, `ScopedGpioPtr_t`. **Alias
your owning pointers** — it makes ownership visible in every signature at no cost.

---

## 4. Do not repeat yourself — and prove it

sentinel's rule 7 is unusual in that it cites the actual bugs:

> `BeInt32`/`ToBytes` and four `AttributeSpec` factory functions existed in both attribute
> tables. Now there is one copy, in `device/AttributeBuilder.hpp`, and both tables use it.
>
> `V4L2CaptureDevice` contained a hand-written "keep the best N" selector with a fixed
> capacity of 6. `CandidateSelector` next to it already did the same job — and the
> hand-written copy invented a quality score when it was empty.

The second is the important one. The duplicate did not just waste lines — it **drifted**, and
the drift was a fabricated score on a product path. Copies diverge; that is what makes
duplication dangerous, not the byte count.

> When you find the second copy, pull it out into one place. Do not add a third.

### But do not deduplicate too early

Two pieces of code that look similar today but change for different reasons should stay
separate. Merging them creates a function with a boolean parameter that means "behave like
caller A or caller B", which is two functions wearing a trench coat.

The test is not "do these look the same" — it is **"will these always change together?"**

---

## 5. Make the wrong thing impossible to write

sentinel's rule 8, and the highest form of the craft:

> A type that cannot express the bug is better than a check that catches it.

Their worked example: `AttributeRegistry::Validate()` exists to catch an attribute declaring
a permission bit with no accessor behind it. But `device::Attribute` **derives** the access
bits from the accessors you hand it — so a spec built that way *cannot* have the bug.
`Validate()` stays as a net for hand-written specs; the builder is what you should use.

The general moves, cheapest first:

| Instead of | Use |
|---|---|
| `int` for a mode | `enum class` |
| `bool` parameter at a call site | two functions, or a named enum |
| a raw `int fd` member | an RAII wrapper with copy deleted |
| a reference where absence is possible | a pointer (or `std::optional`) |
| a runtime "is it initialised" check | a static factory returning `Expected` |
| documentation of a required call order | one function that does the whole sequence |

That last row is the one people skip. If a sequence must happen in an order, do not document
the order — **remove the ability to do it out of order.**

---

## 6. The build system is part of the design

Not an afterthought, and not somebody else's job.

- **The build picks the backend, the source never asks.** `add_subdirectory(Arch/${ARCH})` in
  firmware-base; one of `MakeTpm.cpp` / `MakeTpmUnsupported.cpp` in sentinel. No `#ifdef` in
  application source, so no branch quietly rots.
- **Warnings are errors, set in one place.** sentinel has a `base_warnings` INTERFACE target
  that every target links; individual targets never set their own flags. If a vendor file
  must silence something, scope it to that one file with `set_source_files_properties` —
  never globally, where it also disables the warning on your code.
- **A misconfiguration should be a build failure, not a runtime surprise.** Configuring a
  product board without a cross-compiler used to produce an x86-64 binary that could not run
  on the device, and nothing said so. It is now a fatal configure error naming the missing
  piece, with one explicit opt-out for host testing — deliberately *not* implied by
  `BUILD_TESTS`, because implying it would hide the mistake again in every default build.

That last decision is worth internalising: **when you add an escape hatch, do not let it
open by default.** The escape hatch that is on in every developer build is the bug.

---

## 7. Deciding what not to build

The most valuable thing a senior does on a design is remove things from it.

Run this ladder and stop at the first rung that holds:

1. **Does this need to exist at all?** A speculative requirement is not a requirement.
2. **Does the codebase already do it?** The most common waste is re-implementing something
   that lives three directories over. Look before you write.
3. **Does the standard library do it?**
4. **Does the platform do it?** A kernel feature, a filesystem guarantee, a database
   constraint — all beat application code that reimplements them.
5. **Does an already-linked dependency do it?** Never add a new one for something a few lines
   can do; on embedded, every dependency is also image size and a licence review.
6. **Can it be one function?**
7. Only then: the smallest thing that works.

The abstractions that hurt most are the ones added for a second case that never arrived: the
interface with one implementation, the factory for one product, the config option for a value
that has never changed. Each one is permanent, and each one makes the next reader look for a
variation that does not exist.

**Deliberate simplifications deserve a note, though.** If you took a shortcut with a known
ceiling — a global lock, an O(n²) scan over a list that is small today, a fixed-size buffer —
say so on the declaration along with what would replace it. That is not the same as the
speculative abstraction; it is honesty about a real limit.

---

## Interview framing

*"How do you decide where a piece of code belongs?"*

> "By which direction the dependency has to point. I keep a layer that knows nothing about
> the product — errors, event loop, I/O — then hardware interfaces, then product logic, then
> the app that composes them. Arrows only point down. If a HAL backend needs a product
> concept, that's a signal the concept belongs lower or the dependency should be inverted
> with an interface. And I keep board facts — GPIO polarity, i2c paths, USB ids, queue
> depths — in a profile struct rather than as constants in the code, because a constant
> buried three levels down is correct for exactly one board and impossible to find on the
> next one. In that codebase an empty field is itself the decision: a profile that names an
> i2c device gets the real secure element, one that names none gets the software path. So
> adding a board means filling in a struct, not editing a switch in nine files."
