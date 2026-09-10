# D15. MMIO Register Access Patterns in C++

**Type:** Custom drill (senior) - no LeetCode equivalent

[← Back to prep guide](../../embedded-ai-cpp-prep.md) · [48-hour sprint](../../48-hour-sprint.md)

## Task
Write the register layer for a memory-mapped peripheral (say, an accelerator/DMA block that an inference runtime
kicks per layer): a register struct at a fixed address with verified offsets, typed bit-field helpers,
read-modify-write that touches only the intended bits, correct handling of write-1-to-clear (W1C) status flags,
barriers before starting the hardware, and bounded polling. Make it testable on the host by pointing the driver
at a fake register block in RAM.

## Constraints / assumptions
- 32-bit registers that must be accessed with 32-bit loads/stores (typical APB/AHB peripheral).
- Register map from a (fictional) reference manual: `CTRL` RW at 0x00, `STATUS` W1C at 0x04, `IRQ_EN` at 0x08,
  `ID` read-only at 0x0C, reserved 0x10-0x1C, `SRC_ADDR`/`DST_ADDR`/`LEN` at 0x20-0x28.
- No vendor headers (CMSIS `__IO`, `__DSB`) - their equivalents are shown in comments.
- The driver takes `AccelRegs&`, so production passes the real block and tests pass a RAM fake.

## Approach
- **Register struct.** Members are `volatile uint32_t` (`const volatile` for read-only), reserved gaps are explicit
  arrays, and every offset is `static_assert`ed with `offsetof` - a forgotten reserved word is a compile error, not
  a week of debugging. `is_standard_layout` guarantees `offsetof` is meaningful. The production pointer comes from
  `reinterpret_cast<AccelRegs*>(0x40020000)` (not `constexpr`-able; wrap it in an inline function or a linker-placed
  object).
- **Field templates.** `Field<Pos, Width>` gives a `constexpr` mask, `make(v)` (shift + mask, so a too-large value
  can never spill into a neighbour field) and `get(reg)`. Compile-time checks: width >= 1, fits in 32 bits.
  Field names in namespaces (`ctrl::MODE`) read like the datasheet.
- **Read-modify-write.** Read the register once into a local, edit, write once. Composing several fields in a local
  (as `accel_start_copy` does) avoids intermediate states the hardware could act on (e.g. `START` with an old `MODE`).
- **W1C.** Write *only* the bits being acknowledged: `STATUS = DONE`. A RMW (`STATUS = STATUS | DONE`) reads back
  every pending flag as 1 and clears them all - lost interrupts. The test demonstrates both with a small model
  of the hardware's W1C behaviour.
- **Barriers.** Before kicking the engine, the RAM buffers it will read and the descriptor registers must be
  written: a compiler barrier stops the *compiler* moving normal stores past the volatile kick; `DMB`/`DSB` stops the
  *core's write buffer / bus* from doing so (Cortex-M7, anything with AXI). `DMB` orders memory accesses; `DSB` also
  waits for completion (use it before `WFI`, after changing MPU/clock/vector settings, or when the next instruction
  depends on the write having landed - e.g. clearing an IRQ flag right before exception return).
- **Polling.** Bounded loop, one `STATUS` snapshot per iteration (reading twice can observe two different values),
  errors checked before done.

## Code
```cpp
// g++ -std=c++20 -Wall -Wextra -O1 -fsanitize=address,undefined d15.cpp && ./a.out
#include <atomic>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <type_traits>

// ---------------------------------------------------------------- register map
// A fictional accelerator/DMA peripheral. Layout must match the reference manual exactly,
// so every offset is pinned with static_assert (catches a missing reserved word at compile time).
struct AccelRegs {
    volatile std::uint32_t CTRL;          // 0x00  RW
    volatile std::uint32_t STATUS;        // 0x04  W1C: write 1 to clear a flag, writing 0 does nothing
    volatile std::uint32_t IRQ_EN;        // 0x08  RW
    const volatile std::uint32_t ID;      // 0x0C  RO
    std::uint32_t reserved0[4];           // 0x10..0x1C  never touched
    volatile std::uint32_t SRC_ADDR;      // 0x20
    volatile std::uint32_t DST_ADDR;      // 0x24
    volatile std::uint32_t LEN;           // 0x28
};
static_assert(std::is_standard_layout_v<AccelRegs>);
static_assert(offsetof(AccelRegs, STATUS) == 0x04 && offsetof(AccelRegs, ID) == 0x0C);
static_assert(offsetof(AccelRegs, SRC_ADDR) == 0x20 && offsetof(AccelRegs, LEN) == 0x28);
static_assert(sizeof(AccelRegs) == 0x2C);

// Production: the block sits at a fixed bus address. Never dereferenced on the host.
inline AccelRegs* accel_hw() { return reinterpret_cast<AccelRegs*>(std::uintptr_t{0x4002'0000}); }

// ---------------------------------------------------------------- bit-field helpers
template <unsigned Pos, unsigned Width>
struct Field {
    static_assert(Width >= 1 && Pos + Width <= 32, "field must fit in a 32-bit register");
    static constexpr std::uint32_t kMask = static_cast<std::uint32_t>(((std::uint64_t{1} << Width) - 1) << Pos);
    static constexpr std::uint32_t make(std::uint32_t v) {      // value -> positioned bits
        return (v << Pos) & kMask;
    }
    static constexpr std::uint32_t get(std::uint32_t reg) { return (reg & kMask) >> Pos; }
};

namespace ctrl {                      // CTRL fields
using EN = Field<0, 1>;
using START = Field<1, 1>;
using MODE = Field<4, 3>;             // 0 = copy, 1 = conv, 2 = pool, ...
using BURST = Field<8, 2>;            // log2(beats/4)
}
namespace status {                    // STATUS flags (W1C)
constexpr std::uint32_t DONE = 1u << 0, ERR = 1u << 1, OVF = 1u << 3;
}
static_assert(ctrl::MODE::kMask == 0x70 && ctrl::MODE::make(5) == 0x50 && ctrl::MODE::get(0xF5) == 7);
static_assert(ctrl::MODE::make(9) == 0x10);      // out-of-range value is truncated, never spills
static_assert(Field<0, 32>::kMask == 0xFFFF'FFFFu);

// Spell the RMW out: C++20 deprecated compound ops on volatile (C++23 re-allowed |= &= ^=),
// and an explicit read + write keeps the two bus accesses visible in review.
inline void set_bits(volatile std::uint32_t& r, std::uint32_t m) { r = r | m; }      // 1 read + 1 write
inline void clear_bits(volatile std::uint32_t& r, std::uint32_t m) { r = r & ~m; }
template <typename F>
void write_field(volatile std::uint32_t& r, std::uint32_t v) {
    const std::uint32_t old = r;                                // exactly one read
    r = (old & ~F::kMask) | F::make(v);                          // exactly one write
}
template <typename F>
std::uint32_t read_field(const volatile std::uint32_t& r) { return F::get(r); }

// W1C: write ONLY the bits to acknowledge. A RMW here would ack every pending flag.
inline void ack(volatile std::uint32_t& status_reg, std::uint32_t flags) { status_reg = flags; }

// Barriers. Compiler barrier = std::atomic_signal_fence. Hardware barrier on Cortex-M = __DMB()/__DSB().
inline void compiler_barrier() { std::atomic_signal_fence(std::memory_order_seq_cst); }
inline void hw_dsb() { compiler_barrier(); /* on target: __DSB(); */ }

// ---------------------------------------------------------------- driver (takes the block by reference -> testable)
enum class AccelErr : std::uint8_t { Ok, Timeout, HwError };

void accel_start_copy(AccelRegs& a, std::uint32_t src, std::uint32_t dst, std::uint32_t len) {
    a.SRC_ADDR = src;                 // descriptor registers first...
    a.DST_ADDR = dst;
    a.LEN = len;
    hw_dsb();                         // ...buffers in RAM written and visible before the kick
    std::uint32_t c = a.CTRL;         // compose CTRL in a local, write once
    c = (c & ~(ctrl::MODE::kMask | ctrl::BURST::kMask)) | ctrl::MODE::make(0) | ctrl::BURST::make(2);
    a.CTRL = c | ctrl::EN::make(1) | ctrl::START::make(1);
}

AccelErr accel_wait(AccelRegs& a, std::uint32_t max_polls) {
    for (std::uint32_t i = 0; i < max_polls; ++i) {       // bounded: never hang on dead hardware
        const std::uint32_t s = a.STATUS;                 // one read, then decide on the snapshot
        if (s & status::ERR) { ack(a.STATUS, status::ERR); return AccelErr::HwError; }
        if (s & status::DONE) { ack(a.STATUS, status::DONE); return AccelErr::Ok; }
    }
    return AccelErr::Timeout;
}

// ---------------------------------------------------------------- tests: a fake register block in RAM
static AccelRegs g_fake{.CTRL = 0, .STATUS = 0, .IRQ_EN = 0, .ID = 0xACC0'0102u,
                        .reserved0 = {}, .SRC_ADDR = 0, .DST_ADDR = 0, .LEN = 0};

// RAM has no W1C semantics, so the test plays "hardware": whatever the driver last wrote to
// STATUS is interpreted as the set of flags to clear from the real pending state.
struct FakeW1C {
    std::uint32_t pending;
    void arm(AccelRegs& a) { a.STATUS = pending; }           // hardware raises flags
    void settle(AccelRegs& a) { pending &= ~a.STATUS; a.STATUS = pending; }
};

int main() {
    AccelRegs& a = g_fake;
    assert(a.ID == 0xACC0'0102u);

    // set / clear bits touch only the masked bits
    a.IRQ_EN = 0xF0F0'0000u;
    set_bits(a.IRQ_EN, 0x0000'0003u);
    clear_bits(a.IRQ_EN, 0x0010'0000u);
    assert(a.IRQ_EN == 0xF0E0'0003u);

    // field write preserves neighbours, truncates the value to the field width
    a.CTRL = 0xFFFF'FF8Fu;                                      // MODE (bits 6:4) = 0
    write_field<ctrl::MODE>(a.CTRL, 3);
    assert(a.CTRL == 0xFFFF'FFBFu && read_field<ctrl::MODE>(a.CTRL) == 3);
    write_field<ctrl::MODE>(a.CTRL, 0xFF);
    assert(a.CTRL == 0xFFFF'FFFFu);

    // start sequence programs descriptor then CTRL
    a.CTRL = 0;
    accel_start_copy(a, 0x2000'0000u, 0x2001'0000u, 4096);
    assert(a.SRC_ADDR == 0x2000'0000u && a.DST_ADDR == 0x2001'0000u && a.LEN == 4096);
    assert(read_field<ctrl::EN>(a.CTRL) == 1 && read_field<ctrl::START>(a.CTRL) == 1);
    assert(read_field<ctrl::MODE>(a.CTRL) == 0 && read_field<ctrl::BURST>(a.CTRL) == 2);

    // W1C done right: acking DONE leaves ERR/OVF pending
    FakeW1C hw{status::DONE | status::OVF};
    hw.arm(a);
    ack(a.STATUS, status::DONE);
    hw.settle(a);
    assert(hw.pending == status::OVF);

    // W1C done wrong: RMW (set_bits) writes back every pending 1 and silently acks OVF too
    hw.pending = status::DONE | status::OVF;
    hw.arm(a);
    set_bits(a.STATUS, status::DONE);
    hw.settle(a);
    assert(hw.pending == 0);                                    // the OVF event is lost

    // polling: success, error priority, timeout
    a.STATUS = status::DONE;
    assert(accel_wait(a, 10) == AccelErr::Ok && a.STATUS == status::DONE);   // wrote the ack value
    a.STATUS = status::DONE | status::ERR;
    assert(accel_wait(a, 10) == AccelErr::HwError);
    a.STATUS = 0;
    assert(accel_wait(a, 1000) == AccelErr::Timeout);

    (void)accel_hw;                                             // production accessor: compiles, unused here
    std::puts("ok");
}
```

## Why C bit-fields are risky for MMIO
```cpp
struct Ctrl { uint32_t en : 1, start : 1, : 2, mode : 3; };   // looks nice... don't
```
- **Layout is implementation-defined**: bit order (LSB-first vs MSB-first), allocation unit and padding vary across
  compilers/ABIs; the header is no longer a faithful datasheet transcription.
- **Access width is not guaranteed**: the compiler may use a byte or halfword store for `mode`. Many peripherals
  ignore or fault on sub-word writes (some STM32 registers, most APB blocks). GCC's `-fstrict-volatile-bitfields`
  (ARM EABI default) helps, but that is a compiler option, not the language.
- **Every field assignment is a hidden RMW**: `r.en = 1; r.mode = 3;` is two reads and two writes, with an
  intermediate state visible to hardware, and on a W1C or clear-on-read register the hidden read is destructive.
- **No atomic multi-field update**, no way to express "write this exact value".
The mask/shift templates cost nothing at `-O1` (they fold to the same `LDR/BIC/ORR/STR`), and make every bus
access explicit.

## volatile vs atomic
| | `volatile` | `std::atomic` |
|---|---|---|
| Guarantees | every access in the source is performed, same width, in order w.r.t. other volatile accesses | indivisible access + inter-thread ordering (`acquire`/`release`/`seq_cst`) |
| Does not guarantee | atomicity of RMW, ordering vs non-volatile memory, visibility across cores, any happens-before | that each access hits the bus: the compiler may merge/elide atomics (in theory), may use `LDREX/STREX` or a lock |
| Use for | MMIO registers, memory changed by hardware, `setjmp` locals | data shared between threads, between task and ISR, lock-free queues ([D08](./d08-spsc-lockfree-queue.md)) |
| Never for | thread synchronization | device registers (exclusive monitors may not work on device memory; a lock-based atomic would be absurd) |

Crisp version: **volatile is about the compiler talking to hardware; atomic is about threads talking to each other.**
A flag set in an ISR and polled in `main` is a thread-communication problem - use `std::atomic<bool>` (lock-free,
single `LDRB/STRB` on Cortex-M). A register is a hardware problem - use `volatile`. When both meet (DMA done flag
guarding a buffer), you need the atomic/barrier for ordering *and* cache maintenance for coherence
([D14](./d14-ping-pong-double-buffer.md)).

## Complexity & bytes moved
- Each helper compiles to the minimal bus traffic: `set_bits` = 1 read + 1 write, `ack` = 1 write, `write_field`
  = 1 read + 1 write. Peripheral accesses cost 2-10+ cycles each (bus bridges, clock-domain crossing), so
  counting them is real optimization - e.g. compose `CTRL` in a register instead of three field RMWs.
- Some cores offer single-write alternatives: bit-banding on Cortex-M3/M4 (an alias word per bit, atomic),
  set/clear/toggle register aliases on many MCUs (`GPIO BSRR`, RP2040 `+0x2000/+0x3000` aliases) - prefer them
  over RMW when an ISR might touch the same register.

## Pitfalls
- RMW on a register shared between an ISR and a task: the ISR's update is lost if it fires between the read and
  the write. Disable the IRQ around it, or use set/clear aliases.
- RMW on W1C or clear-on-read registers (acknowledges or destroys events you have not handled).
- Reading a register "just to check" in a debugger or a log statement: clear-on-read FIFOs and status registers
  change state.
- Missing `volatile`: the compiler hoists the `STATUS` read out of the polling loop (infinite loop) or drops a
  "dead" write to a register.
- Copying a register struct (`AccelRegs snapshot = *regs;`) compiles and silently reads *every* register,
  including clear-on-read ones. Read the registers you need individually (or `= delete` the copy constructor
  in the register struct to make the mistake a compile error).
- Writing `reserved` bits with non-zero values; datasheets usually say "keep at reset value" - RMW preserves them.
- Unbounded polling: a clock-gated or reset peripheral never sets `DONE`. Always time out and report.

## Interview angle / follow-ups
- *How do you unit-test a driver without hardware?* Dependency-inject the register block (reference or template
  parameter), point it at RAM, and model the side effects you care about (W1C here). For sequencing checks, a
  recording fake that logs every read/write.
- *Why not `constexpr` register pointers?* `reinterpret_cast` is banned in constant expressions; use an `inline`
  function, a `static` object placed at the address by the linker script, or a template on the address
  (`template <uintptr_t Base> struct Accel`) and cast inside member functions.
- *Device vs normal memory on ARM?* The MPU/MMU marks the peripheral region Device (non-cacheable, no speculative
  reads, accesses not merged). The same C++ code misbehaves if that region is mapped as Normal cacheable.
- *Does `volatile` make `STATUS = STATUS | X` atomic?* No - it is still two accesses. Only special hardware
  (bit-band, set/clear aliases) or masking interrupts makes it atomic with respect to ISRs.
