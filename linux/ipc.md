# Linux IPC

## Q: List the IPC mechanisms and when you'd use each
| Mechanism | Direction | Speed | Use when |
|---|---|---|---|
| Pipe (`\|`, `pipe()`) | one-way, related processes | fast | shell-style streaming |
| FIFO / named pipe (`mkfifo`) | one-way, unrelated | fast | simple producer→consumer via the filesystem |
| Unix domain socket | bidirectional, unrelated | fast | **the default choice**: local RPC, fd passing, credentials |
| TCP/UDP socket | bidirectional, over network | slower | across machines |
| Shared memory (`shm_open`+`mmap`) | shared | **fastest** (no copy) | bulk data, video frames; needs its own sync |
| Message queue (POSIX `mq_*`) | message-oriented | fast | prioritized, bounded queues, `select`able |
| Signal | notification only | — | async events, no payload beyond `siginfo` |
| Eventfd / pipe self-pipe | notification | fast | wake an event loop from a thread/signal |
| `sem_*` / futex / file lock | sync | fast | protecting shared memory |
| D-Bus | messages + naming | slow-ish | desktop/system services, discoverability |
| Netlink | kernel↔user | fast | network config, udev, custom kernel notifications |

Default answer if they ask you to pick one: **Unix domain socket** — bidirectional,
connection-oriented or datagram, works with `poll`/`epoll`, supports credential checking
(`SO_PEERCRED`) and passing file descriptors (`SCM_RIGHTS`), and permissions come from the
filesystem. Move to shared memory only when you've measured that the copy is the bottleneck.

## Q: Pipe details
```c
int fd[2]; pipe(fd);                 // fd[0] read, fd[1] write
if (fork() == 0) { close(fd[0]); dup2(fd[1], STDOUT_FILENO); execlp(...); }
```
64 KB buffer by default; writes ≤ `PIPE_BUF` (4096) are atomic; reading a pipe whose write
ends are all closed returns 0 (EOF); writing to a pipe with no readers raises `SIGPIPE`.
Blocking by default — that's the built-in flow control.

## Q: Shared memory — POSIX vs System V, and how do you synchronize it?
```c
int fd = shm_open("/mydata", O_CREAT|O_RDWR, 0600);
ftruncate(fd, size);
void *p = mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
```
POSIX (`shm_open`, appears in `/dev/shm`) is the modern one; SysV (`shmget/shmat`, `ipcs`)
is legacy but still asked about. Shared memory has **no synchronization of its own** —
pair it with a POSIX semaphore (`sem_init(&s, 1, 1)` in the shared region), a
pthread mutex with `PTHREAD_PROCESS_SHARED`, or a lock-free ring buffer with atomics.
Also: `memfd_create` + `SCM_RIGHTS` is the modern zero-copy handoff, and `MAP_ANONYMOUS |
MAP_SHARED` works for parent/child without a name.

## Q: How does a process pass a file descriptor to another process?
`sendmsg`/`recvmsg` on a Unix socket with an `SCM_RIGHTS` control message. This is how
systemd socket activation, Wayland, and container runtimes hand off sockets, and how you
give an unprivileged process access to a device it couldn't open itself.

## Q: `select` vs `poll` vs `epoll`
- `select` — fd_set bitmap limited to `FD_SETSIZE` (1024), rescans everything: O(n),
  destroys its arguments each call.
- `poll` — array of `pollfd`, no fd limit, still O(n) per call.
- `epoll` — kernel-side registered set, O(1) ready notification, scales to 100k fds.
  `epoll_create1`, `epoll_ctl(ADD/MOD/DEL)`, `epoll_wait`.
  **Level-triggered** (default: keeps reporting while data remains) vs **edge-triggered**
  (`EPOLLET`: reports only on a change → you *must* drain with non-blocking reads until
  `EAGAIN`, or you hang). `io_uring` is the modern high-performance successor.
Everything is an fd on Linux — `timerfd`, `signalfd`, `eventfd`, `inotify`, `pidfd` —
which lets one event loop handle timers, signals and I/O uniformly. Say this.

## Q: Blocking vs non-blocking vs async I/O
Blocking (simple, one thread per connection), non-blocking + readiness (`epoll` — the
standard server model), async completion (`io_uring`, POSIX AIO). `O_NONBLOCK` makes reads
return `EAGAIN` instead of sleeping.

## Q: How do two processes on an embedded board share a camera frame with no copies?
`memfd`/dmabuf allocated by the producer, fd passed over a Unix socket, `mmap`ed by the
consumer; synchronization via a small control message per frame. In V4L2/DRM this is the
**dma-buf** framework — the standard zero-copy buffer sharing mechanism between drivers and
processes, and a strong thing to name for a multimedia embedded Linux role.

## Q: Message queue vs socket for a local daemon?
POSIX mq gives you priorities, bounded depth and message boundaries with less code; sockets
give you a network upgrade path, fd passing, and better tooling. Most production embedded
Linux stacks end up on Unix sockets or D-Bus for control and shared memory for bulk data.

## Q: What is D-Bus and why is it everywhere in embedded Linux?
A message bus with a broker: well-known names (`org.freedesktop.NetworkManager`), object
paths, interfaces, methods, signals, properties, and introspection, plus policy-based access
control. Used by systemd, NetworkManager, BlueZ, ConnMan, oFono. Downsides: latency and
copies through the daemon — not for data planes. `busctl`, `gdbus`, `dbus-monitor`,
`sd-bus`/GDBus for code.

## Q: Netlink?
A socket family for kernel↔user messaging: `NETLINK_ROUTE` (ip/route/link — what `iproute2`
uses), `NETLINK_KOBJECT_UEVENT` (udev hotplug), generic netlink for your own driver's
control plane. Better than `ioctl` for extensible, multicast, async notifications.

See also: [processes-threads.md](processes-threads.md), [networking.md](networking.md)
