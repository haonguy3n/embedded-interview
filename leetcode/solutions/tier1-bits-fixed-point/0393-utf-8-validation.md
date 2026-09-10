# 393. UTF-8 Validation

**Difficulty:** Medium · **Pattern:** Bit fields / state machine over a byte stream · **Link:** [LeetCode 393](https://leetcode.com/problems/utf-8-validation/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
You receive a sequence of integers, each standing for one byte (only its low 8 bits matter). Decide whether the bytes
form a well-formed UTF-8 stream under the length rules: a lead byte announces a 1-4 byte character through its leading
1-bits, and every following byte of that character must look like `10xxxxxx`.
Example: `[197, 130, 1]` (`11000101 10000010 00000001`) -> true; `[235, 140, 4]` -> false (third byte is not `10xxxxxx`).

## Key insight
- The number of leading 1-bits of a lead byte *is* the sequence length: `0` -> 1 byte (ASCII), `2/3/4` -> that many
  bytes, `1` -> a stray continuation byte (invalid as a lead), `5+` -> invalid.
- `std::countl_one(uint8_t)` reads that field in one instruction (`CLZ` of the inverted byte).
- Keep one counter `need` = continuation bytes still expected. It is a two-state machine: "at a lead" or "inside a
  character". At the end, `need` must be 0 (no truncated character).

## Solution (C++, LeetCode signature)
```cpp
#include <bit>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <vector>

class Solution {
public:
    bool validUtf8(std::vector<int>& data) {
        int need = 0;  // continuation bytes still expected
        for (int v : data) {
            const auto b = static_cast<std::uint8_t>(v & 0xFF);
            if (need == 0) {
                const int len = std::countl_one(b);  // 0 = ASCII, 2..4 = lead of that length
                if (len == 1 || len > 4) return false;
                need = len == 0 ? 0 : len - 1;
            } else {
                if ((b & 0xC0) != 0x80) return false;  // must be 10xxxxxx
                --need;
            }
        }
        return need == 0;
    }
};
```

## Embedded variant
On a device the input is a raw `uint8_t*` from a UART/BLE/flash buffer, and "valid" should mean *strict* RFC 3629:
the LeetCode rules accept overlong encodings (`C0 80` for NUL), UTF-16 surrogates, and values above U+10FFFF, all of
which are security bugs in a real parser. Below: a strict one-code-point decoder with bounds checks, and - the same
"length lives in the top bits" idea - the unsigned LEB128 varint used by protobuf (ONNX model files) and many
packed telemetry formats.
```cpp
// Strict decode of one code point at p (precondition p < end). On success advances p and writes *cp.
inline bool utf8_next(const std::uint8_t*& p, const std::uint8_t* end, std::uint32_t* cp) {
    const std::uint8_t b0 = *p;
    const int len = std::countl_one(b0);
    if (len == 0) { *cp = b0; ++p; return true; }
    if (len == 1 || len > 4 || end - p < len) return false;       // stray continuation, bad lead, truncated
    std::uint32_t c = b0 & (0x7Fu >> len);                        // lead payload: 5, 4 or 3 bits
    for (int i = 1; i < len; ++i) {
        if ((p[i] & 0xC0) != 0x80) return false;
        c = (c << 6) | (p[i] & 0x3Fu);                             // 6 payload bits per continuation byte
    }
    static constexpr std::uint32_t kMin[5] = {0, 0, 0x80, 0x800, 0x10000};
    if (c < kMin[len] || c > 0x10FFFF || (c >= 0xD800 && c <= 0xDFFF)) return false;  // overlong/range/surrogate
    *cp = c;
    p += len;
    return true;
}

inline bool utf8_valid_strict(const std::uint8_t* p, std::size_t n) {
    const std::uint8_t* end = p + n;
    std::uint32_t cp;
    while (p < end)
        if (!utf8_next(p, end, &cp)) return false;
    return true;
}

// Unsigned LEB128: 7 payload bits per byte, MSB set = more bytes follow. Rejects truncation and > 32-bit values.
// On failure p is left partway through the field.
inline bool varint_u32(const std::uint8_t*& p, const std::uint8_t* end, std::uint32_t* out) {
    std::uint32_t v = 0;
    for (unsigned shift = 0; shift <= 28; shift += 7) {
        if (p == end) return false;
        const std::uint8_t b = *p++;
        if (shift == 28 && (b & 0xF0)) return false;  // 5th byte may carry only 4 bits and no continuation
        v |= static_cast<std::uint32_t>(b & 0x7Fu) << shift;
        if ((b & 0x80) == 0) { *out = v; return true; }
    }
    return false;  // unreachable: the shift == 28 check already rejected a continuation bit
}
```

## Complexity
- O(n) time, O(1) space; each byte is examined once. The LeetCode input spends 4 bytes (`int`) per data byte - a
  `uint8_t*` interface moves 4x less memory.
- Strict decoder: a few ALU ops per byte; ASCII fast path is one compare. Production validators (simdutf) process
  16-64 bytes per instruction with SIMD lookup tables, but the scalar state machine is what you write in an interview.

## Pitfalls
- Using the whole `int` instead of the low 8 bits (`v & 0xFF`).
- Treating `10xxxxxx` as a lead byte: `countl_one == 1` must be rejected.
- Forgetting the final `need == 0` check - a truncated last character must fail.
- Reading past the buffer: check `end - p >= len` before touching continuation bytes.
- Overlong forms (`C0 80`, `E0 80 80`), surrogates (`ED A0 80`) and `F4 90 80 80` (> U+10FFFF) pass the LeetCode rules
  but must fail in production; overlong `/` (`C0 AF`) is a classic path-traversal filter bypass.
- `countl_one` on a signed `char` promotes to `int` first - convert to `uint8_t` before calling it.

## Interview angle (senior)
- Variable-length bit-field decoding is everywhere on the edge: protobuf/ONNX varints, packed int4/int2 weight nibbles,
  Huffman/entropy-coded weights, sensor frames with length headers, and CAN/BLE payloads. The pattern is always:
  read a header field from fixed bit positions, bounds-check, then consume payload bits with shift/mask.
- Follow-up: *the buffer arrives in DMA chunks and a character spans two chunks?* Keep the decoder state (`need`, partial
  code point) across calls - the LeetCode `need` counter is exactly that resumable state.
- Follow-up: *why reject overlongs?* Different components must agree on one canonical encoding; otherwise a validator
  and a consumer can see different strings (security boundary).
- Follow-up: *how do you unpack two int4 weights per byte?* `lo = int8_t(b << 4) >> 4; hi = int8_t(b) >> 4;` - sign
  extension via arithmetic shift (defined in C++20), same shift/mask discipline as here.

## Quick test
```cpp
// standalone: paste into a file with the Solution + Embedded variant above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
#include <cassert>
int main() {
    Solution s;
    std::vector<int> a{197, 130, 1}, b{235, 140, 4}, c{}, d{0xF0, 0x90, 0x80}, e{0x80}, f{0xF8, 0x80, 0x80, 0x80, 0x80};
    std::vector<int> g{0x1C5, 0x182, 0x101}, h{0xC0, 0x80};
    assert(s.validUtf8(a));
    assert(!s.validUtf8(b));
    assert(s.validUtf8(c));
    assert(!s.validUtf8(d));   // truncated 4-byte sequence
    assert(!s.validUtf8(e));   // stray continuation byte
    assert(!s.validUtf8(f));   // 5-byte lead
    assert(s.validUtf8(g));    // only the low 8 bits count
    assert(s.validUtf8(h));    // overlong NUL: accepted by LeetCode's rules...

    const std::uint8_t overlong[] = {0xC0, 0x80}, surrogate[] = {0xED, 0xA0, 0x80}, big[] = {0xF4, 0x90, 0x80, 0x80};
    assert(!utf8_valid_strict(overlong, 2) && !utf8_valid_strict(surrogate, 3) && !utf8_valid_strict(big, 4));  // ...not here
    const std::uint8_t ok[] = {'h', 0xC3, 0xA9, 0xE2, 0x82, 0xAC, 0xF0, 0x9F, 0x98, 0x80};  // "h", U+00E9, U+20AC, U+1F600
    assert(utf8_valid_strict(ok, sizeof ok) && utf8_valid_strict(ok, 0) && !utf8_valid_strict(ok, 5));
    const std::uint8_t* p = ok + 3;
    std::uint32_t cp = 0;
    assert(utf8_next(p, ok + sizeof ok, &cp) && cp == 0x20AC && p == ok + 6);

    const std::uint8_t v1[] = {0x96, 0x01}, v2[] = {0xFF, 0xFF, 0xFF, 0xFF, 0x0F}, v3[] = {0xFF, 0xFF, 0xFF, 0xFF, 0x1F}, v4[] = {0x80};
    std::uint32_t val = 0;
    const std::uint8_t* q = v1;
    assert(varint_u32(q, v1 + 2, &val) && val == 150 && q == v1 + 2);  // protobuf docs' classic example
    q = v2; assert(varint_u32(q, v2 + 5, &val) && val == 0xFFFFFFFFu);
    q = v3; assert(!varint_u32(q, v3 + 5, &val));   // overflows 32 bits
    q = v4; assert(!varint_u32(q, v4 + 1, &val));   // truncated
    puts("ok");
}
```
