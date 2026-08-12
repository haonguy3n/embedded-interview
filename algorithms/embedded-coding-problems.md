# Coding Problems Specific to Embedded Interviews

These are the ones that actually get asked at the whiteboard for firmware/driver roles.
Write them in C, handle NULL, state the complexity, and mention allocation.

## 1. Set/clear/toggle/test a bit — and a bit field in a register
```c
reg |=  (1UL << n);
reg &= ~(1UL << n);
reg ^=  (1UL << n);
bool set = (reg >> n) & 1UL;
/* write a field without disturbing others */
reg = (reg & ~(MASK)) | ((val << SHIFT) & MASK);
```
Follow-up: "why `1UL`?" (UB at bit 31 with `int`). "Why not a bitfield struct?"
(layout is implementation-defined; the compiler may do byte-wide RMW on a 32-bit register.)

## 2. Swap two bits / count bits / reverse bits
See [../c/bit-manipulation.md](../c/bit-manipulation.md). `x & (x-1)` clears the lowest set
bit → Brian Kernighan's popcount is O(number of set bits).

## 3. Check endianness, swap byte order
```c
bool little(void) { uint16_t x = 1; return *(uint8_t *)&x; }
uint32_t bswap32(uint32_t v) {
    return (v >> 24) | ((v >> 8) & 0xFF00) | ((v << 8) & 0xFF0000) | (v << 24);
}
```

## 4. Implement `memcpy` / `memmove` / `strlen` / `strcpy` / `atoi` / `itoa`
```c
void *my_memmove(void *d, const void *s, size_t n) {
    unsigned char *dp = d; const unsigned char *sp = s;
    if (dp == sp || n == 0) return d;
    if (dp < sp) while (n--) *dp++ = *sp++;
    else { dp += n; sp += n; while (n--) *--dp = *--sp; }   // overlap: copy backward
    return d;
}
int my_atoi(const char *s) {
    while (*s == ' ') s++;
    int sign = (*s == '-') ? (s++, -1) : (*s == '+' ? (s++, 1) : 1);
    long v = 0;
    while (*s >= '0' && *s <= '9') {
        v = v * 10 + (*s++ - '0');
        if (sign * v > INT_MAX) return INT_MAX;             // saturate, don't overflow
        if (sign * v < INT_MIN) return INT_MIN;
    }
    return (int)(sign * v);
}
```
The point of these is edge cases: NULL, n==0, overlap, overflow, missing NUL terminator.

## 5. Circular/ring buffer
The single most-asked embedded design question — see
[../c/bit-manipulation.md](../c/bit-manipulation.md) for the lock-free SPSC version.
Be ready to discuss: full vs empty disambiguation (waste a slot, or keep a count, or use
free-running indices and mask on access), power-of-two sizing, ISR/main safety, and
overwrite-oldest vs reject-new policy.

## 6. Fixed-size memory pool allocator
See [../c/memory-management.md](../c/memory-management.md). O(1) alloc/free, no
fragmentation, deterministic — the answer to "why don't you use `malloc` in firmware?"

## 7. Debounce a button
```c
/* sample every 5 ms; require 4 consecutive equal reads */
static uint8_t hist;
hist = (uint8_t)((hist << 1) | read_pin());
if ((hist & 0x0F) == 0x0F) state = PRESSED;
else if ((hist & 0x0F) == 0x00) state = RELEASED;
```
Follow-ups: hardware RC filter vs software; why not a delay loop in the ISR;
how to detect long-press and double-click (a small state machine + timestamps).

## 8. Implement a software timer list
Sorted linked list or a **timer wheel**; store *relative* deltas so only the head needs
decrementing, or store absolute expiry and compare with the rollover-safe
`(int32_t)(now - deadline) >= 0`. Follow-up: what happens on tick overflow (this is the
real question).

## 9. State machine for a serial protocol
```c
typedef enum { WAIT_SOF, LEN, PAYLOAD, CRC_HI, CRC_LO } st_t;
void feed(uint8_t b) {                                 // called per byte, never blocks
    switch (st) {
    case WAIT_SOF: if (b == 0xAA) { st = LEN; idx = 0; } break;
    case LEN:      len = b; st = len ? PAYLOAD : CRC_HI; break;
    case PAYLOAD:  buf[idx++] = b; if (idx == len) st = CRC_HI; break;
    case CRC_HI:   crc = b << 8; st = CRC_LO; break;
    case CRC_LO:   crc |= b; if (crc == crc16(buf, len)) deliver(buf, len); st = WAIT_SOF; break;
    }
}
```
Mention: bounds-check `len` against `sizeof buf` (this is the security question), a timeout
to reset a half-received frame, and table-driven vs switch-based FSM.

## 10. CRC / checksum
Know that CRC beats a sum (detects burst errors and reordering), that CRC-8/16/32 are
table-driven (256-entry table, 256 or 1024 bytes of flash) or bitwise (slower, no table),
and that "which polynomial" matters for interop. Have the bitwise version ready:
```c
uint16_t crc16_ccitt(const uint8_t *p, size_t n) {
    uint16_t crc = 0xFFFF;
    while (n--) {
        crc ^= (uint16_t)*p++ << 8;
        for (int i = 0; i < 8; i++) crc = (crc & 0x8000) ? (crc << 1) ^ 0x1021 : crc << 1;
    }
    return crc;
}
```

## 11. Read/write a 16-bit register over I2C (pseudo-code on a whiteboard)
```c
int reg_read16(uint8_t addr, uint8_t reg, uint16_t *out) {
    uint8_t rx[2];
    if (i2c_write(addr, &reg, 1, /*stop=*/false)) return -1;   // repeated START
    if (i2c_read(addr, rx, 2)) return -1;
    *out = ((uint16_t)rx[0] << 8) | rx[1];                     // big-endian device
    return 0;
}
```
They're checking: repeated START, error propagation, endianness, no blocking forever
(timeout), and whether you invent a magic delay.

## 12. Moving average / IIR filter without floats
```c
/* exponential moving average, alpha = 1/16, Q0 integers */
avg += (sample - avg) >> 4;
/* boxcar with a ring buffer: subtract the leaving sample, add the entering one — O(1) */
sum += sample - win[i]; win[i] = sample; i = (i + 1) & (N - 1); out = sum / N;
```
Follow-up: rounding bias of `>>`, overflow of `sum` (size it: `N * max_sample`), and
median filter for spike rejection.

## 13. Fixed-point multiply/divide, and map an ADC reading to engineering units
```c
/* 12-bit ADC, 3.3 V ref, output in millivolts, no float */
uint32_t mv = ((uint32_t)raw * 3300u) / 4095u;      // check the intermediate fits!
```
Say the intermediate-overflow check out loud; that's the whole point of the question.

## 14. Detect a stuck/unchanging sensor, or a plausibility check
Range check, rate-of-change limit, cross-check against a second sensor, and a
"has not changed in N samples" counter. Safety-relevant roles love this question.

## 15. Reverse the words in a sentence in place / rotate an array
Reverse the whole thing, then reverse each word (or each part) — O(n) time, O(1) space.
Same trick rotates an array by k: reverse(0,n-1), reverse(0,k-1), reverse(k,n-1).

## 16. "Write a function that returns the number of set bits in a 1 GB file"
Streaming + a 256-entry lookup table, chunked reads, and a note that it's I/O bound.
They want to see you not `malloc(1<<30)`.

See also: [leetcode-patterns.md](leetcode-patterns.md), [../c/pointers.md](../c/pointers.md),
[../c/c-basics.md](../c/c-basics.md)
