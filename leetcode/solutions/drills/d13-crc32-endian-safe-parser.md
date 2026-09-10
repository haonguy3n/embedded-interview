# D13. CRC-32 and an Endian-Safe Tensor Blob Parser

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
1. Implement CRC-32 (IEEE 802.3 / zlib / PNG: reflected polynomial `0xEDB88320`, init and final XOR
   `0xFFFFFFFF`) both bit-by-bit and with a 256-entry table generated at compile time. The standard check value
   `crc32("123456789")` must be `0xCBF43926`.
2. Parse a tensor blob (a weight file received over UART/BLE, read from external flash, or an OTA model chunk) from
   an untrusted byte buffer: portable across endianness and alignment, every read bounds-checked, every header field
   validated, payload CRC verified. Report failures as an `enum class`, no exceptions.

## Constraints / assumptions
- Wire format (little-endian, 32-byte header, payload follows):

| Offset | Size | Field | Rule |
|---|---|---|---|
| 0 | 4 | magic `"TNSR"` | exact |
| 4 | 2 | version | `== 1` |
| 6 | 1 | dtype | int8=0, int16=1, float32=2, int32=3 |
| 7 | 1 | ndim | 1..4 |
| 8 | 16 | dims[4] (u32) | used dims `>= 1`, unused dims `== 0` |
| 24 | 4 | payload_bytes | `== prod(dims) * elem_size`, no overflow |
| 28 | 4 | crc32 | CRC-32 of the payload |
| 32 | n | payload | must be fully present |

- Input is hostile: any length (including 0 / `nullptr`), any bytes. The parser must never read out of bounds.
- Zero-copy: on success, the view points into the caller's buffer.
- Trailing bytes after the payload are allowed (concatenated blobs); a strict variant would reject them.

## Approach
**CRC-32.** Reflected CRC processes LSB first: XOR the byte into the low bits of the register, then 8 times
"shift right, XOR the polynomial if the bit shifted out was 1" (done branch-free with `poly & -(crc & 1)`).
The table version precomputes those 8 steps for every byte value: `crc = (crc >> 8) ^ T[(crc ^ byte) & 0xFF]`,
one lookup per byte. The table is `constexpr`, so it is computed by the compiler and lands in `.rodata` (flash);
`static_assert`s check the standard vector and the streaming property at compile time.

**Why byte shifts, not `reinterpret_cast` or a packed struct overlay:**
- *Alignment*: the header can start at any address in a receive buffer; an unaligned `uint32_t` load is UB in C++
  and faults on Cortex-M0 (and for `LDRD/LDM` on M3/M4).
- *Strict aliasing*: reading a `uint8_t` buffer through a `uint32_t*` is UB; the optimizer may reorder or drop reads.
- *Padding*: a struct's layout (padding after `uint8_t ndim`, etc.) is the compiler's choice; `#pragma pack`
  is non-standard and generates slow byte-wise code anyway.
- *Endianness*: `b0 | b1 << 8 | ...` means little-endian on every host by definition. GCC/Clang recognise the
  pattern and emit a single load (plus `REV` on a big-endian target). `memcpy` + `std::byteswap` is the other
  portable option.

**Validation order.** Bounds first (every read goes through `ByteReader`, whose check is `n - pos < k`, which can't
wrap, unlike `pos + k > n`), magic early (cheap rejection of garbage), then semantic checks, then the size
product with an overflow check *before* each multiply, then the payload range, and the CRC last (the only O(n) step).

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d13.cpp && ./a.out
#include <array>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <string_view>
#include <vector>

// ============================================================ CRC-32 (IEEE 802.3, zlib, PNG)
// Reflected polynomial 0xEDB88320, init 0xFFFFFFFF, final XOR 0xFFFFFFFF.
constexpr std::uint32_t kPoly = 0xEDB88320u;

template <typename Byte>
constexpr std::uint32_t crc32_bitwise(const Byte* p, std::size_t n) {
    std::uint32_t crc = 0xFFFFFFFFu;
    for (std::size_t i = 0; i < n; ++i) {
        crc ^= static_cast<std::uint8_t>(p[i]);
        for (int k = 0; k < 8; ++k) crc = (crc >> 1) ^ (kPoly & (0u - (crc & 1u)));  // branch-free
    }
    return ~crc;
}

constexpr std::array<std::uint32_t, 256> make_crc_table() {
    std::array<std::uint32_t, 256> t{};
    for (std::uint32_t i = 0; i < 256; ++i) {
        std::uint32_t c = i;
        for (int k = 0; k < 8; ++k) c = (c >> 1) ^ (kPoly & (0u - (c & 1u)));
        t[i] = c;
    }
    return t;
}
inline constexpr auto kCrcTable = make_crc_table();   // 1 KiB, computed at compile time -> flash

// Streaming form: pass the previous return value to continue; start with crc = 0.
template <typename Byte>
constexpr std::uint32_t crc32_update(std::uint32_t crc, const Byte* p, std::size_t n) {
    crc = ~crc;
    for (std::size_t i = 0; i < n; ++i)
        crc = (crc >> 8) ^ kCrcTable[(crc ^ static_cast<std::uint8_t>(p[i])) & 0xFFu];
    return ~crc;
}

constexpr std::string_view kCheck = "123456789";
static_assert(crc32_bitwise(kCheck.data(), kCheck.size()) == 0xCBF43926u);
static_assert(crc32_update(0, kCheck.data(), kCheck.size()) == 0xCBF43926u);
static_assert(crc32_update(crc32_update(0, "1234", 4), "56789", 5) == 0xCBF43926u);  // streaming

// ============================================================ tensor blob parser
// Little-endian on the wire, 32-byte header, payload follows:
//   0 magic "TNSR" | 4 u16 version=1 | 6 u8 dtype | 7 u8 ndim (1..4) | 8 u32 dims[4] (unused = 0)
//  24 u32 payload_bytes | 28 u32 crc32(payload) | 32 payload...
enum class ParseError : std::uint8_t {
    Ok, Truncated, BadMagic, BadVersion, BadDtype, BadRank, BadDim, SizeOverflow, SizeMismatch, CrcMismatch
};
enum class DType : std::uint8_t { Int8 = 0, Int16 = 1, Float32 = 2, Int32 = 3 };

struct TensorView {
    DType dtype{};
    std::uint8_t ndim = 0;
    std::uint32_t dims[4] = {};
    const std::uint8_t* data = nullptr;   // points into the caller's buffer (zero-copy)
    std::uint32_t bytes = 0;
};

inline constexpr std::uint32_t kMagic = 0x52534E54u;  // bytes 'T','N','S','R' read as LE u32
inline constexpr std::size_t kHeaderSize = 32;

// Bounds-checked cursor. Invariant: pos <= size, so `size - pos` never underflows.
class ByteReader {
public:
    ByteReader(const std::uint8_t* p, std::size_t n) : p_(p), n_(n) {}
    bool u8(std::uint8_t& v) {
        if (n_ - pos_ < 1) return false;
        v = p_[pos_++];
        return true;
    }
    bool le16(std::uint16_t& v) {
        if (n_ - pos_ < 2) return false;
        v = static_cast<std::uint16_t>(p_[pos_] | (p_[pos_ + 1] << 8));
        pos_ += 2;
        return true;
    }
    bool le32(std::uint32_t& v) {   // shifts define the byte order, independent of the host's
        if (n_ - pos_ < 4) return false;
        v = std::uint32_t{p_[pos_]} | std::uint32_t{p_[pos_ + 1]} << 8 |
            std::uint32_t{p_[pos_ + 2]} << 16 | std::uint32_t{p_[pos_ + 3]} << 24;
        pos_ += 4;
        return true;
    }
    bool bytes(std::size_t len, const std::uint8_t*& out) {
        if (n_ - pos_ < len) return false;   // no `pos + len > n` (that can wrap)
        out = p_ + pos_;
        pos_ += len;
        return true;
    }

private:
    const std::uint8_t* p_;
    std::size_t n_, pos_ = 0;
};

constexpr std::uint32_t elem_size(std::uint8_t dt) {
    switch (static_cast<DType>(dt)) {
        case DType::Int8: return 1;
        case DType::Int16: return 2;
        case DType::Float32:
        case DType::Int32: return 4;
    }
    return 0;   // unknown
}

[[nodiscard]] ParseError parse_tensor(const std::uint8_t* buf, std::size_t len, TensorView& out) {
    ByteReader r(buf, len);
    std::uint32_t magic = 0, payload = 0, crc = 0;
    std::uint16_t version = 0;
    std::uint8_t dtype = 0, ndim = 0;
    std::uint32_t dims[4];
    if (!r.le32(magic)) return ParseError::Truncated;
    if (magic != kMagic) return ParseError::BadMagic;           // fail fast on garbage
    if (!r.le16(version) || !r.u8(dtype) || !r.u8(ndim)) return ParseError::Truncated;
    for (auto& d : dims) if (!r.le32(d)) return ParseError::Truncated;
    if (!r.le32(payload) || !r.le32(crc)) return ParseError::Truncated;

    if (version != 1) return ParseError::BadVersion;
    const std::uint32_t es = elem_size(dtype);
    if (es == 0) return ParseError::BadDtype;
    if (ndim < 1 || ndim > 4) return ParseError::BadRank;
    std::uint32_t total = es;                                   // bytes = prod(dims) * elem_size
    for (std::uint8_t i = 0; i < 4; ++i) {
        if (i >= ndim) { if (dims[i] != 0) return ParseError::BadDim; continue; }
        if (dims[i] == 0) return ParseError::BadDim;
        if (total > UINT32_MAX / dims[i]) return ParseError::SizeOverflow;   // check BEFORE multiplying
        total *= dims[i];
    }
    if (total != payload) return ParseError::SizeMismatch;

    const std::uint8_t* data = nullptr;
    if (!r.bytes(payload, data)) return ParseError::Truncated;
    if (crc32_update(0, data, payload) != crc) return ParseError::CrcMismatch;

    out = TensorView{static_cast<DType>(dtype), ndim, {dims[0], dims[1], dims[2], dims[3]}, data, payload};
    return ParseError::Ok;
}

// ============================================================ tests
static void put_le(std::vector<std::uint8_t>& v, std::uint32_t x, int nbytes) {
    for (int i = 0; i < nbytes; ++i) v.push_back(static_cast<std::uint8_t>(x >> (8 * i)));
}

static std::vector<std::uint8_t> make_blob(std::uint8_t dtype, std::uint8_t ndim, std::array<std::uint32_t, 4> dims,
                                           std::uint32_t payload_bytes, std::size_t actual_payload) {
    std::vector<std::uint8_t> payload(actual_payload);
    for (std::size_t i = 0; i < actual_payload; ++i) payload[i] = static_cast<std::uint8_t>(i * 7 + 3);
    std::vector<std::uint8_t> v{'T', 'N', 'S', 'R'};
    put_le(v, 1, 2);
    v.push_back(dtype);
    v.push_back(ndim);
    for (auto d : dims) put_le(v, d, 4);
    put_le(v, payload_bytes, 4);
    put_le(v, crc32_update(0, payload.data(), payload.size()), 4);
    v.insert(v.end(), payload.begin(), payload.end());
    return v;
}

int main() {
    // CRC: table == bitwise on assorted lengths (incl. 0)
    std::uint8_t data[300];
    for (int i = 0; i < 300; ++i) data[i] = static_cast<std::uint8_t>(i * 131 + 17);
    for (std::size_t n = 0; n <= 300; ++n) assert(crc32_bitwise(data, n) == crc32_update(0, data, n));
    assert(crc32_update(0, data, 0) == 0);

    TensorView tv;
    auto good = make_blob(1, 3, {2, 3, 4, 0}, 2 * 3 * 4 * 2, 48);   // int16 [2,3,4]
    assert(good.size() == kHeaderSize + 48);
    assert(parse_tensor(good.data(), good.size(), tv) == ParseError::Ok);
    assert(tv.dtype == DType::Int16 && tv.ndim == 3 && tv.dims[2] == 4 && tv.bytes == 48);
    assert(tv.data == good.data() + kHeaderSize);

    // Every truncation is rejected (never reads past the end - ASan would catch it)
    for (std::size_t n = 0; n < good.size(); ++n)
        assert(parse_tensor(good.data(), n, tv) == ParseError::Truncated);
    assert(parse_tensor(nullptr, 0, tv) == ParseError::Truncated);

    // Every single-bit flip anywhere in the blob is detected
    for (std::size_t i = 0; i < good.size(); ++i)
        for (int b = 0; b < 8; ++b) {
            auto bad = good;
            bad[i] ^= static_cast<std::uint8_t>(1u << b);
            assert(parse_tensor(bad.data(), bad.size(), tv) != ParseError::Ok);
        }
    { auto bad = good; bad[40] ^= 0xFF; assert(parse_tensor(bad.data(), bad.size(), tv) == ParseError::CrcMismatch); }
    { auto bad = good; bad[0] = 'X';    assert(parse_tensor(bad.data(), bad.size(), tv) == ParseError::BadMagic); }
    { auto bad = good; bad[4] = 2;      assert(parse_tensor(bad.data(), bad.size(), tv) == ParseError::BadVersion); }

    // Semantic errors
    auto e = [&](std::vector<std::uint8_t> b) { return parse_tensor(b.data(), b.size(), tv); };
    assert(e(make_blob(9, 1, {4, 0, 0, 0}, 4, 4)) == ParseError::BadDtype);
    assert(e(make_blob(0, 0, {0, 0, 0, 0}, 0, 0)) == ParseError::BadRank);
    assert(e(make_blob(0, 5, {1, 1, 1, 1}, 1, 1)) == ParseError::BadRank);
    assert(e(make_blob(0, 2, {4, 0, 0, 0}, 4, 4)) == ParseError::BadDim);          // zero dim
    assert(e(make_blob(0, 1, {4, 7, 0, 0}, 4, 4)) == ParseError::BadDim);          // junk in unused dim
    assert(e(make_blob(2, 4, {65536, 65536, 1, 1}, 0, 0)) == ParseError::SizeOverflow);  // 2^32 * 4
    assert(e(make_blob(2, 2, {1024, 1024, 0, 0}, 0, 0)) == ParseError::SizeMismatch);    // wants 4 MiB
    assert(e(make_blob(0, 1, {100, 0, 0, 0}, 100, 60)) == ParseError::Truncated);  // header lies about data
    // Trailing bytes are allowed (blobs can be concatenated); the view covers only the payload
    auto padded = good; padded.push_back(0xAA);
    assert(parse_tensor(padded.data(), padded.size(), tv) == ParseError::Ok && tv.bytes == 48);
    std::puts("ok");
}
```

## Complexity & bytes moved
- Header parse: O(1), 32 bytes read once. CRC: O(n), table version ~1 lookup + 3 ALU ops per byte
  (vs 8 shift/XOR iterations bitwise, ~6-8x slower). Memory: 1 KiB table in flash (or 256 B with a 4-bit
  "nibble" table and 2 lookups per byte).
- Faster options: slicing-by-4/8 (4-8 KiB of tables, 4-8 bytes per iteration), or the MCU's CRC peripheral
  (STM32 CRC unit, feed words via DMA - check its bit-reversal and init settings match 802.3).

## Pitfalls
- `pos + len > size` overflows when `len` comes from the (hostile) header; `size - pos < len` does not.
- Computing `prod(dims) * elem_size` in 32 bits without checks: `65536 * 65536` wraps to 0, passes a size check,
  and the next `memcpy` walks off the buffer. Check `total > UINT32_MAX / d` before multiplying.
- Zero dims: a product of 0 passes `payload == 0` but downstream code dividing by a dim or computing strides breaks.
- Forgetting the final `~` / the initial `0xFFFFFFFF` or using the non-reflected polynomial `0x04C11DB7` with
  reflected processing: you get *a* CRC, just not the one the sender computed. Always test `"123456789"`.
- `p[3] << 24` promotes to signed `int`: UB before C++20 when the byte is >= 0x80, and a sign-extension trap if
  the result is later widened to 64 bits. Cast to `uint32_t` before shifting, as `le32` does.
- Returning a pointer into the payload and assuming it is aligned for `float`: it is only aligned if the buffer
  is and the header size is a multiple of the element alignment (32 here). Otherwise copy or read via `memcpy`.

## Interview angle / follow-ups
- *Why CRC and not a simple sum?* CRC-32 detects every single-bit error, every burst of up to 32 bits, and has
  Hamming distance 4 for frames up to ~11 KB; a byte sum misses swapped bytes and many 2-bit patterns. It is not
  cryptographic - for OTA models add a signature (ECDSA / Ed25519 over SHA-256) to stop tampering; CRC only
  catches corruption.
- *CRC over flash in place, huge model?* Streaming: `crc32_update` carries the register across chunks
  (verified by the `static_assert`), so you can CRC while reading 4 KiB pages from QSPI.
- *Validate before or after CRC?* Before: a bad header must not steer how much memory the CRC loop reads.
- *Big-endian host?* The code is unchanged - that is the point of shift-based readers. The only
  endian-dependent step would be reinterpreting payload bytes as `int16/float`; do that with the same helpers
  (or a byte swap when host order differs).
- *Fuzzing?* Wrap `parse_tensor` in a libFuzzer target with ASan/UBSan; the single-bit-flip and every-truncation
  tests above are the deterministic version.
