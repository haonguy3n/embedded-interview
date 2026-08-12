# Device Tree

## Q: What problem does the device tree solve?
Non-discoverable hardware. PCI and USB describe themselves; an I2C sensor soldered to an
SoC pin does not. Before DT, ARM had thousands of board files hardcoded in the kernel
(`arch/arm/mach-*`) — Linus famously rejected that. DT moves board description out of the
kernel into a **data file** the bootloader passes to the kernel, so one kernel image can
boot many boards.

## Q: Anatomy
```dts
/dts-v1/;
#include "soc.dtsi"                       /* .dtsi = include, .dts = board */

/ {
    model = "My Board";
    compatible = "vendor,myboard", "vendor,soc";

    chosen { bootargs = "console=ttyS0,115200"; stdout-path = &uart0; };
    memory@80000000 { device_type = "memory"; reg = <0x80000000 0x20000000>; };

    leds {
        compatible = "gpio-leds";
        status-led { gpios = <&gpio1 12 GPIO_ACTIVE_HIGH>; default-state = "on"; };
    };
};

&i2c1 {
    status = "okay";
    clock-frequency = <400000>;
    accel@68 {
        compatible = "invensense,mpu6050";
        reg = <0x68>;
        interrupt-parent = <&gpio2>;
        interrupts = <5 IRQ_TYPE_EDGE_RISING>;
        vdd-supply = <&reg_3v3>;
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_accel_int>;
    };
};
```
Key properties:
- **`compatible`** — "vendor,device" strings, most specific first. This is what matches a
  driver's `of_match_table`. **The most important property.**
- **`reg`** — address/size on the parent bus. Meaning depends on the bus: MMIO base+size,
  I2C address, SPI chip-select index. Interpreted per `#address-cells`/`#size-cells` of
  the **parent**.
- **`status`** — `"okay"` / `"disabled"`. SoC `.dtsi` files disable everything; the board
  file enables what's wired.
- **`interrupts` / `interrupt-parent`**, `clocks`, `resets`, `*-gpios`, `*-supply`,
  `pinctrl-*` — resource references by phandle.
- Node name is `name@unit-address`, labels (`uart0:`) are referenced as `&uart0`.

## Q: How does it get to the kernel?
`.dts` + `.dtsi` → `dtc` → `.dtb` (flattened, a binary blob). U-Boot loads the `.dtb` into
RAM and passes its address in a register (r2/x0) to the kernel, which unflattens it into
the live tree exposed at `/proc/device-tree` (= `/sys/firmware/devicetree/base`).
`dtc -I dtb -O dts board.dtb` decompiles a running board's tree — handy in an interview
answer about debugging. `fdtdump`, `fdtget`, and U-Boot's `fdt` command edit it at boot.

## Q: How does a driver read DT properties?
```c
of_property_read_u32(np, "clock-frequency", &freq);
of_property_read_string(np, "label", &s);
gpiod = devm_gpiod_get(dev, "reset", GPIOD_OUT_LOW);      /* reset-gpios */
irq   = platform_get_irq(pdev, 0);
base  = devm_platform_ioremap_resource(pdev, 0);          /* reg */
clk   = devm_clk_get_enabled(dev, "core");                /* clocks/clock-names */
/* modern generic accessors that work for DT, ACPI and swnode: */
device_property_read_u32(dev, "sample-rate", &rate);
```
Bindings must be documented as YAML schema in `Documentation/devicetree/bindings/` and
pass `make dt_binding_check` / `dtbs_check` — a real answer to "how do you add a new
device".

## Q: What's a device tree overlay?
A fragment applied on top of a base DTB at runtime or by the bootloader to describe
add-on hardware (a Raspberry Pi HAT, a BeagleBone cape, a plug-in daughterboard).
```dts
/plugin/;
&{/soc/i2c@0} { sensor@48 { compatible = "ti,tmp102"; reg = <0x48>; }; };
```
Applied via `dtoverlay=` in `config.txt`, U-Boot `fdt apply`, or configfs at runtime.

## Q: Device tree vs ACPI vs board files?
DT: static hardware description, dominant on ARM/RISC-V embedded. ACPI: firmware provides
description **and** methods (AML), standard on x86 servers and ARM servers. Board files:
the deprecated hardcoded C approach. Some SoCs support both DT and ACPI.

## Q: Common device tree mistakes
- Forgot `status = "okay"` on the bus → your device never probes.
- Wrong `#address-cells`/`#size-cells` → garbage `reg` decoding.
- Missing `pinctrl` → the pin is still muxed to another function, so the peripheral looks
  dead even though the driver probed fine.
- `interrupt-parent` inherited from the wrong node.
- No `MODULE_DEVICE_TABLE(of, ...)` → module doesn't autoload.
- Editing the `.dts` but flashing the old `.dtb`. Always check `/proc/device-tree` on the
  target.

## Q: How do you verify DT is doing what you think?
`ls /proc/device-tree/...`, `dmesg | grep probe`, `/sys/bus/platform/devices/`,
`/sys/kernel/debug/gpio`, `/sys/kernel/debug/pinctrl/*/pinmux-pins`,
`/sys/kernel/debug/clk/clk_summary`, and `/sys/kernel/debug/devices_deferred` for
`-EPROBE_DEFER` stalls.

See also: [device-drivers.md](device-drivers.md), [boot.md](boot.md)
