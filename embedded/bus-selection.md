# Choosing a Bus: I2C vs SPI vs UART vs CAN vs USB (the "why" questions)

The most common on-the-job interview question is not "explain I2C" but
**"you have N sensors and one MCU — which bus, and why?"** Answer with constraints:
pins, throughput, distance, noise, number of devices, cost, and who else is on the board.

## Master comparison
| | I2C | SPI | UART | CAN | 1-Wire | USB |
|---|---|---|---|---|---|---|
| Wires | 2 | 3 + 1/device | 2 (+2) | 2 (diff) | 1 (+GND) | 2 (diff) + pwr |
| Clock | shared | shared | none | none (bit-stuff resync) | none | none |
| Typical speed | 100 k–1 M | 1–50 M+ | 9.6 k–1 M | 125 k–1 M (5 M FD) | 15 k | 12 M–5 G |
| Duplex | half | full | full | half | half | half/full |
| Devices | 112 addr | n CS pins | 2 | 100s | many | 127 |
| Distance | < 1 m (board) | < 0.3 m | ~15 m (RS-232) / 1200 m (485) | 40 m @1 M, 1 km @50 k | 100 m | 5 m |
| Error detect | ACK only | none | parity/framing | **CRC + auto retransmit** | CRC8 | CRC + retry |
| Arbitration | yes | no | no | yes (non-destructive) | no | host-polled |
| Cost/complexity | low | low | lowest | transceiver needed | lowest | highest |

## The decision, in order
1. **Off-board / long / noisy / automotive?** → CAN (or RS-485). Differential + CRC +
   retransmission is the whole point. Never run I2C off the PCB.
2. **Need > ~2 MB/s or hard latency?** → SPI (or QSPI, or a parallel bus / LVDS / MIPI for
   camera & display).
3. **Many slow devices, pins are scarce?** → I2C. Sensors, EEPROM, RTC, PMIC, codecs.
4. **Point-to-point to a module or a host PC / debug console?** → UART.
5. **Consumer connectivity, power delivery, host OS drivers exist?** → USB.
6. **Audio?** → I2S/TDM (I2C only for the codec's control registers — the classic split:
   *control plane* on I2C, *data plane* on I2S/SPI).

## Q: Why would you pick I2C over SPI?
- Only 2 pins total no matter how many devices — decisive on a 20-pin MCU or when the
  package pins are already spoken for.
- Addressing means no per-device CS routing.
- Multi-controller (two MCUs sharing one sensor bus).
- ACK gives you presence detection for free (`i2cdetect` / probing).
- Lots of cheap sensors are I2C-only.

## Q: Why would you pick SPI over I2C?
- **Speed**: 10–50 MHz vs 400 kHz. Reading a 3-axis IMU FIFO at 1 kHz is comfortable on
  SPI, marginal on I2C.
- **No ACK/address overhead** — ~8 bits per byte instead of ~9+ plus setup.
- Full duplex; can stream with DMA cleanly.
- No pull-ups, no bus-hang failure mode, no clock stretching surprises.
- Push-pull signalling is far more robust at speed.
- Deterministic timing (no arbitration loss, no target stretching your loop).
Cost: a pin per device, no error detection, no standard framing.

## Q: I2C bus is full/hanging occasionally — what do you do?
In order: (1) confirm pull-up sizing against rise time on a scope; (2) shorten the bus /
reduce capacitance; (3) drop to 100 kHz to confirm it's signal-integrity; (4) implement bus
recovery (9 clocks + STOP) and a device re-init path; (5) split onto a second I2C
controller or a TCA9548A mux; (6) if it's a critical high-rate sensor, move it to SPI.
Also check whether an I2C target is stretching the clock during its own ISR.

## Q: You need 8 identical temperature sensors. What now?
- If the part has 3 address pins → 8 addresses, one I2C bus. Done.
- If only 2 address pins → I2C mux, or two buses, or pick a SPI variant (one CS each).
- If they're 20 m away in a cabinet → 1-Wire (DS18B20) or RS-485/Modbus, not I2C.

## Q: Sensor at 8 kHz sample rate with a 100-byte payload each — bus?
0.8 MB/s. I2C at 400 kHz is 40 KB/s → impossible. Need SPI at ≥ 10 MHz with DMA, and
probably a device-side FIFO plus a data-ready interrupt so you burst-read instead of
polling. Compute the bandwidth *out loud*: that's what they're testing.

## Q: Why is CAN used in cars instead of I2C or SPI?
Differential (noise immunity in an electrically horrible environment), multi-drop over
tens of metres, non-destructive priority arbitration (the highest-priority message wins and
is not delayed), CRC with automatic retransmission, error counters and bus-off to remove a
babbling node, and no single controller — any node can talk. See [can.md](can.md).

## Q: When do you add DMA vs interrupts vs polling?
- Polling: bounded short waits, or during early init.
- Interrupt per byte: < ~100 kbit/s, or event-driven pins.
- DMA: streaming, high rate, or when the CPU must sleep. Rule of thumb — if the ISR would
  fire more than ~10 k times/second, use DMA. See [dma.md](dma.md).

## Q: Control plane vs data plane — the pattern to name in interviews
Many real devices use **two** buses: registers/configuration on I2C (slow, cheap, addressed)
and the bulk data on SPI/I2S/parallel/MIPI (fast). Audio codecs, camera sensors (I2C/CCI +
MIPI CSI-2), radios (SPI + dedicated IRQ), touchscreens (I2C + IRQ). Mentioning this shows
you've shipped hardware.

## Q: Why does almost every fast peripheral also need an interrupt GPIO?
SPI and I2C have no way for a device to say "I have data". A separate INT/DRDY line avoids
polling, saves power, and gives you tight latency. Always ask for one when you review a
schematic.

## Q: 3.3 V MCU, 1.8 V sensor — what do you add?
Level translation. For I2C: a bidirectional MOSFET translator (PCA9306) since the bus is
open-drain and the pull-ups go to different rails. For SPI/UART: a unidirectional buffer
(74LVC) per direction. Also check V_IH/V_IL: a 3.3 V output usually reads fine as a logic
high on a 5 V-tolerant input, but 5 V into a 1.8 V pin is a dead part.

## Q: Things to check on any new board bring-up (before writing driver code)
Power rails and sequencing → clocks → reset released → pin mux → pull-ups →
read a device ID register → then bring up the real driver. If the ID register doesn't read
back, no amount of driver code will help.

See also: [i2c.md](i2c.md), [spi.md](spi.md), [uart.md](uart.md), [can.md](can.md),
[debugging.md](debugging.md)
