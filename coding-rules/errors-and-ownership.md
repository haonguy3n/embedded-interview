# Errors, lifetime and ownership

The two trees in this guide take **opposite** positions on error handling. Both positions
are written down, both have reasons, and both are defensible. Understanding *why* they
diverge is worth more than memorising either one.

| | `~/Projects/embedded-base` (**sentinel**) | `~/Projects/firmware-base` |
|---|---|---|
| Errors | returned as values | thrown as exceptions |
| Stated rule | "A function that can fail returns `Error` or `Expected<T>`" | "Prefer exceptions over return errors" |
| Failing construction | static factory (`X::Create`) | two-phase init, explicitly permitted |
| `catch` blocks in the tree | exactly **2** | many |

---

## 1. The two philosophies, and when each is right

### Errors as values (sentinel)

```cpp
expected::Expected<T> DoThing(...);   // produces a value
error::Error          DoThing(...);   // produces nothing
```

The reasoning, from `docs/coding-rules.md` rule 2:

> If an exception escapes from a library, the program stops. (That is what `std::terminate`
> does.)

This is a long-running device service. An uncaught exception is a dead camera that needs a
power cycle, and the log line that would have explained why never got written. So failure is
part of the type, and the compiler makes you look at it.

The cost is real: **every call site grows three lines.**

```cpp
auto pipeline = MakeSigmastarPipeline(pipeline_config_);
if (!pipeline) {
    return expected::unexpected(pipeline.error().WithContext("sigmastar: no capture pipeline"));
}
```

### Exceptions (firmware-base)

Their guideline says the opposite, and also says this:

> Be mindful of construction/initialization exceptions. We want to ensure our cameras are
> still as functional as possible in an error state.

That is the same goal reached from the other direction. In a large multi-service application,
an exception from one subsystem is **caught at the service boundary**, that service is marked
degraded, and the other twenty keep running. The happy path stays uncluttered — no `if (!x)`
after every call — and errors that nobody can handle locally travel up on their own.

### How to choose

| Favours values | Favours exceptions |
|---|---|
| Failure is common and expected (I/O, parsing, hardware absent) | Failure is genuinely exceptional |
| Caller can do something about it | Only a distant caller can |
| Hard real-time or no-RTTI/no-unwind constraints | Ordinary Linux userspace |
| Library that must never take the process down | Application that owns `main` |

**The rule that matters more than the choice: pick one per codebase and do not mix.** A tree
where half the functions throw and half return errors gives you the verbosity of one and the
uncertainty of the other, and no call site is safe to skim.

---

## 2. `Expected<T>` — how it actually works

sentinel hand-rolls it (`src/common/Expected.hpp`) because `std::expected` is C++23 and poky
zeus ships GCC 9.2. Worth reading in full — it is 200 lines and teaches you a union-based
sum type.

```cpp
template <typename T, typename E = error::Error>
class Expected {
    bool has_value_;
    union { T value_; E error_; };   // never both, no heap
};
```

Three things to internalise:

**a) The polarity inverts between the two types.**

```cpp
if (err)  { /* FAILED  */ }   // Error    → true means broken
if (exp)  { /* OK      */ }   // Expected → true means fine
```

`Error::operator bool` is `code.value() != 0`, so a default-constructed `Error` is `NoError`
and falsy. Read those two lines twice; mixing them up is the classic new-joiner bug.

**b) `operator*` is unchecked.**

```cpp
const T &operator*() const & noexcept { return value_; }   // NO check — UB on an error
const T &value() const &         { return Checked(); }     // checks, then std::terminate()
```

So `if (!x) return ...;` before `*x` is not style, it is the contract. Note that even the
checked accessor calls `std::terminate()` rather than throwing — consistent with "nothing
throws", but it means the failure mode is an abort, not something you can catch.

**c) There is no `Expected<void>`** — a union cannot hold `void`. That is why the tree has
two return conventions rather than one. Functions that can fail but produce nothing return a
bare `Error`.

### Error messages: name the resource

```cpp
return expected::unexpected(FromErrorCode(ec, "Could not stat " + path));
```

The message names *which* file. The person reading it has a log line, not a debugger, and
"operation failed" costs them an hour. Add context as the error unwinds:

```cpp
return err.WithContext("configfs has no usb_gadget: mount configfs and load libcomposite");
```

`WithContext` returns a copy and is a no-op on `NoError`, so an error accumulates a
breadcrumb trail, outermost first.

### Where error messages go to die

Worth knowing because it is a bug pattern, not a feature. sentinel's `AttributeRegistry::Get`:

```cpp
return protocol::StatusOf(value.error()).value_or(Status::Failed);
```

`StatusOf` only recognises errors carrying its own category, so a filesystem `errno`
collapses to a bare `Status::Failed` and **the message is never printed anywhere**. Disk full
and corrupt TPM look identical in the field.

The lesson generalises past this repo: **every place you convert a rich error into a narrow
code is a place information is lost.** Log it there, or you will never see it again.

---

## 3. Constructors cannot fail — two answers

A constructor has no return value. So how does `open()` failing get reported?

### Answer A — static factory (sentinel)

```cpp
class EventLoop {
public:
    static expected::Expected<std::unique_ptr<EventLoop>> Create();
private:
    EventLoop(int epoll_fd, int wake_fd);   // private, cannot fail
};
```

All validation happens in `Create`. The private constructor only stores already-valid
handles. **If an object exists, it is usable** — there is no half-built state, and no
`IsValid()` for callers to forget.

Same shape everywhere in that tree: `CdevGpio::Open`, `Se05xTpm::Open`,
`DirectoryObjectStore::Open`, `AioWriteQueue::Create`.

### Answer B — two-phase init (firmware-base)

They deviate from the C++ Core Guidelines deliberately and say why:

> We allow two-phase initialization so the camera doesn't get into an unrecoverable state
> from an exception during construction.

Visible in `ITpmManager`:

```cpp
virtual void Initialize(ITpmManager::TpmFailureHandlerFn_t) = 0;
virtual void Shutdown() = 0;
virtual bool IsInitialized() const = 0;
```

Construct always succeeds; `Initialize` does the risky work and reports through a callback;
`IsInitialized()` tells you which state you are in.

The cost is the thing to understand: **every method now has two states to handle**, and
`IsInitialized()` is a check every caller can forget. In exchange, a TPM that fails to come
up does not prevent the object from existing, so the rest of the camera boots.

### Which to reach for

Static factory, unless you have firmware-base's specific reason (the object must exist even
when its hardware does not, so the system can degrade rather than fail). If you do
two-phase, make the un-initialised state *impossible to misuse* — every method returns an
error in that state, never garbage.

---

## 4. RAII: the one C++ idea that matters most

**Every resource is owned by an object whose destructor releases it.** No `close()` in an
error path, no `goto cleanup`, no leak when something throws or returns early.

`firmware-base`'s `ScopedGpio` is the textbook version — exporting a GPIO, configuring it,
and un-exporting it on destruction, with helper types for each step:

```cpp
class ScopedGpioExport : public ScopedGpioOp { void Export(int32_t gpio); };
class ScopedGpioUnexport : public ScopedGpioOp { void Unexport(int32_t gpio); };
using ScopedGpioPtr_t = std::unique_ptr<ScopedGpio>;
```

Even a 20-line test helper deserves it (sentinel's `AioWriteQueueTest.cpp`):

```cpp
class TempFd {
public:
    TempFd()  { fd_ = ::mkstemp(name); path_ = name; }
    ~TempFd() { if (fd_ >= 0) ::close(fd_); if (!path_.empty()) ::unlink(path_.c_str()); }
    TempFd(const TempFd &) = delete;
    TempFd &operator=(const TempFd &) = delete;
    int Get() const { return fd_; }
private:
    int fd_ {-1};
    std::string path_;
};
```

Note the deleted copy. **A raw `int fd` member with a closing destructor and a default copy
constructor is a double-close waiting to happen** — copy the object, both destructors fire,
the second closes a descriptor some other part of the program has since been handed.

### Rule of zero / three / five

- **Rule of zero** — the goal. Hold `std::string`, `std::vector`, `std::unique_ptr` and write
  no destructor, no copy, no move. They already do it right. Most classes should be here.
- **If you write any of destructor / copy ctor / copy assign, you probably need all three**
  (and in C++11+, the two moves as well) — because you are managing a raw resource.
- **Or delete them**, which is what `EventLoop` does:

```cpp
EventLoop(const EventLoop &) = delete;
EventLoop &operator=(const EventLoop &) = delete;
EventLoop(EventLoop &&) = delete;
EventLoop &operator=(EventLoop &&) = delete;
```

It owns two file descriptors and a map of callbacks that reference it. Copying is meaningless
and moving would dangle the registered handlers. Saying so in the class is better than a
comment asking people not to.

---

## 5. Ownership is part of the signature

Your parameter and return types are documentation the compiler enforces. Use them.

| You write | You are saying |
|---|---|
| `std::unique_ptr<T>` by value | "I take ownership" |
| `std::shared_ptr<T>` | "we share ownership" — use only when lifetime genuinely is shared |
| `T&` | "required, you keep owning it, it outlives this call" |
| `T*` | "**optional**, you keep owning it" |
| `const T&` | "I read it, I do not store it" |
| `std::string_view` / `Span<T>` | "I read it and it must outlive this call" |

The distinction in rows 3 and 4 caused a real crash. sentinel's `SystemHandlers` took
`IPowerControl &` — but some boards have no power control at all, and a reference **cannot
express absence**. The composition layer passed `*ptr` on a null pointer and the service
aborted at startup.

The fix was not a null check at the call site. It was changing the type:

```cpp
SystemHandlers(hal::capture::ICaptureDevice &device, IFirmwareUpdater &firmware,
               hal::power::IPowerControl *power);   // pointer: absence is now representable

if (power_ == nullptr) {
    return Refused("ControlPower",
                   common::error::MakeErrno(ENOTSUP, "this board has no power control backend"));
}
```

**Reference means required. Pointer means optional.** Pick the one that tells the truth, and
a whole class of bug stops compiling.

### On `shared_ptr`

Reach for it last. It is not "the safe pointer" — it is a statement that lifetime is decided
at runtime by whoever releases last, which is much harder to reason about than one owner.
`shared_ptr` cycles leak, and refcount traffic is real on a slow ARM core. Both trees use
`unique_ptr` for the common case and `shared_ptr` only where a store is genuinely shared
between subsystems (`ObjectStorePtr`, `IServicePtr_t`).

### Dangling views

`SelfSignedParams` holds `string_view` and `BytesView` — non-owning:

```cpp
struct SelfSignedParams {
    std::string_view subject_dn;
    BytesView spki_der;
    ...
};
```

Every caller builds it inline as an argument, so the backing buffers are live locals. Store
one of these in a member and you have a dangler with no warning. **A struct of views is a
parameter pack, not a value.** If it needs to outlive the call, it has to own.

---

## 6. Never fake a guarantee

The rule that outranks all the others, and the one most likely to come up in a serious
interview.

sentinel deleted an entire family of stand-in classes over a single number:
`DummyCaptureDevice` reported `overall_score = 65` when no real sensor pipeline was
available — a quality score for a capture that never happened, on a path a product board
could reach.

The three forms this takes:

- **Never fake a signature.** A backend that cannot sign returns an `Error`. Returning
  believable bytes lets the caller believe it has hardware-backed crypto when it has none.
- **Never invent a score or a measurement.** No result and an error beats a plausible number.
- **Never downgrade a secure channel.** SCP03 never silently falls back to an unprotected
  session; a failed secure-element open is never swapped for a software stand-in.

> A test double may copy the bookkeeping. It may never copy the guarantee.

And if you need a double, it lives in `tests/`, never on a path production can reach.

---

## Interview framing

*"Exceptions or error codes?"* — the answer that gets you hired is not a preference:

> "Depends on who can act on the failure and what an escape costs. In a long-running device
> service I'd return values, because an exception escaping a library calls `std::terminate`
> and you lose the log line that explains the crash. In a large multi-service application
> I'd throw and catch at the service boundary, so one degraded subsystem doesn't clutter
> every call site. What I wouldn't do is mix them — then you get the verbosity of one and
> the uncertainty of the other. I've worked in codebases that each picked one and wrote
> down why, and that's the part that actually matters."
