# Writing code other people can read

Same feature, same behaviour, two developers — one produces code that a reviewer approves in
five minutes and the other produces code that generates fourteen comments. This file is
about that gap.

The audience for your code is not the compiler. It is you in eight months, at 2am, with a
customer on the line, reading a stack trace on a device you cannot attach a debugger to.

Examples from `~/Projects/embedded-base` (**sentinel**) and `~/Projects/firmware-base`.

---

## 1. Naming: consistency beats preference

The two trees name things completely differently.

**firmware-base** uses a house Hungarian notation, documented in
`docs/process_and_guidelines/coding-guidelines.md`:

| Kind | Prefix | Example |
|---|---|---|
| bool | `b` | `bool bEnabled` |
| pointer | `p` | `int* pBuffer` |
| reference | `r` | `std::vector<int>& rData` |
| optional | `o` | `std::optional<std::string> oUsername` |
| member | `m_` | `m_pGpio` |
| static const | `k_` | `k_bEnabled` |
| member const | `mk_` | `mk_config` |
| private method | `_` suffix | `void ReadValue_()` |

**sentinel** uses none of it: `snake_case` locals and members with a trailing underscore
(`profile_`, `objects_`), `PascalCase` functions and types.

Which is right? **Neither.** Both are internally consistent, and that is the entire value.
firmware-base's stated reason is worth knowing because it is a real argument:

> the argument is that this notation makes it easier to understand code when viewing it
> outside an IDE, like during PR review or in git history

That is a defensible engineering trade for a codebase reviewed in a browser. The mistake
juniors make is not picking the "wrong" convention — it is **mixing two conventions in one
file** because they copied a snippet from elsewhere. When you join a codebase, the local
convention wins over your preference, every time, without discussion.

### What both agree on

- Types, classes and functions are `PascalCase`.
- One name, one concept. If `Config` means two different things in two headers, rename one.
- Names carry the unit or the domain: `max_power_ma`, `valid_days`, `kHighSpeedMaxPacket`.
  `timeout` is a bug waiting to happen; `timeout_ms` is not.
- Booleans read as an assertion: `attached_`, `bEnabled`, `windows_winusb`. Never
  `flag`, never `status` for a bool.

### Names that signal wrongness

| Smell | What it usually means |
|---|---|
| `data`, `info`, `manager`, `helper`, `util` | you have not decided what it is |
| `DoStuff`, `Process`, `Handle` | the function has more than one job |
| `tmp` living past three lines | it deserves a real name |
| `flag2`, `newValue`, `valueEx` | the old one should have been replaced, not shadowed |

`Manager` deserves special suspicion. `GpioManager` in firmware-base manages nothing — it is
a stateless class with one factory method. When you catch yourself naming something
`XManager`, ask what it actually *owns*. If the answer is "nothing", it is a function.

---

## 2. Comments: the strongest rule in either tree

sentinel's `docs/coding-rules.md` rule 1 is stricter than most teams dare, and it is worth
adopting wholesale:

> **Write a comment only when it is critical. Put it on the declaration, in the header, in
> Doxygen form.**

And it is *enforceable*:

```sh
grep -rn '^\s\+//' src --include='*.cpp' | grep -v '///'   # must print nothing
```

Today no function body in that tree contains an explanatory comment. Not "few" — none.

### Why the header, not the `.cpp`

The reader always has the header. They may never open the implementation. A comment beside a
function body is a comment the caller never sees.

### What earns a comment

Only four things:

1. **Wire formats** — byte layouts you cannot re-derive.
2. **Invariants** — facts that must stay true.
3. **Lifetime rules** — who owns what, and for how long.
4. **Why a surprising choice is correct.**

That last one is the highest-value comment in any codebase. Real example,
`FunctionFsGadgetSetup.cpp:24`:

```cpp
/// configfs attributes are not regular files: they reject O_TRUNC and take the
/// whole value in one write, so `io::WriteFileAtomic`'s rename dance cannot be
/// used on them.
error::Error WriteAttribute(const std::string &file, const std::string &value);
```

Without it, the next reader "fixes" this to use the shared atomic-write helper and spends a
day on an `EINVAL` with no explanation. **The comment exists to stop a specific future
mistake.** That is the bar.

### What never earns one

```cpp
// increment the counter
++count;                    // the code already said that

/// Sets the GPIO.
void SetGpio(bool bOn);     // adds nothing the signature did not
```

Restating the code is worse than silence: it doubles the edit cost and starts lying the
moment someone changes the code and not the comment.

### The corollary

If a block needs a comment to be understood, it usually wants a **name** instead — extract it
into a function. A well-named function is a comment the compiler checks.

---

## 3. Control flow: fail first, succeed last

The dominant shape in both trees. Handle every failure at the top, one per `if`, and let the
real work sit unindented at the bottom.

```cpp
error::Error CreateGadget(const FunctionFsSetup &setup) {
    if (auto err = EnsureDirectory(gadget); err) {
        return err.WithContext("configfs has no usb_gadget: mount configfs and load libcomposite");
    }
    if (auto err = WriteHex16(path::Join(gadget, "idVendor"), setup.vendor_id); err) {
        return err;
    }
    if (auto err = WriteStrings(setup); err) {
        return err;
    }
    ...
}
```

Three properties worth stealing:

- **`if`-with-initializer** (`if (auto err = f(); err)`) scopes `err` to the branch, so the
  next call reuses the name with no `err1`, `err2` chain.
- **Each failure is handled next to its own cause**, so the error message can be specific.
- **No `else`.** Every `return` in a guard removes a level of nesting from everything below.

The alternative — one `try` around everything, or nested `if (ok) { if (ok) { ... } }` —
forces the reader to track state.

---

## 4. Const, and saying what you mean

Both trees are aggressive here, and it is free readability:

```cpp
const int fd = ::open(file.c_str(), O_WRONLY | O_CLOEXEC);
const ssize_t written = ::write(fd, value.data(), value.size());
const std::string peer = transport_->Peer();
```

`const` on a local tells the reader "this never changes again" — one less thing to track for
the rest of the function. firmware-base pushes it into member names (`mk_config`,
`mk_pin`), which is the same idea made visible at the call site.

Related, and both trees do it:

- **`explicit` on single-argument constructors.** `explicit OwnedGpio(int32_t pin)` stops
  `OwnedGpio g = 5;` from compiling.
- **`override` on every override.** It turns "I renamed the base method and silently created
  a new one" from a runtime mystery into a compile error.
- **`[[nodiscard]]` on anything returning a status or a resource.**
  `[[nodiscard]] virtual uint32_t GetMemorySize() const` — because ignoring the return is
  always a bug.
- **`enum class`, never plain `enum`.** firmware-base still has legacy plain enums
  (`config_softwareInput = 0`) beside modern `enum class RsaKeyLen_t`. The old ones convert
  to `int` silently and collide in the enclosing namespace.

---

## 5. Headers: what the reader has to compile

A header is a contract *and* a build-time cost. Every `#include` in it lands in every
translation unit that includes you.

- **`#pragma once`** at the top. Both trees use it; nobody hand-writes include guards.
- **Include what you use** — if the header names `std::string`, it includes `<string>`.
  Do not lean on a transitive include; it will vanish in someone else's refactor.
- **Forward-declare in headers when you only need a pointer or reference.**
  `ITpmManager.h` does `class AppletInfo;` rather than pulling in the whole header.
- **Absolute includes from one root.** sentinel: `#include <hal/gpio/IGpio.hpp>`, never
  `../gpio/IGpio.hpp`. firmware-base: `#include <Gpio/IGpio.h>`. Relative paths break the
  moment a file moves, and they read differently depending on where you are.
- **Hide the vendor SDK.** `Se05xTpm.hpp` uses pimpl — a pointer to a hidden implementation —
  so no caller needs the NXP include path and no NXP type appears in a public header. If
  your header forces every consumer to find a vendor SDK, that is a design bug.

### File layout should be predictable

Pick one and apply it everywhere. Both trees use "one header per class, named after the
class, `.cpp` beside it" for hardware code:

```
Libs/Gpio/include/Gpio/IGpio.h          firmware-base
src/hal/gpio/CdevGpio.hpp + .cpp        sentinel
```

The filename tells you the type, and the type tells you the filename. No searching.

---

## 6. Formatting is not a discussion

Both repos check in a `.clang-format` and enforce it in the build:

```sh
cmake --build build --target format-check   # fails on the first violation
cmake --build build --target format         # rewrites in place
```

Run `format` before every commit. Zero minutes of a code review should ever be spent on
brace placement — that time belongs to logic. Once a formatter is checked in, formatting
stops being an opinion and becomes a build step.

---

## 7. The readability checklist

Before you open a PR, read your own diff as if someone else wrote it:

- [ ] Can I describe each new function in one sentence with no "and"?
- [ ] Does any name make me open another file to understand it?
- [ ] Is every comment explaining **why**, never **what**?
- [ ] Are all failures handled at the top, happy path unindented at the bottom?
- [ ] Did I leave a `TODO` I actually intend to do? If not, delete it.
- [ ] Is there dead code, a commented-out block, or a debug print? Delete it — git remembers.
- [ ] Would this diff be smaller if I deleted something instead of adding?
- [ ] Does the test I added fail against the **unfixed** code? (If you did not check, you do
      not know.)

That last one separates seniors from everyone else. sentinel shipped a `Stop()` test that
kept passing after the method was gutted, because the loop had already stopped. A test that
cannot fail is worse than no test — it buys confidence you have not earned.

---

## Interview framing

*"How do you write maintainable code?"* — the weak answer is "comments and clean code". The
strong answer is specific and has a cost attached:

> "I write almost no comments in function bodies — a codebase I work in enforces that with
> a grep in CI. The reasoning is that a comment restating the code doubles the edit cost and
> starts lying the first time someone updates one and not the other. Comments go on the
> declaration in the header, and only for things you cannot re-derive from the code: wire
> formats, lifetimes, and why a surprising choice is correct. If a block needs a comment to
> be understood, I extract it and let the function name carry it — that way the compiler
> checks the explanation."
