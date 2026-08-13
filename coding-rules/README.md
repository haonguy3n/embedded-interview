# Coding rules — how to write code seniors approve

Two developers ship the same feature with the same behaviour. One writes code a reviewer
approves in five minutes; the other writes code that needs a meeting. This section is about
that gap — judgement, not syntax.

Everything here is drawn from two real embedded C++ trees, so every rule has a file behind
it. Cite the file; concrete beats abstract in a review and in an interview.

| Short name | Path | Character |
|---|---|---|
| **sentinel** | `~/Projects/embedded-base` | small, strict, errors-as-values, ~290 files, rules written down and grep-enforced |
| **firmware-base** | `~/Projects/firmware-base` | large, exceptions, ~9000 files, decades of history, house style guide |

They **disagree** on error handling, naming and failing construction. That is the most useful
thing about the pairing: where two serious teams diverge, you learn that a rule has a reason
rather than a preference — and you learn to ask for the reason.

## Files

| File | Covers |
|---|---|
| [functions-and-classes.md](functions-and-classes.md) | **when to extract a function, when something deserves to be a class, when an interface earns its keep**, composition vs inheritance, backend selection without `#ifdef`, how big is too big |
| [readable-code.md](readable-code.md) | naming conventions and why consistency beats preference, the comment policy that bans comments in function bodies, guard clauses, `const`/`explicit`/`override`/`[[nodiscard]]`, header hygiene, a pre-PR checklist |
| [errors-and-ownership.md](errors-and-ownership.md) | exceptions vs error values and how to choose, `Expected<T>` internals, static factory vs two-phase init, RAII, rule of 0/3/5, ownership in signatures, never faking a guarantee |
| [concurrency-and-resources.md](concurrency-and-resources.md) | the fd-driven event loop, where locks go, never calling out while locked, `atomic` vs mutex vs `volatile`, queue depth and backpressure, fd ownership, ordering bugs that produce no error |
| [testing-and-review.md](testing-and-review.md) | testing the part with no hardware in it, why a test that cannot fail is worse than none, contract vs implementation, watchdogs, sanitizers, what to look for in review and in what order |
| [module-and-api-design.md](module-and-api-design.md) | dependency direction and layering, board facts as data, what belongs in a public header, DRY with real bug stories, making the wrong thing unrepresentable, the build as design, deciding what *not* to build |

## The short version

If you remember six things:

1. **Separate deciding from doing.** Pure logic that returns a value is testable; code that
   touches the world is not. Push I/O to the edges. This one move unlocks most of the rest.
2. **A class needs an invariant.** If making the fields public and the methods free functions
   would break nothing, it was never a class.
3. **An interface needs a second implementation.** One implementation behind an interface is
   a file you open twice to read one function.
4. **Never fake a guarantee.** A stub that returns a plausible signature, score, or
   measurement is worse than a hard failure — it makes the caller believe something untrue.
5. **Prefer a type that cannot express the bug over a check that catches it.** Reference
   means required, pointer means optional; pick the one that tells the truth.
6. **Say what you have not verified.** Untested cross-compiles, backends that have never run
   on silicon, shortcuts with a known ceiling. Confidence you have not earned is the most
   expensive thing in a commit message.

## Related

- [../cpp/oop.md](../cpp/oop.md) — vtables, virtual destructors, rule of 0/3/5, SOLID as
  interview answers
- [../cpp/cpp-modern.md](../cpp/cpp-modern.md) — RAII, smart pointers, move semantics
- [../behavioral-and-design.md](../behavioral-and-design.md) — system design prompts and the
  "hardest bug" structure
