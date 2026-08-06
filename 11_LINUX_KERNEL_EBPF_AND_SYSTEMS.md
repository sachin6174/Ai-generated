# Category 11 — Linux Kernel, eBPF & Systems Engineering Benchmarks

This benchmark category evaluates an AI model's low-level operating system internals knowledge: eBPF (Extended Berkeley Packet Filter) XDP programs, kprobes, Linux Character Device Drivers, kernel spinlocks, and sysfs/procfs kernel interfaces.

---

## 🧪 Benchmark Prompt 11.1: eBPF XDP High-Throughput Packet Filter & Ring Buffer Telemetry Engine

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** eBPF / BPF C Programming, XDP (eXpress Data Path), BPF Maps, Ring Buffer Events, User-space Loader.

### Prompt Text:
```text
Write a complete eBPF C program (`xdp_filter.bpf.c`) and user-space C/Python loader (`loader.py`) for a high-performance XDP (eXpress Data Path) DDoS mitigation filter.

Requirements:
1. eBPF Kernel Program (`xdp_filter.bpf.c`):
   - Attaches to network interface at `XDP` layer before SKB allocation.
   - Parses Ethernet, IPv4, and TCP/UDP headers using strict memory bounds checks to satisfy the eBPF Verifier (`ctx->data + offset <= ctx->data_end`).
   - BPF Map 1 (`BPF_MAP_TYPE_HASH`): Maintains a rate-limiting IP blacklist. If an incoming IP exceeds 1,000 packets/sec, return `XDP_DROP`.
   - BPF Map 2 (`BPF_MAP_TYPE_RINGBUF`): Emits packet metadata (src_ip, dst_ip, src_port, dst_port, payload_len, timestamp) for dropped packets to user-space.
2. User-Space Python Loader (`loader.py`):
   - Uses `bcc` or `libbpf` to compile and attach the XDP program to an interface (e.g. `eth0`).
   - Listens to the BPF Ring Buffer and prints ANSI-colored real-time alert events.
   - Implements clean detachment on `Ctrl+C` (`XDP_FLAGS_UPDATE_IF_NOEXIST`).

Provide 100% complete, runnable code without missing struct definitions or unverified bounds.
```

### Why AIs Struggle:
- **eBPF Verifier Rejections:** AI models almost universally write pointer arithmetic without explicit bounds checks (`if (data + sizeof(...) > data_end) return XDP_PASS;`), causing the eBPF verifier to reject the program at load time.

---

## 🧪 Benchmark Prompt 11.2: Linux Character Device Driver with Thread-Safe Ring Buffer & ioctl Control

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Linux Kernel Module Development (`.ko`), Memory Allocation (`kmalloc`/`kfree`), Spinlocks, Copy-to/from-User.

### Prompt Text:
```text
Write a complete, compilable C source file for a Linux Kernel Module (`vring_driver.c`) implementing a character device `/dev/vring0`.

Technical Specifications:
1. Module Initialization & Cleanup:
   - Dynamic major number allocation (`alloc_chrdev_region`).
   - Creates device class and `/dev/vring0` device node (`class_create`, `device_create`).
2. Kernel Space Ring Buffer:
   - Pre-allocates a 64KB kernel memory ring buffer using `kmalloc(GFP_KERNEL)`.
   - Protects buffer access using kernel spinlocks (`spin_lock_irqsave` / `spin_unlock_irqrestore`).
3. File Operations (`struct file_operations`):
   - `.open`, `.release`.
   - `.read`: Copies bytes from kernel ring buffer to user space using `copy_to_user()`.
   - `.write`: Copies bytes from user space into kernel ring buffer using `copy_from_user()`.
   - `.unlocked_ioctl`: Handles custom commands: `IOCTL_RESET_BUFFER` and `IOCTL_GET_STATS`.

Provide a complete `Makefile` alongside the driver code.
```

### Why AIs Struggle:
- **Kernel Concurrency & IRQ Safety:** Models often use `mutex_lock` in interrupt contexts or forget `copy_from_user`/`copy_to_user` safety checks, causing kernel panics (OOPS).
