# Embedded Linux Boot Process

## Q: Walk me through boot from power-on to a shell (the #1 embedded Linux question)
1. **BootROM** — masked ROM in the SoC. Reads boot-mode straps/fuses, loads the first stage
   from eMMC/SD/SPI-NOR/NAND/USB/UART into internal SRAM (DRAM isn't up yet). May verify a
   signature — the root of trust for secure boot.
2. **SPL / first-stage** (U-Boot SPL, ATF `BL2`, or vendor equivalent) — small enough to fit
   in SRAM. Initializes **DRAM** (the DDR timing blob), clocks and the boot device, then
   loads the full bootloader into DRAM.
3. **Bootloader (U-Boot)** — initializes more peripherals, provides a console/environment,
   loads **kernel image + device tree (+ initramfs)** into RAM from storage/network,
   and jumps to the kernel passing the DTB address and bootargs.
4. **Kernel** — decompresses itself, sets up the MMU, unflattens the DT, initializes
   subsystems and drivers, mounts the **root filesystem**, then execs `/sbin/init`
   (or whatever `init=` says). Panic if it can't mount rootfs — the classic
   "VFS: Unable to mount root fs" error.
5. **init** — systemd / BusyBox init / SysV: mounts `/proc`, `/sys`, `/dev` (devtmpfs+udev),
   starts services, spawns a getty or your application.

## Q: What is the initramfs/initrd for and when do you need one?
A cpio archive unpacked into a tmpfs and used as a temporary rootfs, containing the modules
and tools needed to reach the real rootfs (storage driver, LVM, crypto, network for NFS).
Then `switch_root`/`pivot_root` to the real one. On a simple embedded device where the MMC
driver is built in, you don't need one — you can also **run entirely from initramfs**
(read-only, RAM-resident, immune to power-loss corruption; a good design answer).
`initrd` = old block-device form; `initramfs` = cpio, the modern one.

## Q: Key U-Boot things to know
```
printenv / setenv / saveenv     # environment lives in a flash sector or a file
bootargs=console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw
bootcmd=load mmc 0:1 $kernel_addr_r Image; load mmc 0:1 $fdt_addr_r board.dtb; booti $kernel_addr_r - $fdt_addr_r
tftpboot / dhcp / nfs           # network boot — how you develop without reflashing
bootm / bootz / booti           # legacy uImage / zImage / arm64 Image
fdt addr; fdt print; fdt set    # inspect/patch the device tree at boot
md / mw / mmc / i2c / gpio      # memory, storage and bus pokes before Linux exists
bootcount + altbootcmd          # automatic fallback to slot B after N failed boots
```
Development setup worth mentioning: **kernel over TFTP + rootfs over NFS**, so a rebuild is
a reboot, not a reflash.

## Q: Common bootargs
`console=ttyS0,115200n8 earlycon root=/dev/mmcblk0p2 rootfstype=ext4 rootwait ro
init=/sbin/init quiet loglevel=7 panic=10 systemd.unit=rescue.target`
`rootwait` (wait for async-probed MMC/USB), `panic=10` (auto-reboot), `init=/bin/sh`
(rescue), `earlycon` (console before the real driver).

## Q: How do you speed up boot? (very common follow-up)
Measure first: `grabserial` timestamps, `printk.time=1`, `initcall_debug` +
`dmesg`/`systemd-analyze blame` / `systemd-analyze critical-chain`, and `bootgraph.pl`.
Then:
- Skip stages: falcon mode (SPL boots the kernel directly, no full U-Boot), reduce U-Boot
  delay to 0, remove unused U-Boot drivers.
- Kernel: strip unused drivers, choose a faster decompressor (LZ4/uncompressed image trades
  read time for CPU), defer/modularize non-critical drivers, `quiet` (serial console
  printing is genuinely slow), disable console output entirely in production.
- Rootfs: squashfs (smaller reads) or an initramfs, avoid fsck on every boot,
  start your app before the rest of userspace (systemd ordering, or skip systemd),
  prelink/reduce dynamic linking.
- Hardware: faster flash/eMMC modes (HS200/DDR), higher CPU clock earlier.
Say a number: 20 s → under 2 s is a realistic project result.

## Q: Secure boot on embedded Linux
Chain of trust: BootROM verifies SPL/ATF using a public key hash burned into **eFuses** →
verifies U-Boot → U-Boot verifies the kernel+DTB (FIT image with signatures) → optionally
dm-verity or an IMA/EVM-protected rootfs. Add: disable the U-Boot console and boot delay,
close JTAG, encrypt secrets with a hardware key (OTP/TPM/secure element), and make sure the
environment isn't writable by an attacker. Mention rollback protection via a monotonic
counter/fuse.

## Q: A/B updates and power-fail safety
Two kernel+rootfs slots plus a bootloader flag. Update the inactive slot, verify hash,
flip the flag (the atomic commit), reboot, and let the app confirm success or the
bootcount mechanism roll back. Tools: **RAUC**, **SWUpdate**, **Mender**, or
libostree/`ostree`. Keep persistent data on a separate partition so a rollback doesn't
lose it. This is a standard senior interview topic — have an opinion.

## Q: `systemd` basics for embedded
Units (`.service`, `.socket`, `.timer`, `.target`, `.mount`), `Type=simple|forking|oneshot|notify`,
`After=`/`Requires=`/`Wants=`, `Restart=on-failure`, `WatchdogSec=` (systemd kicks the
hardware WDT only if the service keeps pinging it — nice pattern), socket activation for
lazy start, `journalctl -b -u foo`, `systemctl enable/status`, resource limits and
sandboxing (`ProtectSystem`, `MemoryMax`, `CPUQuota`). Lightweight alternatives:
BusyBox init + `/etc/inittab`, runit, s6 — chosen when boot time and size matter.

## Q: Where does `/dev` come from?
`devtmpfs` created by the kernel, then **udev** (or mdev/busybox, or systemd-udevd) applies
rules for names, permissions, symlinks and module autoloading based on uevents.
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", SYMLINK+="sensor0", MODE="0660", GROUP="dialout"
```
`udevadm info -a -n /dev/ttyUSB0`, `udevadm monitor` — how you write and debug a rule.

## Q: It boots but hangs — how do you diagnose?
Where did it stop? No U-Boot output → power/clock/boot media/straps. U-Boot but no kernel
output → wrong load address, bad DTB, missing `earlycon`, wrong console. Kernel output then
panic → rootfs (`rootwait`, wrong partition, missing driver, bad fstab). Rootfs mounted then
silence → init missing/not executable, wrong `init=`, libc mismatch. Use `init=/bin/sh` to
bisect the userspace half.

See also: [device-tree.md](device-tree.md), [filesystems.md](filesystems.md),
[build-systems.md](build-systems.md)
