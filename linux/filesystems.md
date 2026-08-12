# Filesystems & Storage (embedded angle)

## Q: What is an inode?
The on-disk structure holding a file's metadata — type, permissions, owner, size,
timestamps, link count, and pointers to data blocks — but **not** the name. Names live in
directory entries that map name → inode number. Hence hard links, and hence
`df -i` (you can run out of inodes with free space left).

## Q: What happens on `open("/a/b/c")`?
Path resolution walks the dentry cache/directories from the root or CWD, checking `x`
permission on each directory, resolving symlinks and mount points, until it reaches the
inode; then permission checks, then a `struct file` is created and an fd (the lowest free
integer) is installed in the process's fd table. VFS dispatches to the concrete filesystem's
operations. Three layers to name: **fd table → open file description (offset, flags) →
inode**. `dup` shares the description (shared offset); a second `open` doesn't.

## Q: Which filesystem for which storage?
| Storage | Filesystem | Why |
|---|---|---|
| eMMC / SD / SSD (has an FTL) | **ext4**, f2fs, btrfs | block device; FTL does wear levelling |
| Raw NAND | **UBIFS** on UBI on MTD | needs wear levelling + bad block management in software |
| Raw NOR (small) | JFFS2 (legacy), UBIFS | |
| Read-only rootfs | **squashfs** | compressed, small, immune to corruption |
| RAM | tmpfs / ramfs | logs, `/run`, scratch |
| Layering | **overlayfs** | read-only base + writable upper — the standard embedded pattern |
| Interop with Windows/host | FAT/exFAT | data exchange partitions only |
Key distinction: **raw NAND/NOR are not block devices** — they need erase-before-write,
have limited erase cycles and bad blocks, so you use MTD + UBI, not ext4.

## Q: Why is journaling important, and what are the modes?
A journal records intended metadata changes so a crash leaves a consistent filesystem
without a full fsck. ext4 `data=ordered` (default: metadata journaled, data written first),
`data=journal` (data too, slow but safest), `data=writeback` (fastest, can expose stale
data after a crash). Journaling protects the **filesystem**, not necessarily *your file's
contents* — that's what `fsync()` is for.

## Q: How do you make a device survive sudden power loss?
- Read-only rootfs (squashfs) + overlayfs or a separate writable data partition.
- Journaling or a log-structured/COW filesystem on the writable part.
- Atomic writes: write to a temp file → `fsync(fd)` → `rename()` → `fsync(dir)`.
  `rename` is atomic; without the fsyncs you can get a zero-length file.
- Mount `sync`/`commit=1` where it matters (costs write amplification).
- Power-fail-safe update scheme (A/B) and a capacitor-backed or FTL-safe eMMC where budget
  allows.
- Test it: pull power in a loop, hundreds of times, under write load. Interviewers love
  hearing that you actually did this.

## Q: Flash wear and how you avoid killing the device
Flash has limited P/E cycles (SLC ~100k, MLC/TLC far fewer) and writes amplify.
Reduce writes: no swap, logs to tmpfs or ring-buffered/rate-limited, `noatime` (or
`relatime`), avoid `sync` mounts, batch writes, keep the rootfs read-only, and leave
over-provisioned free space so wear levelling can work. Watch eMMC health via
`/sys/block/mmcblk0/device/life_time` and `mmc extcsd read`.

## Q: MTD / UBI / UBIFS — the layering
`MTD` = raw flash abstraction (`/dev/mtd0`, erase blocks, `flash_erase`, `nandwrite`).
`UBI` = volume management on top: wear levelling across the whole device, bad-block
handling, logical→physical erase-block mapping, `ubinize`/`ubiformat`/`ubiattach`.
`UBIFS` = the filesystem on a UBI volume (compression, journaling, fast mount).
Older: JFFS2 (mount time grows with size — bad above ~100 MB).
`mtd_debug`, `/proc/mtd`, `dd` + `nanddump` for images.

## Q: `sync` vs `fsync` vs `fdatasync` vs `O_SYNC` vs `O_DIRECT`
`sync()` flushes everything; `fsync(fd)` flushes one file's data **and** metadata;
`fdatasync` skips non-essential metadata (faster); `O_SYNC` makes every write durable
before returning; `O_DIRECT` bypasses the page cache (you handle alignment; used by
databases, rarely by embedded apps).

## Q: Mounting
`mount -t ext4 -o ro,noatime /dev/mmcblk0p2 /mnt`, `/etc/fstab`, `mount -o remount,rw /`,
bind mounts, `losetup` for image files, `findmnt`, `lsblk -f`, `blkid` (UUID/LABEL —
use those in fstab, not `/dev/sdX` which reorders).
Namespaces + `pivot_root` are how containers get their own mount tree.

## Q: Partitioning and images
MBR vs GPT; typical embedded layout: bootloader (raw offset or a FAT boot partition),
kernel/DTB (or in rootfs `/boot`), rootfs A, rootfs B, data. Build images with
`genimage`/`wic`, flash with `dd`, `bmaptool` (much faster — skips empty blocks), `fastboot`,
`uuu`/`imx-usb-loader`, or a vendor tool.

## Q: How do you find what's filling the disk?
`df -h`, `df -i`, `du -xh --max-depth=1 / | sort -h`, `ncdu`, and `lsof +L1` for deleted
files still held open. On embedded, it's almost always logs or a core dump directory.

See also: [boot.md](boot.md), [linux-basics.md](linux-basics.md),
[build-systems.md](build-systems.md)
