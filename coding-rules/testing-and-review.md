# Testing, and reviewing like a senior

Juniors write tests to raise coverage. Seniors write tests to make specific failures
impossible to ship. The difference shows up in what they test and where they put the seam.

Examples from `~/Projects/embedded-base` (**sentinel**, GoogleTest) and
`~/Projects/firmware-base` (Boost.Test + GoogleMock).

---

## 1. Test the part with no hardware in it

The single highest-leverage design move in embedded: **separate the deciding from the
doing.** Pure logic that takes inputs and returns a value is testable on a laptop. Code that
opens a device node is not.

sentinel's USB gadget is split exactly on that line:

| File | Does | Testable on host? |
|---|---|---|
| `FunctionFsDescriptors.cpp` | assembles a descriptor byte block | **yes** — 6 unit tests |
| `FunctionFsUsbGadget.cpp` | opens `ep0`, mounts, binds the controller | no |

The byte-assembly half has no file descriptor in it. So a test can assert the exact bytes,
on any machine, in milliseconds:

```cpp
TEST(FunctionFsDescriptors, InEndpointIsDeclaredFirst) { ... }
TEST(FunctionFsDescriptors, HighSpeedUsesTheLargerPacket) { ... }
```

That second one matters because **endpoint files are named in declaration order** — swap two
descriptors and `ep1` silently becomes OUT instead of IN. No build error, no runtime error,
just a device that does not work. The test is the only thing that catches it.

> When you cannot test something, ask what fraction of it is actually hardware. Usually the
> hardware part is thin and the logic wrapped around it is thick. Split them.

Same principle in the AIO write queue: the tests run against a **temp file**, not an
endpoint. They cannot tell you whether a USB controller keeps up — nothing on a host can —
but they do verify depth accounting, backpressure, drain and error latching, which is where
the bugs actually live.

---

## 2. A test that cannot fail is worse than no test

sentinel records its own failure here, and it is a useful thing to have seen:

> This repo has already shipped one useless test: a `Stop()` test that still passed after the
> method was gutted, because the loop had already been stopped.

Coverage counted it. It verified nothing.

### The discipline that prevents it

**Run the test against the broken code first, and watch it fail.** For a regression test this
is non-negotiable: write the test, run it *before* the fix, confirm red, then fix. A test you
have only ever seen pass is a test you have not verified.

For new code, do the same by hand — mutate the logic, confirm the test goes red, put it back.
It takes twenty seconds.

### A real catch from that process

An early version of the queue test asserted:

```cpp
EXPECT_LE(queue->Available(), kDepth);   // trivially true — always passes
```

`Available()` can never exceed the depth, so the assertion says nothing. Rewritten to track
the minimum actually observed:

```cpp
size_t deepest = kDepth;
for (...) {
    ...
    deepest = std::min(deepest, queue->Available());
}
EXPECT_LT(deepest, kDepth) << "no request was ever outstanding across a submit";
```

Now it fails if `Submit` ever waits for completion — which is the entire behaviour under
test. **Ask of every assertion: what change to the code would make this go red?** If you
cannot name one, delete it.

---

## 3. Test the contract, not the implementation

A test that breaks every time you refactor is a tax, and eventually someone deletes it.

```cpp
// bad — pins an internal detail
EXPECT_EQ(queue->slots_[0].state, Slot::Busy);

// good — pins the observable promise
EXPECT_LT(queue->Available(), kDepth) << "a submitted request should still be outstanding";
```

The second survives a rewrite of the internals and still fails if the promise breaks. Test
through the public interface; if something is only reachable privately, either it does not
need a test or your class has two jobs.

Note the `<<` message. Every non-obvious assertion carries one, so a CI failure explains
itself without anyone opening the file.

---

## 4. Interfaces are the seam — do not invent extra ones

The reason `IGpio`, `ITpm`, `ICaptureDevice` and `IUsbGadget` exist is that each has real
backends. That they *also* let a test substitute a fake is a bonus, not the justification.

Do not add an interface with one implementation "for testability". You are trading a real
cost — an extra file, an indirection, a vtable — for a hypothetical.

And when you do write a double, it lives in `tests/`, **never** in `src/`.

### The cost of getting that wrong

sentinel deleted a family of `Dummy*` classes that had been sitting in production source. The
trigger was one of them fabricating a plausible quality score on a path a real board could
reach. The bill for the cleanup is recorded honestly:

> 28 test files went with them, and test registrations dropped from 75 to 49, because
> `DummyTpm` was the fixture under the key-signing, object-store and privilege tests.

**Read that as a warning about where you put doubles, not about whether to have them.** Those
tests were valuable; they were built on a fixture that lived on the wrong side of the
`src/`–`tests/` line, so they died with it. Had `DummyTpm` been in `tests/` from the start,
nothing would have been lost.

---

## 5. Every test that can hang, gets a watchdog

sentinel's rule:

> Every test that runs the event loop must have a watchdog bound to it. Then a broken change
> fails the test instead of hanging it.

A hanging test in CI is much worse than a failing one: it eats the build timeout, gives no
diagnostic, and gets marked flaky and skipped. Anything with a loop, a blocking read or a
condition variable needs a bound.

Related trap from the same tree, worth knowing because the symptom is bizarre:

> `gtest_discover_tests` must keep `DISCOVERY_MODE PRE_TEST`. The default `POST_BUILD` mode
> races when several test targets live in one directory. It then silently drops or duplicates
> whole binaries' worth of tests.

**Tests silently not running is the worst failure mode in testing**, because everything looks
green. Occasionally check that the count of tests actually executed matches what you expect.

---

## 6. What to run before saying "done"

sentinel's sequence, and a reasonable default anywhere:

```sh
cmake --build build --target check          # whole suite
cmake --build build --target format-check   # style, fails on first violation

# sanitizers — separate build dir, run before calling anything finished
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug \
      -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -g"
cmake --build build-asan --target check
```

ASan/UBSan catch what unit tests cannot: a read past the end of a buffer that happens to land
in your own heap and produces the right answer today. **Run them on every non-trivial change.**
The one time it matters, it saves a week of chasing a corruption bug on hardware.

And for cross-compiled code: **a change is not proven until it has been built with the
compiler that ships.** sentinel targets C++20 because poky zeus has GCC 9.2, whose C++20
support is incomplete — a defaulted `operator==` compiles on your host and with the GCC 11.1
toolchain and *fails* on 9.2. "It builds on my machine" is a statement about your machine.

---

## 7. Reviewing code — what to actually look for

In priority order. Most reviews spend their time at the bottom of this list, which is
backwards.

1. **Does it lie?** A stub returning plausible-looking data, a fake signature, an invented
   measurement, a silent fallback to a less-secure path. This is the only category that is
   never acceptable regardless of deadline.
2. **What happens on the error path?** Not the happy path — that was tested. Is the error
   swallowed? Does the message name the resource? Does a failure leave a half-configured
   device?
3. **Ownership and lifetime.** Who frees this? Can this view outlive its buffer? Is a
   callback invoked with a lock held? Is a reference used where absence is possible?
4. **Is the fix at the root?** If it patches one caller, grep the others — they are probably
   broken the same way. One guard in the shared function beats nine at the call sites.
5. **Could a type have prevented this?** The best review comment is not "add a check", it is
   "make this state unrepresentable". Reference vs pointer, `enum class` vs `int`, a
   builder that derives its flags instead of accepting them.
6. **Does the test fail if the logic breaks?** Read the assertions, not the count.
7. *Then* naming, formatting, style — which the formatter should already have handled.

### How to write the comment

- Ask, do not instruct, when you might be missing context: *"what happens if `objects_` is
  null here?"* beats *"add a null check"* — sometimes the answer is "it cannot be, and
  here's why", and you have learned something.
- Say which comments are blocking and which are preferences. "nit:" is a real word and it
  saves arguments.
- Approve with a note rather than blocking on taste. Reviews that block on style train people
  to stop asking for review.

### Reviewing your own diff

Read it once as a stranger before you send it. Half the comments you would have received,
you will find yourself — and the other half arrive faster because the reviewer is not
distracted by the obvious ones.

---

## 8. Sizing the effort

Not everything deserves the same rigour. The judgement of *how much* is itself senior
behaviour.

| Change | What it needs |
|---|---|
| Typo, log wording, rename | build passes |
| Local refactor, no behaviour change | existing suite green |
| New logic with a branch or a loop | one test that fails if the logic breaks |
| Parsing, protocol, byte layout | table-driven tests including malformed input |
| Anything touching money, keys, permissions, or safety | tests, adversarial cases, and a second reader |
| New hardware backend | host-testable logic split out, plus honest notes on what has never run on real hardware |

That last row matters. sentinel keeps `docs/notes.md` recording exactly which code has never
touched silicon:

> The `Se05xTpm` backend has been **compile-checked only**. It has never run against real
> silicon. The vendor call signatures were worked out from firmware-base's call sites, and
> that is where it will break first.

**Writing down what you have not verified is a senior habit.** It costs you nothing and it
stops someone else from betting a release on your untested code. Confidence you have not
earned is the most expensive thing you can put in a commit message.

---

## Interview framing

*"Tell me about your testing approach."* — the weak answer talks about coverage percentages.

> "I split code so the decision-making part has no I/O in it, then test that hard. On a USB
> gadget I worked on, the descriptor assembly was pulled into its own file with no file
> descriptors — six unit tests pin the byte layout, including the endpoint declaration order,
> because swapping two descriptors silently reverses the data direction with no error
> anywhere. The I/O half stays thin and gets exercised on hardware. And for any regression
> test I run it against the unfixed code first and watch it fail — otherwise I don't know
> it tests anything. That team had shipped a test that kept passing after the method under
> test was gutted, which is what convinced me."

Then be ready for *"what have you shipped that you weren't sure about?"* — the honest,
specific answer ("this backend is compile-checked only, here's the note I left and where I
think it breaks first") reads as seniority. "I test everything thoroughly" reads as
inexperience.
