# I2C (IIC / TWI)

## Q: Describe I2C in one paragraph
Two-wire, multi-controller, half-duplex, synchronous serial bus. **SDA** (data) and
**SCL** (clock), both **open-drain** with pull-up resistors to VDD — devices can only pull
low, the resistor pulls high. Every target has a 7-bit (or 10-bit) address. The controller
drives the clock and initiates all transfers; the target may stretch the clock. Typical
speeds: 100 kHz standard, 400 kHz fast, 1 MHz Fm+, 3.4 MHz high-speed.

## Q: Draw/describe a transaction
```
START | ADDR(7) | R/W | ACK | DATA(8) | ACK | ... | STOP
```
- **START** — SDA falls while SCL is high. **STOP** — SDA rises while SCL is high.
  Data may only change while SCL is low; that's what makes START/STOP unique.
- **ACK** — receiver pulls SDA low during the 9th clock. **NACK** = left high.
- **Repeated START (Sr)** — a new START without a STOP; keeps the bus so nobody else
  grabs it between the register-address write and the data read. This is how almost every
  sensor register read works:
```
S | ADDR+W | A | REG | A | Sr | ADDR+R | A | DATA | NACK | P
```
- The controller NACKs the **last** byte it reads to tell the target to stop driving.

## Q: Why open-drain and how do I pick the pull-up?
Open-drain allows wired-AND: multiple devices on one line without contention, and enables
arbitration and clock stretching. Pull-up value trades rise time vs current:
`t_r ≈ 0.85 × R × C_bus`, spec limit 1 µs @100 kHz, 300 ns @400 kHz; bus capacitance limit
is 400 pF. Practical: 4.7 kΩ at 100 kHz, 2.2 kΩ at 400 kHz, 1 kΩ for long/loaded buses.
Too weak → rounded edges, missed bits. Too strong → device can't pull below V_OL.

## Q: What is clock stretching?
The target holds SCL low to say "not ready" (e.g., an ADC still converting, or an MCU
target in an ISR). The controller must wait for SCL to go high before continuing.
Some controllers/DMA engines handle it poorly — a known source of hangs (Raspberry Pi
BCM283x had a famous stretching bug).

## Q: How does arbitration work with multiple controllers?
Each controller reads back the line while writing. If it writes 1 (releases) but reads 0,
another controller wrote 0 — it lost arbitration and must back off immediately without
corrupting the winner's transfer. Works because the addresses/data differ at some bit and
low always wins (wired-AND). No data is lost.

## Q: Address collisions / how many devices?
7-bit → 112 usable addresses (16 reserved: 0x00 general call, 0x01–0x07, 0x78–0x7F).
Same-part-number sensors often have only 1–3 address-select pins. Solutions: address pins,
an **I2C mux/switch** (TCA9548A), separate buses, or a part with a different address variant.

## Q: 8-bit vs 7-bit address confusion
Datasheets often print `0xD0` (8-bit, write) for a device whose 7-bit address is `0x68`.
Linux and most APIs want the **7-bit** value. If your device doesn't ACK, try shifting.

## Q: Common failure modes and how you debug them
| Symptom | Likely cause |
|---|---|
| No ACK | wrong address, device unpowered, missing pull-ups, wrong bus |
| SDA stuck low | target mid-transfer when the controller reset → **bus recovery**: toggle SCL up to 9 times, then issue a STOP |
| Random corruption | pull-ups too weak, bus too long/capacitive, no common ground, missing level shifter |
| Hangs | clock stretching unsupported, ISR priority starving the driver |
| Works at 100 k, fails at 400 k | rise time |
Tools: logic analyzer with I2C decode (first thing you reach for), scope for rise time and
V_OL, `i2cdetect -y 1` / `i2cget` / `i2cset` on Linux.

## Q: Bus recovery code
```c
/* target is holding SDA low; clock it out */
for (int i = 0; i < 9 && !sda_read(); i++) { scl_low(); udelay(5); scl_high(); udelay(5); }
/* manual STOP: SDA low -> SCL high -> SDA high */
```

## Q: I2C vs SPI vs UART — when do you choose I2C?
Choose I2C for many low-speed peripherals on 2 pins where address-based selection beats
one chip-select per device (sensors, EEPROM, RTC, PMIC, EDID). Choose SPI for speed and
simplicity. See [spi.md](spi.md) for the comparison table.

## Q: SMBus vs I2C
SMBus is a stricter I2C profile: 10 kHz min clock, timeouts (35 ms) so the bus can't hang
forever, defined transaction formats (byte/word/block), optional PEC (CRC-8), ALERT line.
Used for batteries, PMBus, DIMM SPD. `i2c_smbus_read_word_data()` in Linux.

## Q: I2C in Linux — how do you talk to a device?
**User space** (`/dev/i2c-N`, needs `i2c-dev`):
```c
int fd = open("/dev/i2c-1", O_RDWR);
ioctl(fd, I2C_SLAVE, 0x68);
uint8_t reg = 0x75; write(fd, &reg, 1); read(fd, &val, 1);   // no repeated START!
/* for a proper repeated START use I2C_RDWR with two i2c_msg entries */
struct i2c_msg msgs[2] = {
    { .addr=0x68, .flags=0,        .len=1, .buf=&reg },
    { .addr=0x68, .flags=I2C_M_RD, .len=1, .buf=&val },
};
struct i2c_rdwr_ioctl_data d = { msgs, 2 };
ioctl(fd, I2C_RDWR, &d);
```
**Kernel driver**: `i2c_driver` + `of_match_table`, probe via device tree:
```dts
&i2c1 {
    clock-frequency = <400000>;
    mpu6050@68 { compatible = "invensense,mpu6050"; reg = <0x68>; interrupt-parent = <&gpio1>; interrupts = <5 IRQ_TYPE_EDGE_RISING>; };
};
```
`i2c_transfer()`, `i2c_smbus_*()`, and **regmap** (`devm_regmap_init_i2c`) which gives you
caching, endianness and register debugfs for free — the modern way.

## Q: Can an MCU be an I2C target?
Yes; you implement address-match, byte-received and byte-requested ISRs. Keep the ISR
short — you're holding the bus (clock stretching) while you're in it.

## Q: What is bit-banging I2C and when is it acceptable?
Driving SDA/SCL from GPIO in software. Acceptable when you're out of I2C peripherals or
need an odd fix (bus recovery, non-standard timing). Costs CPU, jitter under interrupts,
and no arbitration support. Linux: `i2c-gpio` driver.

See also: [spi.md](spi.md), [../linux/device-drivers.md](../linux/device-drivers.md)
