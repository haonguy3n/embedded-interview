# 8. String to Integer (atoi)

**Difficulty:** Medium · **Pattern:** Parsing / state machine / saturation · **Link:** [LeetCode 8](https://leetcode.com/problems/string-to-integer-atoi/)

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Problem
Convert a string to a 32-bit signed integer the way a lenient C `atoi` would: skip leading spaces, accept one optional
`+` or `-`, read digits until the first non-digit, and clamp the result to `[INT_MIN, INT_MAX]` if it is too large.
No digits means 0. Example: `"   -42abc" -> -42`, `"91283472332" -> 2147483647`, `"words 987" -> 0`.

## Key insight
- It is a tiny state machine: WHITESPACE -> SIGN -> DIGITS -> STOP. Anything unexpected ends parsing.
- Accumulate as a **negative** number (the negative range is one larger), or accumulate positive with a pre-check.
  Here: accumulate magnitude in `int` with the pre-check `r > (INT_MAX - d) / 10`, and on overflow saturate to
  `INT_MAX` or `INT_MIN` by sign. `INT_MIN`'s magnitude is `INT_MAX + 1`, so it always takes the saturation path.
- Once saturated you can stop reading digits - more digits cannot bring it back in range.

## Solution (C++, LeetCode signature)
```cpp
#include <cassert>
#include <climits>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <string>

class Solution {
public:
    int myAtoi(std::string s) {
        size_t i = 0, n = s.size();
        while (i < n && s[i] == ' ') ++i;
        bool neg = false;
        if (i < n && (s[i] == '+' || s[i] == '-')) neg = (s[i++] == '-');
        int r = 0;  // magnitude, 0..INT_MAX
        while (i < n && s[i] >= '0' && s[i] <= '9') {
            const int d = s[i++] - '0';
            if (r > (INT_MAX - d) / 10) return neg ? INT_MIN : INT_MAX;  // saturate
            r = r * 10 + d;
        }
        return neg ? -r : r;  // -r is safe: r <= INT_MAX
    }
};
```

## Embedded variant
Parsing a config or protocol field from an untrusted buffer (UART command, BLE characteristic, key=value config in
flash): pointer + length (no NUL assumption), explicit error codes instead of silent 0, caller-supplied range, and
reports how many bytes were consumed so the caller can continue tokenizing. No locale, no `errno`, no heap.
```cpp
enum class ParseErr : uint8_t { Ok, NoDigits, OutOfRange, TrailingJunk };

struct ParseResult {
    int32_t value;     // saturated to [lo, hi] on OutOfRange
    size_t consumed;   // bytes used, including sign and leading spaces
    ParseErr err;
};

// Strict: whole buffer must be [spaces][sign]digits. lo <= hi required.
inline ParseResult parse_i32(const char* p, size_t n, int32_t lo, int32_t hi) {
    size_t i = 0;
    while (i < n && p[i] == ' ') ++i;
    bool neg = false;
    if (i < n && (p[i] == '+' || p[i] == '-')) neg = (p[i++] == '-');
    // Accumulate as negative: range [INT32_MIN, 0] covers every magnitude including 2^31.
    int32_t acc = 0;
    bool overflow = false;
    const size_t first_digit = i;
    for (; i < n && static_cast<unsigned char>(p[i] - '0') <= 9; ++i) {
        const int32_t d = p[i] - '0';
        if (acc < (INT32_MIN + d) / 10) overflow = true;  // keep consuming digits, value is pinned
        else acc = acc * 10 - d;
    }
    if (i == first_digit) return {0, i, ParseErr::NoDigits};
    if (!neg && acc == INT32_MIN) overflow = true;  // "+2147483648": fits negated, not positive
    const int32_t v = overflow ? (neg ? INT32_MIN : INT32_MAX) : (neg ? acc : -acc);
    if (overflow || v < lo || v > hi) return {v < lo ? lo : (v > hi ? hi : v), i, ParseErr::OutOfRange};
    if (i != n) return {v, i, ParseErr::TrailingJunk};
    return {v, i, ParseErr::Ok};
}
```

## Complexity
- O(n) time, O(1) space; one pass, one multiply-add per digit.
- No allocation: note the LeetCode signature takes `std::string` by value (a copy); on device use a view.

## Pitfalls
- `"-2147483648"` must return INT_MIN exactly; `"2147483648"` saturates to INT_MAX. Accumulating as positive `int`
  needs the saturation path for INT_MIN; accumulating as negative handles it directly.
- Do not call `isdigit(c)` on a plain `char` with negative values (bytes >= 0x80) - UB. Use `c - '0'` cast to unsigned.
- Only the space character is skipped (LeetCode rule); `strtol` also skips tabs/newlines. Know which contract you have.
- `"+-12"`, `"-"`, `""`, `"  "` all return 0. `"00000123"` is 123 (leading zeros must not trigger overflow).
- `std::stoi` throws on overflow and on no digits - not usable with `-fno-exceptions` firmware builds.

## Interview angle (senior)
- Untrusted input is the #1 source of device CVEs. A senior answer distinguishes: *no digits* vs *out of range* vs
  *trailing junk*, returns them explicitly, and never reads past `n` (no `strlen` on a buffer that may lack a NUL).
- Follow-up: *why not `strtol`?* It needs NUL termination, uses `errno` (thread-local, often absent on bare metal),
  and pulls in locale code (flash size). `std::from_chars` (C++17) is the right standard tool: no locale, no throw,
  pointer+length, returns `errc::result_out_of_range` - but it does not accept `+` or leading spaces.
- Follow-up: *saturate or reject?* For a config value (e.g. sample rate) reject and keep the last good value; for a
  sensor reading, saturating may be acceptable. Say which and why.
- Follow-up: *fuzz it.* libFuzzer / AFL target on `parse_i32` with a differential oracle (`from_chars`) catches the
  boundary cases in seconds.

## Quick test
```cpp
// standalone: paste into a file with the Solution above and compile
// g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined test.cpp && ./a.out
static ParseResult P(const char* s, int32_t lo = INT32_MIN, int32_t hi = INT32_MAX) {
    return parse_i32(s, std::char_traits<char>::length(s), lo, hi);
}

int main() {
    Solution s;
    assert(s.myAtoi("42") == 42);
    assert(s.myAtoi("   -042") == -42);
    assert(s.myAtoi("1337c0d3") == 1337);
    assert(s.myAtoi("0-1") == 0);
    assert(s.myAtoi("words and 987") == 0);
    assert(s.myAtoi("") == 0 && s.myAtoi("   ") == 0 && s.myAtoi("-") == 0 && s.myAtoi("+-12") == 0);
    assert(s.myAtoi("2147483647") == INT_MAX && s.myAtoi("2147483648") == INT_MAX);
    assert(s.myAtoi("-2147483648") == INT_MIN && s.myAtoi("-2147483649") == INT_MIN);
    assert(s.myAtoi("-91283472332") == INT_MIN && s.myAtoi("00000000000012345") == 12345);

    ParseResult r = P("  -2147483648");
    assert(r.err == ParseErr::Ok && r.value == INT32_MIN && r.consumed == 13);
    r = P("2147483648");
    assert(r.err == ParseErr::OutOfRange && r.value == INT32_MAX);
    r = P("-99999999999999");
    assert(r.err == ParseErr::OutOfRange && r.value == INT32_MIN && r.consumed == 15);
    r = P("16000", 8000, 48000);
    assert(r.err == ParseErr::Ok && r.value == 16000);
    r = P("96000", 8000, 48000);
    assert(r.err == ParseErr::OutOfRange && r.value == 48000);
    r = P("12ms");
    assert(r.err == ParseErr::TrailingJunk && r.value == 12 && r.consumed == 2);
    assert(P("").err == ParseErr::NoDigits && P("-").err == ParseErr::NoDigits);
    const char raw[3] = {'7', '8', '9'};  // not NUL-terminated
    r = parse_i32(raw, 2, 0, 100);
    assert(r.err == ParseErr::Ok && r.value == 78);
    const char hi_byte[2] = {'5', static_cast<char>(0xB5)};
    assert(parse_i32(hi_byte, 2, 0, 100).err == ParseErr::TrailingJunk);
    puts("ok");
}
```
