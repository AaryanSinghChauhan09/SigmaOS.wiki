# Phase 0–2 MicroVM Roadmap

Last reviewed: **2026-10-30**

The active scope is frozen in [[Development-Scope]] until the Phase-0 exit
criterion is met.

SigmaOS will establish a reliable virtual-machine host before expanding into
desktop and multi-distro breadth. This sequence follows the critical gaps found
in the repository’s own status documents.

## Phase 0 — prove execution

- [x] Build a real x86_64 Multiboot ISO.
- [x] Launch QEMU from CI instead of simulating boot stages.
- [x] Require serial markers for kernel entry and shell readiness.
- [ ] Boot a real userspace `init` process.
- [ ] Run one statically linked program from the image.
- [ ] Publish the first CI boot artifact and timing measurement.

## Phase 1 — virtio host foundation

- [ ] Complete Ring 3 transition, user page tables, and syscall entry.
- [ ] Replace simulated virtio-blk rings with MMIO/PCI discovery and DMA-safe
  queues.
- [ ] Replace synthetic virtio-net packets with interrupt-driven RX/TX and a
  QEMU `-netdev` integration test.
- [ ] Add a bounded dynamic ELF loader with segment permissions, argument
  limits, and fail-safe `exec` rollback.
- [ ] Add a minimal read-only filesystem path sufficient to load `init` and a
  static workload.

## Phase 2 — earn trust

- [ ] Add fuzz targets for ELF headers, package metadata, syscall decoding, and
  virtio descriptors.
- [ ] Publish reproducible boot, memory, syscall, and network measurements.
- [ ] Add a hardware-support matrix with exact QEMU machine/device arguments.
- [ ] Keep desktop, GPU, Wi-Fi, and broad distro parity marked prototype or
  unverified until execution evidence exists.

## Evidence rules

Unit tests validate algorithms and invariants. They do not prove MMIO, DMA,
interrupt routing, boot, or hardware compatibility. A feature may be called
implemented only after a repeatable integration test produces an artifact.
