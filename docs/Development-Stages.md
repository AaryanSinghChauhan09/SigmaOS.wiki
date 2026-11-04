# SigmaOS Development Stages: 6-Stage Bootable Vertical Slice

SigmaOS development strictly adheres to Gall's Law: *"A complex system that works is invariably found to have evolved from a simple system that worked."*
Rather than building disjointed subsystems in isolation, each milestone is implemented as an end-to-end, runnable, reproducible vertical slice with automated verification.

---

## 🚀 Stage 1: Boot to a Serial Shell

**Machine Target:** `qemu-system-x86_64`, `q35`, serial COM1 console (115200 8N1), virtio devices.

### Architecture & Mechanisms
- Single bootloader entry path (Multiboot 1 & Multiboot 2 specification compliant).
- Firmware memory map and kernel parameters passed explicitly.
- Early COM1 serial initialization (`0x3F8`) and 80x25 VGA text console.
- Basic GDT/IDT exception handling (`#GP`, `#PF`, `#UD`, double fault).
- Physical frame allocator initialized from Multiboot memory map.
- Interactive sovereign kernel shell (`sigma> ` prompt).

### Test & Proof
- Command: `make qemu-smoke`
- Execution harness: `tests/boot/boot_to_shell_test.py`
- Acceptance: boots image in headless QEMU, validates serial markers, reaches interactive `sigma> ` prompt.

---

## 📦 Stage 2: Run a Real Userspace Program

**Execution Target:** Isolated Ring 3 user process with static ELF loading.

### Architecture & Mechanisms
- Strict x86_64 syscall ABI (`SYS_WRITE = 1`, `SYS_EXIT = 60`) via `SYSCALL/SYSRET` and `int 0x80` gate.
- Page table isolation with user/supervisor (`U/S`) bit protections and non-executable (`NX`) stack.
- Bounds-checked static ELF loader parsing `PT_LOAD` segments and validating memory permissions.
- Clean Ring 3 transition with isolated user stack.
- Return exit code to kernel init process.

### Test & Proof
- Program output: prints `"Hello from Ring 3"` to console and exits with code `0`.
- Proof: CI observes output string and exit code over serial console.

---

## 💾 Stage 3: Add Virtio Block and a Minimal Filesystem

**Storage Target:** QEMU virtio-blk device with persistent read/write operations.

### Architecture & Mechanisms
- PCI discovery for virtio block device (`Vendor 0x1AF4`, `Device 0x1001`).
- Virtqueue descriptor ring implementation with DMA-safe buffers and error reset.
- Polled completions progressing to interrupt-driven completion queue.
- Virtual Filesystem (VFS) layer abstracting mount points, file descriptors, and block cache.
- Minimal persistent filesystem (or validated initramfs cpio/ext2).

### Test & Proof
- Proof: CI test writes a test file to the virtual disk, reboots QEMU, mounts the disk, and reads the identical contents back.

---

## 🌐 Stage 4: Add Virtio Networking

**Network Target:** QEMU virtio-net NIC with userspace network stack.

### Architecture & Mechanisms
- Device discovery and VirtIO network split-queue configuration (RX/TX virtqueues).
- Ethernet frame transmission/reception with bounds-checked buffer allocation.
- Network protocol stack: ARP, IPv4, ICMP, UDP, and DHCP client.
- Diagnostic networking CLI: `ifconfig` / `ping` / `route` reporting link state, IP address, and gateway.

### Test & Proof
- Proof: QEMU user-mode networking allocates DHCP IP address; guest completes deterministic network exchange (ICMP ping or UDP echo).

---

## 📦 Stage 5: Small Package Format and Installer

**Distribution Target:** Deterministic, signed Sigma Package (`.spkg`) manager.

### Architecture & Mechanisms
- Package schema: metadata (name, version, license, dependencies), SHA256 file manifest, Ed25519 signature.
- Strict cryptographic signature verification prior to unpacking.
- Atomic installation: staging root verification, dependency validation, collision check, atomic rename.
- Transaction journal recording installed files and rollback state.

### Test & Proof
- Proof: install signed package, execute its binary, cleanly remove package, and verify corrupted/unsigned packages are rejected.

---

## 🔄 Stage 6: Recover from Failed Updates

**Resilience Target:** Transactional A/B system updates with automatic fallback.

### Architecture & Mechanisms
- Active system root (A) and known-good fallback root (B).
- Update artifacts downloaded, verified against cryptographic checksums, and applied to inactive slot.
- Bootloader selection updated only after post-install health verification.
- Automated watchdog/health check: on boot failure, automatically boots previous known-good slot.
- User data isolated on persistent `/home` partition unaffected by OS rollback.

### Test & Proof
- Proof: inject corrupted system update in QEMU; watchdog detects failure, automatically rolls back to active known-good system, retaining all user data.
