# Concurrency, blocking and resources

Threading bugs are the ones that survive review, pass CI, and show up at a customer site
three months later. You do not debug your way out of them — you design your way out, with a
small number of rules applied without exception.

Examples from `~/Projects/embedded-base` (**sentinel**) and `~/Projects/firmware-base`.

---

## 1. Do not poll. Block on a descriptor

sentinel's rule 3 is the reason the project exists:

> When the `EventLoop` has nothing to do, it blocks inside `epoll_wait(-1)` and uses no CPU
> at all. Everything wakes the loop through a file descriptor: timerfd for timers, signalfd
> for signals, eventfd for messages.
>
> So: no sleeps, no busy loops, no short epoll timeouts.

Why this matters more on embedded than anywhere else: a 100 ms poll loop on a battery device
never lets the CPU reach a deep idle state. It costs you power and thermal headroom forever,
and it is invisible in testing because everything *works*.

The trick that makes it possible: **everything becomes a file descriptor.**

| Want | Descriptor |
|---|---|
| a timer | `timerfd_create` |
| a signal (SIGTERM) | `signalfd` |
| "another thread has work for you" | `eventfd` |
| a child exiting | `pidfd_open` |
| an inotify event, a socket, a serial port | already one |

Then one `epoll_wait(-1)` handles all of them, in one thread, with no locking between them.

```cpp
class EventLoop {
public:
    static expected::Expected<std::unique_ptr<EventLoop>> Create();
    void Run();
    void Stop();
    void Post(std::function<void()> fn);
    error::Error AddFd(int fd, uint32_t events, std::function<void()> cb);
    ...
};
```

`Post` is the cross-thread door: it takes the mutex, appends to a vector, and writes 8 bytes
to the eventfd to wake the loop. The callback then runs **on the loop thread**, so the
handler itself needs no locking at all.

> **The single-threaded event loop is the cheapest concurrency design that works.** Most
> "we need a thread pool" instincts on embedded are wrong. One loop, everything as an fd,
> and worker threads only for genuinely CPU-bound work.

### And it is enforced

`EventsTest.IdleLoopConsumesNoCpu` fails the build if the loop burns more than 10 ms of CPU
across a 300 ms idle window. **A rule nobody checks is a rule that decays.** If a property
matters, write the test that fails when someone breaks it.

---

## 2. Where the lock goes

firmware-base states the rule that prevents most self-deadlocks:

> Public member functions should lock mutexes. Private functions should not. Public member
> functions can call private member functions. Private member functions should *not* call
> public member functions.

Read the last sentence again — that is the deadlock. A public method takes the lock, calls a
private helper, which calls another public method, which takes the same lock again.
`std::mutex` is **not** recursive, so this is not "slow", it is a hang.

sentinel follows the same discipline:

```cpp
expected::ExpectedBool DirectoryObjectStore::Exists(ObjectId id) const {
    const std::lock_guard lock {mutex_};      // public: locks
    return common::path::FileExists(Path(id));   // private helper: does not
}
```

The convention makes the answer to "is the lock held here?" a property of the function's
*visibility*, so you can tell by looking at the declaration. That is the whole value — a
rule you can check without reading the body.

If you genuinely need re-entrancy, the fix is to split the function into a public locking
wrapper and a private `_Locked` core that both paths call. **Never reach for
`std::recursive_mutex`** — it is almost always a design smell that hides how many invariants
are broken mid-call.

---

## 3. Never call out while holding a lock

The rule with the highest bug-per-violation ratio. If you invoke a callback, a virtual
method, or anything a caller supplied while holding your mutex, you have handed a stranger
your lock. They may call back into you (deadlock), block on I/O (priority inversion), or take
their own lock in the other order (classic ABBA).

firmware-base's `DeadlineQueue::Svc` does it correctly — collect under the lock, dispatch
outside it:

```cpp
void DeadlineQueue::Svc()
{
	std::vector<boost::shared_ptr<Eagle::Fn::IFn0<void>>> dispatch;

	{
		boost::mutex::scoped_try_lock lock(m_mutex);
		if (!lock || (m_deadlineQueue.Empty() && m_deferredExpireQueue.Empty()))
		{
			return;
		}
		// ... move expired handlers into `dispatch`
	}   // <-- lock released here

	// handlers run with no lock held
}
```

Two techniques in one function:

- **The bare scope block `{ }`** to bound the critical section tightly. `lock_guard` releases
  at end of scope, so give it the smallest scope that works.
- **`scoped_try_lock`** — this runs on a service tick. If the lock is busy, returning and
  retrying next tick is better than stalling the service thread. Blocking is a choice, not a
  default.

---

## 4. `atomic` for flags, mutex for invariants

```cpp
std::atomic<bool> stop_ {false};      // one flag, one writer, many readers
std::mutex mutex_;                    // guards posted_ and handlers_ together
std::vector<std::function<void()>> posted_;
```

The distinction:

- **`atomic`** protects *one* variable. `stop_` is checked in the loop condition and set from
  a signal handler or another thread. No invariant spans it.
- **`mutex`** protects a *relationship between* variables — "the size field matches the
  buffer contents", "these two maps agree". Two atomics do not compose: reading each
  atomically still gives you a torn view of the pair.

Writing `volatile` for either is wrong. `volatile` means "the compiler must not cache this
access" — it is for memory-mapped hardware registers. It provides **no atomicity and no
memory ordering** between threads. This is a favourite interview question and a lot of
production code gets it wrong.

---

## 5. Queue depth, and where the idle time actually is

A worked example, because it changes how you think about throughput.

sentinel's USB gadget writes bulk data to an endpoint. The obvious implementation is
`write()` per chunk. It was slow, and the instinct was "split the chunks smaller".

Wrong diagnosis. **The bus was idle *between* writes, not inside one.** With a single
synchronous `write()`, the sequence is: submit → controller transfers → completes →
userspace wakes → submits again. The controller has nothing queued during that last hop, so
it sends nothing.

The fix was queue depth, not chunk size — Linux AIO with several requests outstanding:

```cpp
static expected::Expected<std::unique_ptr<AioWriteQueue>> Create(int fd, size_t depth, size_t slot);
```

`Submit` copies into an owned slot and returns as soon as the kernel accepts it. It blocks
only when every slot is busy. So `Write` now means "**accepted**", not "on the wire" — the
same semantics as `send()` on a socket.

Three consequences you have to design for, and they generalise to any queued interface:

- **Ownership**: the kernel is reading your buffer after you return, so the queue copies into
  a slot it owns. The caller's frame can go out of scope safely.
- **Backpressure**: a bounded ring. Full means block. Unbounded means a producer faster than
  the bus grows memory until the OOM killer arrives.
- **Errors arrive late**: a failure is discovered when the completion is reaped, long after
  `Submit` returned success. The queue latches it and surfaces it on a later `Submit` or
  `Drain`. Any async API you design needs an answer to "where does a late error surface?"

And ordering: the terminating zero-length packet must **drain the queue first**. A ZLP that
overtakes its own data ends the transfer early on the host — a corruption bug with no error
anywhere.

---

## 6. File descriptors are resources — wrap them

Every raw `int fd` in a class is a leak or a double-close waiting for an early return.

```cpp
class TempFd {
public:
    ~TempFd() { if (fd_ >= 0) ::close(fd_); }
    TempFd(const TempFd &) = delete;          // <-- the important line
    TempFd &operator=(const TempFd &) = delete;
private:
    int fd_ {-1};
};
```

Without the deleted copy, copying the object gives two owners of one descriptor, both
destructors close it, and the second `close()` hits a descriptor the kernel has already
handed to something else. That is a bug that manifests as *unrelated* code reading the wrong
file.

Two habits while you are there:

- **`O_CLOEXEC` on every open.** Without it, a descriptor survives `fork`+`exec` into a child
  process — which is how a config file ends up held open by an unrelated helper, and how a
  socket stays bound after the owner exits.
- **Lifetime rules go in the header**, because they cannot be inferred. sentinel's USB header
  documents the one that would otherwise cost a day:

  > **The function lives exactly as long as `ep0` is open.** Close `ep0` and the kernel tears
  > the function down.

  That is why the whole setup sequence runs inside the service and not in a setup tool that
  exits. Nothing in the code says it; only the comment can.

---

## 7. Ordering constraints that produce no error

The nastiest category on embedded: doing things in the wrong order and getting no diagnostic
at all. From the same USB work:

- **Bind the controller before the descriptors land** → the host enumerates a function with
  no endpoints. No error anywhere.
- **Swap two endpoint descriptors** → `ep1` becomes OUT instead of IN, so the data direction
  reverses. No build error, no runtime error. sentinel pins it with a unit test
  (`FunctionFsDescriptorsTest`) precisely because nothing else would catch it.
- **Write a version field as `0x0100` instead of `1`** → the whole descriptor block fails
  with a bare `EINVAL` and no clue which field.

When you find one of these, you have three options, in order of preference:

1. **Make the order impossible to get wrong** — one function that does the whole sequence,
   with no public way to do the steps individually.
2. **Pin it with a test** that fails if the order changes.
3. **Document it on the declaration** — last resort, and only when 1 and 2 cannot apply.

Doing none of the three means the next person rediscovers it with an oscilloscope.

---

## Interview framing

*"How do you avoid deadlocks?"* — do not answer "always lock in the same order". True, but
everyone says it. Better:

> "Mostly by not having many locks. The design I reach for first is a single-threaded event
> loop with everything — timers, signals, cross-thread messages — turned into a file
> descriptor and one `epoll_wait`. Handlers run on the loop thread so they need no locking
> at all. Where I do need a mutex, I follow a rule I've seen written down: public methods
> lock, private ones never do, and a private method never calls a public one — that last
> part is the self-deadlock. And I never invoke a callback while holding a lock; I collect
> under the lock into a local vector and dispatch after releasing it."

Then have a bug story ready. The AIO one above works well because the naive diagnosis
(chunks too big) was wrong and the measurement pointed somewhere else.
