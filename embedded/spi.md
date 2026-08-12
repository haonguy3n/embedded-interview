# SPI

## Q: Describe SPI
Four-wire, full-duplex, synchronous, single-controller bus. No addressing — device
selection is by a dedicated **chip select** line each.
- **SCLK** — clock from controller
- **MOSI / COPI** — controller out, peripheral in
- **MISO / CIPO** — peripheral out, controller in
- **CS/SS** — active low, one per device
Push-pull drivers (not open-drain) → fast: tens of MHz, 100+ MHz for QSPI flash.
Every clock shifts one bit out **and** one bit in — it's a circular shift register.
There is no ACK, no flow control, and no formal standard.

## Q: SPI modes — CPOL and CPHA
| Mode | CPOL (idle clock) | CPHA | Data sampled on |
|---|---|---|---|
| 0 | 0 (low) | 0 | rising (1st) edge |
| 1 | 0 | 1 | falling (2nd) edge |
| 2 | 1 (high) | 0 | falling (1st) edge |
| 3 | 1 | 1 | rising (2nd) edge |
CPHA=0 → sample on the **first** edge after CS asserts (data must be set up before);
CPHA=1 → shift on the first edge, sample on the second. Mode 0 and mode 3 are the most
common. Wrong mode = shifted-by-one-bit garbage, the #1 SPI bring-up bug.

## Q: How do you talk to 5 devices?
5 CS lines (n+3 pins), or **daisy-chain** (MISO of one to MOSI of the next, shift a long
frame through all of them with a single CS — used for LED drivers and some ADC chains).

## Q: SPI vs I2C vs UART
| | SPI | I2C | UART |
|---|---|---|---|
| Wires | 3 + n CS | 2 | 2 (+2 flow ctrl) |
| Clock | shared | shared | none (async, agreed baud) |
| Speed | 10–100+ MHz | 0.1–3.4 MHz | ≤ ~1–12 Mbps |
| Duplex | full | half | full |
| Devices | n (CS pins) | 112 addr | 2 |
| ACK/error | none | ACK bit | parity/framing |
| Multi-controller | no (rare) | yes | no |
| Overhead | none | addr + ACK bits | start/stop/parity |
Choose SPI for throughput (displays, SD cards, flash, high-rate ADC/DAC, radios).
Choose I2C for pin-count with many slow devices. Choose UART for point-to-point / debug
console / modules with AT commands.

## Q: What does a typical register read look like?
Most peripherals define byte 0 as `[R/W bit | 7-bit register address]`, then N data bytes.
```c
uint8_t tx[2] = { reg | 0x80, 0x00 };   // 0x80 = read
uint8_t rx[2];
cs_low();
spi_transfer(tx, rx, 2);                // full duplex: send and receive simultaneously
cs_high();
return rx[1];                            // rx[0] is garbage clocked out during the cmd
```
Note you must clock **dummy bytes** to receive — there's no "read" without a "write".

## Q: When must CS be toggled between bytes vs held for the frame?
Almost always held low for the whole transaction; releasing it usually resets the device's
internal byte counter. Some devices need a CS pulse between command and data. Read the
timing diagram; this is a common bug with auto-CS hardware ("NSS management").

## Q: SPI + DMA — why and what to watch
Why: at 20 MHz, byte-at-a-time interrupts eat the CPU. Set up TX and RX DMA channels
(you need both, even if you discard RX), assert CS, start, get one interrupt at the end.
Watch for:
- Cache coherency: clean before TX, invalidate after RX (or use non-cacheable buffers).
- Buffer lifetime: buffer must live until the DMA completion callback.
- CS timing: hardware NSS or a GPIO toggled in the callback — a race here truncates frames.
- Last-byte timing: the "transfer complete" flag may fire before the shift register empties;
  wait for BSY/TXE before dropping CS.

## Q: Debugging SPI bring-up checklist
1. Scope SCLK — is the clock even running? Right frequency?
2. Is CS going low for the whole transaction?
3. Mode (CPOL/CPHA) and bit order (MSB first is the default; some parts are LSB).
4. Is MISO stuck high/low? (unpowered device, wrong pin mux, missing pull)
5. Read a known **WHO_AM_I / device-ID register** first — the universal sanity check.
6. Slow the clock to 1 MHz; if it starts working, it's signal integrity/setup-hold.
7. Voltage levels — 1.8 V device on a 3.3 V bus needs a level shifter.

## Q: SPI on Linux
User space via `spidev`:
```c
int fd = open("/dev/spidev1.0", O_RDWR);
uint8_t mode = SPI_MODE_0, bits = 8; uint32_t hz = 1000000;
ioctl(fd, SPI_IOC_WR_MODE, &mode);
ioctl(fd, SPI_IOC_WR_BITS_PER_WORD, &bits);
ioctl(fd, SPI_IOC_WR_MAX_SPEED_HZ, &hz);
struct spi_ioc_transfer tr = { .tx_buf=(unsigned long)tx, .rx_buf=(unsigned long)rx,
                               .len=2, .speed_hz=hz, .bits_per_word=8, .cs_change=0 };
ioctl(fd, SPI_IOC_MESSAGE(1), &tr);
```
Kernel: `spi_driver` + device tree child of the controller node:
```dts
&spi1 {
    cs-gpios = <&gpio0 5 GPIO_ACTIVE_LOW>;
    adc@0 { compatible = "ti,ads1118"; reg = <0>; spi-max-frequency = <4000000>; spi-cpha; };
};
```
`spi_sync()` / `spi_async()`, `spi_write_then_read()`, or regmap (`devm_regmap_init_spi`).
Note `reg = <0>` is the **CS index**, and `spi-cpol`/`spi-cpha` are boolean properties.

## Q: QSPI / Dual-SPI?
Extra data lines (IO0–IO3) used bidirectionally to move 2 or 4 bits per clock; used for
NOR flash, sometimes with XIP (execute-in-place) so code runs directly from external flash
through a cache.

## Q: Can a device be an SPI target on an MCU?
Yes, but you must have the response byte loaded in the TX register *before* the controller
clocks it out — you're always one frame behind. Usually paired with a "data ready" GPIO
so the target can request attention (SPI has no interrupt line of its own).

See also: [i2c.md](i2c.md), [dma.md](dma.md)
