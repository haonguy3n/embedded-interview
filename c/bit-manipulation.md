# Bit Manipulation & Embedded C Idioms

## Register access patterns
```c
#define BIT(n)          (1UL << (n))
#define SET(reg, m)     ((reg) |=  (m))
#define CLR(reg, m)     ((reg) &= ~(m))
#define TOGGLE(reg, m)  ((reg) ^=  (m))
#define TEST(reg, m)    (((reg) & (m)) != 0)

/* write a multi-bit field without disturbing neighbours */
#define FIELD(reg, mask, shift, val) \
    ((reg) = ((reg) & ~(mask)) | (((val) << (shift)) & (mask)))
```
Always use `1UL`/`1ULL`, never `1`, or you get UB at bit 31.

## The classics
```c
x & (x - 1)            // clears lowest set bit
x & -x                 // isolates lowest set bit
x | (x + 1)            // sets lowest clear bit
(x & (x - 1)) == 0     // power of two (plus x != 0)
__builtin_popcount(x)  // count set bits
__builtin_clz(x)       // leading zeros -> log2
__builtin_ctz(x)       // trailing zeros -> index of lowest set bit
```

## Count set bits — three ways
```c
int cnt_naive(uint32_t x){ int c=0; while(x){ c += x & 1; x >>= 1; } return c; }
int cnt_kern (uint32_t x){ int c=0; while(x){ x &= x-1; c++; } return c; }  // O(set bits)
// or a 16-entry nibble lookup table -> O(8), typical for MCUs without popcount
```

## Swap without temp / reverse bits
```c
a ^= b; b ^= a; a ^= b;             // fails if a and b alias! interview trap
uint32_t rev(uint32_t v) {
    v = (v >> 16) | (v << 16);
    v = ((v & 0xFF00FF00) >> 8) | ((v & 0x00FF00FF) << 8);
    v = ((v & 0xF0F0F0F0) >> 4) | ((v & 0x0F0F0F0F) << 4);
    v = ((v & 0xCCCCCCCC) >> 2) | ((v & 0x33333333) << 2);
    v = ((v & 0xAAAAAAAA) >> 1) | ((v & 0x55555555) << 1);
    return v;
}
```

## Byte swap / endian
```c
#define SWAP16(x) ((uint16_t)(((x) >> 8) | ((x) << 8)))
uint32_t be32(const uint8_t *p) {           // parse big-endian from a byte stream
    return ((uint32_t)p[0] << 24) | ((uint32_t)p[1] << 16) |
           ((uint32_t)p[2] << 8)  |  (uint32_t)p[3];
}
```
Parsing byte-by-byte is portable *and* alignment-safe. Prefer it to struct casting.

## Shifts — the traps
- `x >> n` on a **signed negative** value is implementation-defined (arithmetic in practice).
- Shift count `>= width` is **UB** (`x << 32` on uint32_t).
- Right-shift for divide only works for unsigned or non-negative signed.
- To extract a signed field: shift left to the top then arithmetic-shift right.

## Ring buffer (lock-free SPSC — the most-asked embedded design question)
```c
typedef struct {
    uint8_t buf[SIZE];              // SIZE must be a power of two
    volatile uint16_t head, tail;   // head: producer, tail: consumer
} rb_t;

static inline bool rb_put(rb_t *r, uint8_t c) {
    uint16_t next = (r->head + 1) & (SIZE - 1);
    if (next == r->tail) return false;      // full
    r->buf[r->head] = c;
    __atomic_store_n(&r->head, next, __ATOMIC_RELEASE);   // barrier: data before index
    return true;
}
static inline bool rb_get(rb_t *r, uint8_t *c) {
    if (r->tail == __atomic_load_n(&r->head, __ATOMIC_ACQUIRE)) return false;  // empty
    *c = r->buf[r->tail];
    r->tail = (r->tail + 1) & (SIZE - 1);
    return true;
}
```
Why power of two: `&` instead of `%`. Why one slot wasted: distinguishes full from empty
without a count. Single producer (ISR) + single consumer (main) needs **no lock** — only
a barrier. Multi-producer needs a critical section or CAS.

## Critical sections on Cortex-M
```c
static inline uint32_t irq_save(void) {
    uint32_t pm = __get_PRIMASK(); __disable_irq(); return pm;
}
static inline void irq_restore(uint32_t pm) { __set_PRIMASK(pm); }
```
Save/restore, never blind enable — you'd re-enable interrupts inside a nested section.
Keep it to a handful of instructions; it's added latency for every ISR in the system.

## Fixed-point arithmetic (no FPU)
```c
#define Q 16
typedef int32_t q16_t;
#define TO_Q(x)   ((q16_t)((x) * (1 << Q)))
#define MUL(a,b)  ((q16_t)(((int64_t)(a) * (b)) >> Q))   // widen or you overflow
#define DIV(a,b)  ((q16_t)((((int64_t)(a)) << Q) / (b)))
```
Round instead of truncate: add `1 << (Q-1)` before the shift.

## Circular timer arithmetic (tick rollover)
```c
if ((int32_t)(now - deadline) >= 0) fire();   // correct across wraparound
if (now >= deadline) fire();                  // BROKEN when the tick wraps
```
Unsigned subtraction wraps correctly; comparing absolute values does not.

## Debounce / edge detect
```c
static uint8_t hist;
hist = (hist << 1) | read_pin();
if (hist == 0x0F) pressed = true;      // 4 consecutive stable samples
uint32_t rising = ~prev & cur;         // edge detect on a whole port
```

## Useful GCC attributes in embedded
```c
__attribute__((packed))              // no padding (careful: unaligned)
__attribute__((aligned(32)))         // DMA buffers
__attribute__((section(".ccmram")))  // place in a specific memory
__attribute__((weak))                // default handler, overridable
__attribute__((noreturn))            // main loop, reset handler
__attribute__((interrupt))           // ISR prologue on some targets
__attribute__((always_inline))
```

See also: [c-basics.md](c-basics.md), [../embedded/interrupts.md](../embedded/interrupts.md)
