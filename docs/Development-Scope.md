# SigmaOS Development Scope

## Phase-0 freeze

Until SigmaOS boots a real userspace workload in QEMU, new implementation work
is limited to:

- x86_64 boot and kernel entry;
- Ring 3, user page tables, and syscall entry/return;
- bounded static/musl ELF loading;
- interrupt-driven virtio-block and virtio-net;
- minimal filesystem, init, and userspace shell;
- reproducible CI, benchmark, fuzzing, and security evidence.

Distro-persona expansion, creative-suite expansion, encyclopedia revisions,
physical GPU/Wi-Fi support, and superiority claims are deferred. Existing code
is preserved, but new changes outside this boundary should wait until the
Phase-0 exit criterion is met.

The local equivalent of the CI gate is:

```sh
make qemu-smoke
```

The command must build an ISO, launch real QEMU, and observe kernel serial
markers. A missing QEMU installation is an unavailable test, never a pass.
