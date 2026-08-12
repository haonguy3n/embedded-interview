# UART / RS-232 / RS-485

## Q: What is UART and why is it "asynchronous"?
No shared clock. Both ends agree on a **baud rate** and frame format in advance; the
receiver resyncs on every start bit and samples each bit in the middle (usually 16x
oversampling, majority vote of samples 7/8/9).

Frame: `START(0) | D0..D7 (LSB first) | [parity] | STOP(1) [| STOP]`
Idle line is high. "8N1" = 8 data bits, no parity, 1 stop → 10 bits per byte, so
115200 baud ≈ 11.52 KB/s.

## Q: What limits the baud rate accuracy?
Clock divider granularity. Total error between the two ends must be under ~2% (the last
bit of a frame is sampled 9.5 bit-times after the start edge; 5% error misses it).
That's why 3.6864 MHz / 7.3728 MHz / 11.0592 MHz crystals exist — they divide exactly to
standard baud rates. Internal RC oscillators (±1–2% over temperature) are the usual
culprit for "works at room temperature, fails in the chamber".

## Q: UART vs USART?
USART can also run **synchronous** (with a clock line), letting it emulate SPI or drive
smartcards/IrDA/LIN. Most MCUs label the peripheral USART but you use it as a UART.

## Q: UART vs RS-232 vs RS-485 vs TTL
- **UART** is the controller/protocol (logic-level, 0/3.3 V, idle high).
- **RS-232** is the electrical standard: ±3…±15 V, **inverted**, point-to-point, needs a
  transceiver (MAX3232).
- **RS-485** is differential (A/B), half- or full-duplex, multi-drop up to 32+ nodes,
  1200 m, needs 120 Ω termination at both ends and a **DE (driver-enable)** GPIO you must
  release right after the last stop bit — releasing too early truncates the frame,
  too late collides. Basis of Modbus RTU and DMX512.
- **RS-422** = differential point-to-point/multi-drop receive-only.

## Q: What are RTS/CTS and XON/XOFF?
Hardware flow control: receiver deasserts RTS when its buffer fills; the sender checks CTS
before transmitting. Software flow control sends 0x11/0x13 in-band — breaks binary data.
Without flow control at high baud you get **overrun errors** on the receiver.

## Q: What errors can a UART report?
- **Framing** — stop bit wasn't high → wrong baud, noise, or break condition.
- **Parity** — bit flip.
- **Overrun** — software didn't read RDR before the next byte arrived. Fix: interrupt +
  ring buffer, or DMA.
- **Noise/glitch** — oversampling votes disagreed.
- **Break** — line held low longer than a frame; used as an attention signal (LIN sync).
Important: on many MCUs (STM32) an unhandled ORE flag **stops** RX interrupts entirely.
Clear the error flags in the ISR or your UART "randomly dies".

## Q: How do you receive variable-length data efficiently?
1. **Interrupt per byte + ring buffer** — simple, fine up to a few hundred kbaud.
2. **DMA circular buffer + IDLE-line interrupt** — DMA writes continuously into a ring;
   the IDLE interrupt (or a half/full-transfer interrupt) tells you how much arrived.
   This is the standard high-throughput pattern; read `NDTR` to find the write index.
3. **DMA fixed-length** — only if the protocol has fixed frames.

## Q: Framing a protocol over UART (very common design question)
UART gives you a byte stream with no message boundaries. Options:
- Length-prefixed: `[SOF][LEN][PAYLOAD][CRC]` — simple, needs resync on error.
- Delimiter + escaping: **SLIP/COBS**. COBS is nice: zero-byte delimiter, bounded overhead
  (1 byte per 254), no worst-case doubling like byte stuffing.
- Text/line based: `\n` terminated (AT commands, NMEA) — human-debuggable, wasteful.
Always add a **CRC** (CRC-16/CCITT or CRC-32), a timeout to abandon a partial frame, and
a state machine parser that can never block.

## Q: Why is `printf` over UART a bad idea in an ISR-heavy system?
It's blocking (busy-waits on TXE), reentrancy-unsafe, uses hundreds of bytes of stack,
and pulls in float formatting. Alternatives: log to a ring buffer and drain in the idle
task, use SWO/ITM trace, RTT (Segger), or a binary log with format IDs resolved on the host.

## Q: Linux — how do you configure a serial port?
```c
int fd = open("/dev/ttyS0", O_RDWR | O_NOCTTY | O_NONBLOCK);
struct termios t; tcgetattr(fd, &t);
cfmakeraw(&t);                       // <-- the important one: no line editing, no CR/LF mangling
cfsetispeed(&t, B115200); cfsetospeed(&t, B115200);
t.c_cflag |= CLOCAL | CREAD;
t.c_cflag &= ~CRTSCTS;               // or |= for hardware flow control
t.c_cc[VMIN] = 0; t.c_cc[VTIME] = 10;  // read timeout 1.0 s
tcsetattr(fd, TCSANOW, &t);
```
Gotchas: **canonical vs raw mode** (canonical waits for `\n` and eats control chars);
`O_NOCTTY` or the port becomes your controlling terminal; `VMIN`/`VTIME` semantics;
a getty or ModemManager already holding `/dev/ttyUSB0`; DTR toggling resets Arduinos.
Tools: `stty -F /dev/ttyS0 -a`, `minicom`, `picocom`, `screen`, `socat`.
Device names: `ttyS*` (8250), `ttyAMA*`/`ttymxc*`/`ttySTM*` (SoC), `ttyUSB*` (FTDI/CH340),
`ttyACM*` (CDC-ACM).

## Q: How do you make the kernel console come out on a UART?
Bootargs `console=ttyS0,115200n8`, `earlycon`/`earlyprintk` for pre-driver output, and
`serial0:115200n8` in the DT `chosen/stdout-path`. Add a `getty` on that tty for a login
shell (`systemd` `serial-getty@ttyS0.service`).

## Q: Debugging "I see garbage characters"
Baud mismatch (garbage is consistent), wrong parity/stop bits, TX/RX swapped (nothing at
all), no common ground, 5 V into a 3.3 V pin, or an inverted signal (RS-232 levels into a
TTL pin). Scope one byte and measure the bit width: `baud = 1 / t_bit`.

See also: [spi.md](spi.md), [i2c.md](i2c.md), [../linux/linux-debugging.md](../linux/linux-debugging.md)
