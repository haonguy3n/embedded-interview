# Linux User-Space Basics (commands, files, permissions)

## Q: Everything is a file — what does that actually mean?
Devices (`/dev/ttyS0`), pipes, sockets, kernel state (`/proc`, `/sys`) are all accessed
through the same fd-based API: `open/read/write/close/ioctl/mmap/poll`. That's why one
`epoll` loop can watch a timer, a signal, a socket and a GPIO line.
File types: `-` regular, `d` dir, `c` char device, `b` block device, `l` symlink,
`p` FIFO, `s` socket.

## Q: Permissions
`rwx` for user/group/other, plus:
- **setuid** (4) — run as the file's owner (`/usr/bin/passwd`); a security landmine.
- **setgid** (2) — run as the group, or on a directory: new files inherit the group.
- **sticky** (1) — on a directory, only the owner can delete (`/tmp`).
`chmod 755 f`, `chmod u+s`, `chown user:group f`, `umask 022` (default mask subtracted).
On a **directory**: `r` = list names, `w` = create/delete entries, `x` = traverse/enter.
You can delete a file you can't write if you can write its directory — a classic question.
Beyond that: ACLs (`setfacl`), **capabilities** (`CAP_NET_RAW`, `setcap cap_net_bind_service=+ep`
so a daemon can bind port 80 without root — the right answer for embedded services), and
LSMs (SELinux/AppArmor/smack).

## Q: Filesystem hierarchy
`/bin /sbin /lib /usr` (system), `/etc` (config), `/var` (logs, spool — the writable one on
embedded), `/tmp` (often tmpfs), `/dev`, `/proc` (processes + kernel), `/sys` (device model),
`/mnt`, `/opt`, `/root`, `/home`, `/boot`, `/run` (tmpfs runtime state).

## Q: Hard link vs soft link
Hard link = another directory entry pointing to the same **inode**; same filesystem only,
no directories, file data lives until the link count hits 0 **and** no process holds it
open (that's why deleting a log doesn't free space until you restart the writer — a classic
"disk full but `du` shows nothing" answer; find it with `lsof +L1`).
Soft link = a small file containing a path; can cross filesystems, can dangle.

## Q: The commands they'll expect you to fire off
```bash
grep -rn "pattern" .        find / -name "*.ko" -mtime -1
sed -i 's/a/b/g' f          awk '{sum+=$3} END{print sum}' f
sort | uniq -c | sort -rn   cut -d: -f1 /etc/passwd     tr -d '\r'
xargs -I{} cmd {}           tee     head/tail -f       wc -l
tar czf a.tgz dir/          dd if=img of=/dev/sdX bs=4M status=progress conv=fsync
df -h / du -sh * / lsblk / mount / findmnt
ps aux / top / htop / pidstat / kill -9 / pkill -f / nohup / jobs / fg / bg
chroot / systemctl / journalctl -b -f / dmesg -w
ln -s / readlink -f / stat / file / md5sum / hexdump -C / xxd / strings
scp / rsync -av / ssh -L / sftp
```
Pipes, redirection (`>`, `>>`, `2>&1`, `<`, `|`, `&&`, `||`, `;`), `$?`, `$(...)`.

## Q: Where do you look when something is wrong?
`dmesg -T` (kernel), `journalctl -b -p err` or `/var/log/messages` (userspace),
`/proc/<pid>/`, `/sys/class/...`, `systemctl status`, `top`, `iostat`, `vmstat 1`,
`df -h` and `df -i` (inodes — full inode table on a filesystem with many small files is a
sneaky one), `free -h`.

## Q: Shell scripting things they check
```bash
#!/bin/sh
set -eu                    # exit on error, error on unset var (add -o pipefail in bash)
"$var"                     # always quote
[ -f "$f" ] && ...         # test
trap 'cleanup' EXIT INT TERM
while read -r line; do ...; done < file
case "$1" in start) ...;; stop) ...;; *) usage;; esac
```
On embedded, `/bin/sh` is usually **BusyBox ash**, not bash — no arrays, no `[[ ]]`,
no `${var,,}`. Write POSIX sh or you'll ship a script that only works on your laptop.

## Q: What's BusyBox?
One binary implementing ~300 utilities, selected by argv[0] via symlinks. Saves megabytes.
Its applets are simplified — missing flags is the usual surprise. `busybox --list`.

## Q: Static vs dynamic linking (embedded angle)
Static: one self-contained binary, no runtime resolution, larger per-binary but no
`.so` needed; great for a single-application device or an initramfs, and immune to library
version skew. Dynamic: shared pages across processes, smaller total image, updatable
independently, needs the loader (`ld.so`), `LD_LIBRARY_PATH`/`rpath`, and `ldd`.
`ldd`, `readelf -d`, `nm -D`, `objdump -p`, `LD_DEBUG=libs`. `LD_PRELOAD` for interposing
(mocking hardware calls in tests — a nice trick to mention).
Also know **glibc vs musl vs uClibc-ng**: musl is small, static-friendly and strict;
glibc is big and compatible. Mixing toolchain libc with target libc is the #1 cause of
"cannot execute binary file" / mysterious crashes.

## Q: Cross-compiling — what can go wrong?
Wrong triplet (`arm-linux-gnueabihf` vs `aarch64-linux-gnu`), soft-float vs hard-float ABI,
host headers/libs leaking into the build (`--sysroot`), `configure` running target binaries,
mismatched libc version (`GLIBC_2.34 not found`), missing `-march`/`-mtune`.
`file ./binary` and `readelf -h` tell you what you actually built.

## Q: Users, services and startup on a device
Don't run your app as root: create a system user, grant capabilities, use systemd
sandboxing. Read-only rootfs with a writable overlay or a separate data partition is the
standard robust design; put logs on tmpfs or rate-limit them so flash doesn't wear out.

See also: [filesystems.md](filesystems.md), [processes-threads.md](processes-threads.md),
[linux-debugging.md](linux-debugging.md)
