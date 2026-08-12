# Linux Device Drivers

## Q: Types of devices
- **Character** — byte stream, unbuffered, `open/read/write/ioctl` (serial, I2C, GPIO,
  sensors). Most embedded drivers.
- **Block** — fixed-size blocks, random access, goes through the I/O scheduler and page
  cache (eMMC, SD, NVMe).
- **Network** — no `/dev` node; registers a `net_device` and exchanges `sk_buff`s.
Plus the framework-based ones (which is what you should actually write):
input, IIO (sensors), hwmon, PWM, RTC, watchdog, LED, regulator, clk, pinctrl, V4L2, ALSA,
MTD, gpiochip. **Using the right subsystem instead of a bespoke char device is the answer
interviewers want.**

## Q: Major/minor numbers
Major = which driver, minor = which instance. `ls -l /dev/ttyS0` shows `4, 64`.
```c
alloc_chrdev_region(&devt, 0, 1, "mydev");   // dynamic, preferred
cdev_init(&c, &fops); cdev_add(&c, devt, 1);
device_create(cls, NULL, devt, NULL, "mydev%d", 0);  // makes udev create /dev/mydev0
```

## Q: A minimal character driver
```c
static ssize_t my_read(struct file *f, char __user *buf, size_t len, loff_t *off)
{
    if (copy_to_user(buf, kbuf, n)) return -EFAULT;
    *off += n;
    return n;                     // bytes read; 0 == EOF; negative errno on error
}
static const struct file_operations fops = {
    .owner = THIS_MODULE, .open = my_open, .release = my_release,
    .read = my_read, .write = my_write, .unlocked_ioctl = my_ioctl,
    .poll = my_poll, .mmap = my_mmap, .llseek = no_llseek,
};
```
`__user` marks user pointers (checked by `sparse`); never dereference one directly.
Return **negative errno** from kernel functions, and remember `read` can legitimately
return fewer bytes than asked.

## Q: `ioctl` — how do you define one properly?
```c
#define MYDEV_IOC_MAGIC 'k'
#define MYDEV_GET_VAL _IOR(MYDEV_IOC_MAGIC, 1, int)
#define MYDEV_SET_VAL _IOW(MYDEV_IOC_MAGIC, 2, int)
```
Encode direction and argument size in the number; validate the magic and command; use
fixed-width types in the structs (`__u32`, no pointers, no `long`) so 32-bit user space on
a 64-bit kernel works (otherwise you need `compat_ioctl`). Once shipped, an ioctl is
**forever** — it's user-space ABI.

## Q: sysfs vs procfs vs debugfs vs configfs
- **sysfs** (`/sys`) — one value per file, device model attributes. The right place for
  small device knobs. `DEVICE_ATTR_RW(name)` + `show`/`store`.
- **procfs** (`/proc`) — process info; new driver files here are discouraged.
- **debugfs** (`/sys/kernel/debug`) — no stability guarantees, perfect for development.
- **configfs** — user-created kernel objects (USB gadgets, target).
Rule of thumb they like: "one value per sysfs file, no ABI-breaking changes, document it in
`Documentation/ABI/`".

## Q: The Linux device model — bus, driver, device
The kernel matches a **device** (from device tree, ACPI, PCI enumeration, USB descriptors)
against a **driver** on a **bus**. On match, `probe()` runs; on removal, `remove()`.
```c
static const struct of_device_id my_of_match[] = {
    { .compatible = "vendor,mydev" }, { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static struct platform_driver my_driver = {
    .probe = my_probe, .remove = my_remove,
    .driver = { .name = "mydev", .of_match_table = my_of_match, .pm = &my_pm_ops },
};
module_platform_driver(my_driver);
```
**Platform devices** are the non-discoverable, memory-mapped, on-SoC peripherals described
by the device tree (as opposed to self-describing PCI/USB).

## Q: What does a typical `probe()` do?
```c
static int my_probe(struct platform_device *pdev)
{
    struct my_priv *p = devm_kzalloc(&pdev->dev, sizeof(*p), GFP_KERNEL);
    if (!p) return -ENOMEM;
    p->regs = devm_platform_ioremap_resource(pdev, 0);   // map registers
    if (IS_ERR(p->regs)) return PTR_ERR(p->regs);
    p->clk = devm_clk_get_enabled(&pdev->dev, NULL);
    p->irq = platform_get_irq(pdev, 0);
    devm_request_threaded_irq(&pdev->dev, p->irq, NULL, my_isr, IRQF_ONESHOT, "mydev", p);
    p->gpio = devm_gpiod_get(&pdev->dev, "reset", GPIOD_OUT_HIGH);
    platform_set_drvdata(pdev, p);
    return devm_device_add_group(...) /* or register with a subsystem */;
}
```
Everything `devm_*` is auto-released on remove or probe failure — the modern idiom, and
naming it signals you've read recent kernel code. `-EPROBE_DEFER` is the return value when
a dependency (regulator, clock, GPIO) isn't ready yet; the kernel retries later.

## Q: How do you access hardware registers from a driver?
```c
void __iomem *base = devm_ioremap_resource(dev, res);
u32 v = readl(base + REG);       // readb/w/l/q, writeb/w/l/q — include barriers
writel(v | BIT(3), base + REG);
```
Never a raw pointer dereference: `readl/writel` handle ordering, endianness and
architecture quirks. `readl_relaxed` skips barriers when you know ordering doesn't matter
(hot paths). `regmap` is the higher-level abstraction for I2C/SPI/MMIO register maps with
caching and debugfs.

## Q: How does a driver sleep waiting for data?
```c
wait_event_interruptible(priv->wq, priv->data_ready);   // sleeps, wakes on condition
wake_up_interruptible(&priv->wq);                       // from the ISR / thread
```
Plus `.poll` implemented with `poll_wait()` so user space can `select`/`epoll` the device,
and `O_NONBLOCK` handling returning `-EAGAIN`. This trio (blocking read, poll, nonblocking)
is a favourite driver-writing interview exercise.

## Q: How do you notify user space of an event?
`poll`/`epoll` on the char device, `sysfs_notify()` + `POLLPRI` on a sysfs attr (how GPIO
edge events used to work), an input event, a uevent (`kobject_uevent`) picked up by udev,
netlink, or the IIO/V4L2 buffered interfaces. Signals to a registered PID exist but are
crude.

## Q: GPIO — old vs new API
Legacy integer-based `gpio_request/gpio_set_value` and `/sys/class/gpio` are **deprecated**.
Use the descriptor API in the kernel (`gpiod_get`, `gpiod_set_value`, consumer names from
the device tree `reset-gpios = <&gpio1 5 GPIO_ACTIVE_LOW>;` — active-low handled for you)
and **libgpiod** (`/dev/gpiochip*`, `gpiodetect`, `gpioget`, `gpioset`, `gpiomon`) from user
space. Saying "sysfs GPIO is deprecated, use libgpiod" is a quick credibility marker.

## Q: Power management in a driver
`struct dev_pm_ops` with `.suspend`/`.resume`, or runtime PM
(`pm_runtime_get_sync`/`put_autosuspend`) so the device powers down when idle. On embedded
this is where battery life is won or lost.

## Q: Can you write a driver in user space?
Yes, and often you should: **UIO** (interrupt + mmap'ed registers), **VFIO** (with IOMMU
protection), `spidev`/`i2c-dev`, libgpiod, `/dev/mem` (dev only), and the whole
`libusb`/`libmtd` family. Trade-off: no kernel subsystem integration, worse latency,
no scheduler priority for the IRQ path — but far easier to develop, debug, and update.

## Q: What are the concurrency hazards in a driver?
Two processes opening the device, an ISR racing the read path, remove/unbind while an
ioctl is in flight (use reference counting and `cdev`'s module owner), and `copy_to_user`
sleeping while you hold a spinlock. Protect the private struct with a mutex for the
process-context paths and a spinlock (`_irqsave`) for the ISR-shared bits.

See also: [kernel-modules.md](kernel-modules.md), [device-tree.md](device-tree.md),
[../embedded/interrupts.md](../embedded/interrupts.md)
