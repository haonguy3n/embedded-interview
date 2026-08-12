# C Basics / Language Trivia Interviewers Actually Ask

## Storage classes
| Keyword | Lifetime | Linkage | Where |
|---|---|---|---|
| (auto) local | block | none | stack/register |
| `static` local | program | none | `.data`/`.bss` |
| `static` global/fn | program | internal (file only) | `.data`/`.bss`/`.text` |
| `extern` | program | external | declared here, defined elsewhere |
| `register` | block | none | hint, ignored today; you can't take `&` |

`static` has two unrelated meanings: **persist** (locals) and **hide** (file scope).
In embedded, `static` on file-scope functions lets the compiler inline/drop them.

## Q: `const` vs `#define` vs `enum`
- `#define` — preprocessor, no type, no scope, no debug symbol, can be undef'd.
- `const` — typed, scoped, visible in debugger. In C it is *not* a compile-time constant
  (can't size an array with it in C89; VLA in C99). In C++ it is.
- `enum` — typed-ish integer constant, works as an array size and in `case` labels.

## Q: What does `volatile` mean? Give three real uses
Compiler must not cache the object in a register, elide, or reorder accesses to it.
1. Memory-mapped hardware register.
2. Variable modified by an ISR and read by main loop.
3. Variable modified by another thread / `setjmp`-clobbered.

```c
volatile bool flag;      // set in ISR
while (!flag) { }        // without volatile the compiler hoists the load -> hangs
```
Not a substitute for atomicity or barriers. `flag++` from an ISR and main is still racy.

## Q: `const volatile` — nonsense?
No: a read-only hardware status register. You can't write it, but it changes on its own.

## Q: Bitfields — use them?
```c
struct { unsigned en:1; unsigned mode:3; } cfg;
```
Portable-ish for packing, **not** for hardware register maps: bit order, padding,
and the size of the access are implementation-defined, and the compiler may do a
read-modify-write byte access on a register that needs a 32-bit write. Prefer explicit
masks/shifts for MMIO.

## Q: Struct padding / alignment
```c
struct A { char c; int i; char d; };   // sizeof == 12 on 32/64-bit ARM/x86
struct B { int i; char c; char d; };   // sizeof == 8
```
Each member is aligned to its natural alignment; the struct is padded to a multiple of
its strictest member's alignment (so arrays stay aligned). Reorder members
largest→smallest to shrink. `#pragma pack(1)` / `__attribute__((packed))` removes padding
but creates unaligned members — can fault on ARM and is slower. `offsetof()` from
`<stddef.h>`.

## Q: Integer promotion gotchas
```c
if (-1 < sizeof(int)) ...        // FALSE: -1 converts to huge size_t
char c = 200; c += 100;          // implementation-defined / overflow
uint8_t a=0xFF, b=0xFF;
uint16_t r = a * b;              // a,b promoted to int -> 65025, fits, ok
uint32_t x = 1 << 31;            // UB (1 is int); use 1u << 31
```
Rules: anything smaller than `int` is promoted to `int` in arithmetic. Then the usual
arithmetic conversions push toward the larger/unsigned type. Signed overflow is UB;
unsigned wraps.

## Q: `i = i++ + ++i;` — what's the value?
Undefined behavior (unsequenced modification). The right answer in an interview is
"UB, and I'd reject it in review", not a number.

## Q: `sizeof` trivia
```c
sizeof(char) == 1;                 // by definition, even if CHAR_BIT == 16
sizeof('a') == sizeof(int);        // in C!   == 1 in C++
int a[10]; f(a) -> sizeof == 8;    // decayed
sizeof is compile-time except for VLAs; side effects inside are NOT evaluated:
int i=0; sizeof(i++);              // i still 0
```
Array length macro: `#define ARRAY_SIZE(a) (sizeof(a)/sizeof((a)[0]))`
Linux kernel version adds a build error if `a` is a pointer.

## Q: Preprocessor
```c
#define SQR(x) ((x)*(x))          // parens everywhere or SQR(1+2) == 5
#define MAX(a,b) ((a)>(b)?(a):(b))// double evaluation: MAX(i++, j)
#define STR(x) #x                 // stringify
#define CAT(a,b) a##b             // token paste
do { ... } while (0)              // multi-statement macro that works before `else`
```
Include guards vs `#pragma once`. `#ifdef __cplusplus extern "C" {` in headers shared with C++.

## Q: `.text .data .bss .rodata` — what goes where?
- `.text` — code, `const` in flash on some targets
- `.rodata` — string literals, `const` data
- `.data` — initialized globals/statics (lives in RAM, **copied from flash at startup**)
- `.bss` — zero-initialized globals/statics (only reserves RAM, zeroed by startup code)
- heap and stack — RAM, typically growing toward each other
`size a.out` prints them. A big `.data` costs *both* flash and RAM; `.bss` costs only RAM.

## Q: Compilation stages
preprocess (`gcc -E`) → compile to asm (`-S`) → assemble to `.o` (`-c`) → link.
Linker resolves symbols, assigns addresses per the linker script, does relocation.
`nm`, `objdump -d`, `readelf -S`, `size`, `strip`, `addr2line`.

## Q: Declaration vs definition
Declaration introduces a name/type; definition allocates storage. You may declare many
times, define once (ODR). `extern int x;` decl, `int x;` def (tentative in C).

## Q: How do you write a header that is safe to include twice and from C++?
```c
#ifndef FOO_H
#define FOO_H
#ifdef __cplusplus
extern "C" {
#endif
...
#ifdef __cplusplus
}
#endif
#endif
```

## Q: `inline` vs macro
`inline` is typed, scoped, debuggable, evaluates args once. Macro is text. Use macros only
for things the language can't express (stringify, token paste, `container_of`).

## Q: What is `container_of` (kernel classic)?
```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```
Given a pointer to an embedded member, recover the enclosing struct. Basis of
kernel `list_head` intrusive lists.

## Q: Endianness — how do you detect it at runtime?
```c
int is_little(void) { uint16_t x = 1; return *(uint8_t *)&x; }
union { uint32_t i; uint8_t b[4]; } u = { .i = 1 };  // u.b[0]==1 -> little
```
Use `htons/htonl/ntohs/ntohl` (network = big endian) or `__builtin_bswap32`.
ARM is bi-endian, usually run little. Endianness matters for protocol buffers, not for
bitfield-free register access.

## Q: `strcpy` vs `strncpy` vs `strlcpy` vs `snprintf`
`strcpy` overflows. `strncpy` doesn't NUL-terminate on truncation and pads the whole
buffer with zeros (slow). `strlcpy` (BSD) truncates and terminates — the sane one.
Portable answer: `snprintf(dst, sizeof dst, "%s", src)`.

## Q: Write `memcpy`
```c
void *my_memcpy(void *d, const void *s, size_t n) {
    unsigned char *dp = d; const unsigned char *sp = s;
    while (n--) *dp++ = *sp++;
    return d;
}
```
Overlap → use `memmove` (copy backward when `d > s`). Real implementations copy
word-at-a-time after aligning, which is why they're 10x faster.

## Q: Recursion in embedded?
Avoid on small MCUs — unbounded stack. MISRA C forbids it. Use iteration or an explicit
bounded stack. Same reason `alloca`/VLAs are banned.

## Q: What's UB and why should you care?
Compilers assume UB never happens and delete your checks (`if (p+n < p)`, signed overflow
checks, null checks after a deref). Use `-fsanitize=undefined,address`, `-Wall -Wextra`,
`-Werror`, and static analysis (cppcheck, clang-tidy, MISRA).

See also: [pointers.md](pointers.md), [memory-management.md](memory-management.md),
[bit-manipulation.md](bit-manipulation.md)
