# Pointers

## Q: What is a pointer, physically?
A variable whose value is a memory address. Its *type* tells the compiler how many
bytes to read at that address and how pointer arithmetic scales.

```c
int  *p;      // p + 1 advances 4 bytes (sizeof(int))
char *c;      // c + 1 advances 1 byte
void *v;      // no arithmetic in ISO C (GCC allows, treats as char*)
```

## Q: Read these declarations
Rule: **right-left rule** — start at the identifier, go right, then left.

```c
int *p;              // pointer to int
int **pp;            // pointer to pointer to int
int p[10];           // array of 10 int
int *p[10];          // array of 10 pointers to int
int (*p)[10];        // pointer to array of 10 int
int *f();            // function returning pointer to int
int (*f)();          // pointer to function returning int
int (*f[5])(void);   // array of 5 function pointers
int *const p;        // const pointer to int      (p can't change)
const int *p;        // pointer to const int      (*p can't change)
const int *const p;  // both
```
`const int *p` == `int const *p`. Read `const` as applying to what's on its **left**,
unless nothing is on the left.

## Q: Array vs pointer — same thing?
No.
- `int a[10];` — `a` is 10 ints. `sizeof(a) == 40`. Symbol is the storage.
- `int *p;` — `p` is one pointer. `sizeof(p) == 8` (64-bit).
- In most expressions `a` *decays* to `&a[0]`. Not under `sizeof`, `&`, or string literal init.
- Function parameter `void f(int a[10])` is silently `void f(int *a)`. The 10 is a lie.
- `extern int a[];` in a file where it's defined as `int *a;` = undefined behavior, classic bug.

## Q: `&a` vs `a` for an array?
Same address, different type. `a` → `int*`, `&a` → `int(*)[10]`, so `a+1` moves 4 bytes,
`&a+1` moves 40 bytes.

## Q: What is a dangling pointer? Wild pointer? NULL pointer?
- **Wild** — uninitialized, points anywhere. `int *p; *p = 5;`
- **Dangling** — points to freed/out-of-scope memory. Fix: set to NULL after `free`.
- **NULL** — guaranteed not to point at any object. Deref = UB (usually SIGSEGV on Linux
  because page 0 is unmapped; on bare metal it may silently write to the vector table).

## Q: Function pointers — why do embedded people love them?
Jump tables, callbacks, ISR vectors, HAL abstraction without C++.

```c
typedef void (*isr_t)(void);
isr_t vector[64];

typedef struct {
    int  (*init)(void);
    int  (*read)(uint8_t reg, uint8_t *buf, size_t n);
} i2c_ops_t;   // poor man's vtable
```
Cost: indirect call defeats inlining and branch prediction; in flash-constrained parts
the table itself costs bytes. Check that the table is `const` so it lives in flash, not RAM.

## Q: `void *` — what's it for and what can't you do?
Generic storage (`malloc`, `memcpy`, `qsort` callbacks). Cannot dereference or do
arithmetic without casting. In C, `void*` converts implicitly to/from object pointers —
**do not cast the return of `malloc` in C** (it can hide a missing `<stdlib.h>`).
In C++ the cast is mandatory.

## Q: Pointer to function vs pointer to data — are they interchangeable?
Not portably. On Harvard-architecture MCUs (AVR, some DSPs) code and data are in
different address spaces. `void*` is only guaranteed to hold object pointers.
POSIX requires `dlsym` to work, so on Linux they're the same width in practice.

## Q: Explain `restrict`
A promise to the compiler: for the lifetime of the pointer, the object it points at is
accessed *only* through that pointer. Enables vectorization / removes reloads.

```c
void add(int *restrict d, const int *restrict a, const int *restrict b, int n);
```
Lying to it is UB. `memcpy` has restrict params; `memmove` does not — that's the difference.

## Q: `volatile` on a pointer — where does it go?
```c
volatile uint32_t *reg;         // pointee is volatile  <-- what you want for MMIO
uint32_t *volatile p;           // the pointer itself is volatile
volatile uint32_t *volatile p;  // both (pointer in a shared struct)
```
Typical register access:
```c
#define GPIO_ODR (*(volatile uint32_t *)0x40020014UL)
GPIO_ODR |= (1u << 5);
```
`volatile` guarantees the access happens and is not cached in a register or reordered
*relative to other volatile accesses*. It is **not** atomic and **not** a memory barrier
for DMA/multicore — you still need `__DMB()` / `atomic_*`.

## Q: Pointer arithmetic rules people get wrong
- Only defined within one array (and one-past-the-end). `&a[10]` is legal to form,
  illegal to deref.
- Subtracting two pointers yields `ptrdiff_t`, only valid inside the same array.
- Comparing unrelated pointers with `<` is UB (`==` is fine).
- Overflow of a pointer is UB, and compilers exploit it (`p + n < p` is optimized to false).

## Q: Alignment
Deref of a misaligned pointer is UB. On x86 it's slow; on ARMv7-M an unaligned
`LDM`/`STM` or a strongly-ordered device access faults (`UsageFault`). This is the
classic bug when casting a `uint8_t` network buffer to a struct pointer:

```c
uint8_t buf[64];
hdr_t *h = (hdr_t *)(buf + 1);   // BOOM on some cores
memcpy(&h, buf + 1, sizeof h);   // portable fix
```

## Q: Common interview one-liners
```c
char *s = "hello"; s[0] = 'H';   // UB — string literal is read-only (.rodata)
char  s[] = "hello"; s[0]='H';   // fine — array copy on stack

int a[5] = {1,2,3,4,5};
printf("%d", *(a+2));            // 3
printf("%d", 2[a]);              // 3 — a[2] == *(a+2) == *(2+a) == 2[a]

// swap without temp / with pointers
void swap(int *a, int *b) { int t=*a; *a=*b; *b=t; }
```

## Q: Why does this not work?
```c
void alloc(char *p) { p = malloc(10); }   // caller's pointer unchanged
void alloc(char **p){ *p = malloc(10); }  // correct
```
C is pass-by-value, always. To modify the caller's pointer you pass its address.

## Q: Reverse a string / linked list in place (asked constantly)
```c
void rev(char *s) {
    char *e = s + strlen(s) - 1;
    while (s < e) { char t = *s; *s++ = *e; *e-- = t; }
}

node_t *rev_list(node_t *h) {
    node_t *prev = NULL;
    while (h) { node_t *n = h->next; h->next = prev; prev = h; h = n; }
    return prev;
}
```

## Q: Detect a loop in a linked list
Floyd's tortoise/hare: slow +1, fast +2, they meet iff there's a cycle.
Start length: reset slow to head, advance both by 1, meeting point = cycle start.

See also: [memory-management.md](memory-management.md), [c-basics.md](c-basics.md)
