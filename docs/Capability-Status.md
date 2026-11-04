# SigmaOS Capability Status

Last verified: **2026-10-30**

This page is the operational truth source for comparisons with Debian, Arch,
Linux Mint, Omarchy, and other operating systems. A design document, mock
implementation, or compatibility model is not treated as a shipped feature.

## Verification levels

| Level | Meaning |
| --- | --- |
| Implemented | Code exists and has a repeatable test or integration result. |
| Partial | A bounded subset works; important hardware or integration work remains. |
| Prototype | Experimental code exists but is not release-ready. |
| Model-only | The repository contains an architectural model, not a working implementation. |
| Unimplemented | No verified implementation exists yet. |

## Current evidence

- The main library passes `CARGO_BUILD_JOBS=1 cargo check --lib`.
- The repository now contains a real QEMU boot harness that builds a
  Multiboot ISO, launches `qemu-system-x86_64`, sends `status` over serial, and
  requires kernel markers. It no longer treats a timed Python simulation as a
  boot pass.
- The full workspace test build is resource-intensive and must be run in CI or
  on a suitably provisioned builder.
- Formatting is not currently clean across the whole repository.
- The checked-in capability evidence in `reports/capability/truth_table.json`
  records boot, scheduler, VFS, desktop, installer, networking, storage, and
  graphics gaps. Those entries take precedence over aspirational roadmap text.
- Package installation now resolves the dependency closure before commit,
  records the previous package state, and supports exact transaction rollback.
- x86_64 syscall MSR configuration now has a validated `STAR`/`LSTAR`/`FMASK`
  abstraction and an explicit unsafe installation boundary; boot integration
  and a real Ring-3 workload remain outstanding.
- The Multiboot proof kernel now configures a 32-bit GDT/TSS/IDT DPL3 gate and
  attempts a real `iret` transition into a test workload; CI must observe the
  userspace-to-kernel `int 0x80` marker before this is promoted.
- The ELF path now has a bounds-checked ELF64/x86_64 `PT_LOAD` validation plan
  with W^X and executable-entry checks, plus a checked zero-initialized image
  materialization step and a page-level mapping plan with merged permissions.
  It does not yet install page-table mappings or execute a userspace image.
- The musl relocation engine now applies checked `R_X86_64_RELATIVE` entries,
  resolves indexed symbols through the global symbol table, and fails closed
  for unresolved symbols; dynamic linking is not yet verified end-to-end.
- SigmaOS now has a release-channel policy for signed, architecture-specific
  manifests with forward-only `edge` → `rc` → `stable` promotion gates. The
  publishing service and installer integration are still outstanding.
- The ISO builder now fails closed unless a SigmaOS kernel and a real ISO9660
  builder are present; it no longer substitutes a host Linux kernel or emits a
  tar archive under an ISO filename. Local ISO construction is verified, while
  full boot/install integration remains pending.
- The installer now requires an explicit target and destructive-action
  confirmation, supports dry-run validation, handles NVMe/mmc partition names,
  refuses host-package installation, and fails if the bootloader cannot be
  installed. The script is locally validated; no real disk has been modified.
- SigmaOS now has one graphical-session entry point with explicit Hyprland/UWSM
  and Zenith backends, plus a persistent shell-controller service mode. The
  launcher fails clearly when the selected backend is unavailable; a live
  compositor session still requires hardware/runtime verification.

## Parity priorities

1. Bootable x86_64 image and repeatable QEMU smoke test.
2. Hardware discovery, storage, networking, graphics, audio, suspend, and
   installer workflows.
3. Stable package/update APIs with signature verification and rollback tests.
4. Wayland desktop session, accessibility, notifications, settings, and power
   management.
5. Reproducible releases, security response, documentation, and component
   repository synchronization.

Each milestone should add code, tests, and evidence together. Claims should be
updated only after the corresponding check passes.
