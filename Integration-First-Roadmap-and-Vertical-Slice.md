# Integration-First Roadmap & Vertical Slice Architecture

> **Executive Charter**: SigmaOS treats integration and validation as the prerequisite for claiming operating-system readiness. A passing unit test or architectural model does not establish kernel bootability, driver functionality, or hardware support. Rather than accumulating disconnected subsystem prototypes, SigmaOS defines an explicit **Identity & Compatibility Target**, establishes an **Evidence-Based Maturity Framework**, and prioritizes a single, verifiable **End-to-End Vertical Slice** in QEMU.

---

## 1. Project Identity & Compatibility Target

```mermaid
flowchart TD
    subgraph Identity["SigmaOS Identity"]
        Core["Independent Sovereign Microkernel<br/>(Rust #![no_std], Capability-Based, Minimal TCB)"]
    end
    subgraph Target["Compatibility Strategy"]
        POSIX["POSIX.1-2024 Native API Baseline<br/>(Standard Userland Utilities & Libc)"]
        LinuxABI["Linux ABI Translation Layer (SigmaOS-compat)<br/>(Syscall Interception, Dynamic ELF Loading)"]
    end
    Core --> POSIX
    Core --> LinuxABI
```

### The Strategic Decision
1. **SigmaOS is an Independent Operating System**: It maintains its own irreducible microkernel core in safe Rust, isolated userspace drivers, and capability-based security policies. It is not merely an upstream distribution respin.
2. **Linux ABI as the Explicit Compatibility Target**: Rather than spreading effort thinly across disparate BSD, Windows, and Linux interfaces simultaneously, SigmaOS establishes the **Linux x86_64 ABI** as its primary external runtime target. This enables unmodified Linux applications to run through `SigmaOS-compat` syscall translation without sacrificing kernel safety.
3. **POSIX.1-2024 as the Native Base**: Native command-line tools, daemons, and libraries adhere strictly to POSIX.1-2024 standards, ensuring universal source portability.

---

## 2. The End-to-End Vertical Slice (Gall's Law)

*Gall's Law*: *"A complex system that works is invariably found to have evolved from a simple system that worked."*

Before expanding into complex multiserver workflows, desktop suites, or multi-agent runtimes, SigmaOS mandates the successful completion of a single, reproducible end-to-end vertical milestone:

```mermaid
flowchart LR
    M1["1. UEFI Boot<br/>(Memory Map, GOP)"] --> M2["2. Kernel Init<br/>(Paging, IDT, PMM)"]
    M2 --> M3["3. Ring 3 Transition<br/>(TSS, Syscall)"]
    M3 --> M4["4. Init Process<br/>(ELF Load, /bin/sh)"]
    M4 --> M5["5. VirtIO Storage<br/>(Block IO, Filesystem)"]
    M5 --> M6["6. Persistence Test<br/>(Write, Reboot, Verify)"]
```

### Standard QEMU Validation Profile
To guarantee deterministic reproduction across all developer environments, validation executes against a fixed reference hardware target:
```bash
qemu-system-x86_64 \
    -machine q35,accel=kvm:tcg \
    -cpu qemu64 \
    -m 1024M \
    -smp 2 \
    -drive file=sigmaos-disk.raw,if=virtio,format=raw \
    -netdev user,id=net0 -device virtio-net-pci,netdev=net0 \
    -device virtio-keyboard-pci \
    -device virtio-gpu-pci \
    -serial stdio \
    -no-reboot
```

### Vertical Milestone Criteria
1. **Boot**: Limine/UEFI boots kernel image; passes sanitized memory map and ACPI root pointer.
2. **Memory & Interrupts**: Paging enabled; 4-level page tables active; IDT traps faults without panic; timer interrupts fire.
3. **Ring 3 Transition**: CPU transitions to unprivileged Ring 3 via `sysret`/`iretq`.
4. **Dynamic ELF Loading**: Kernel or dynamic linker loads standard x86_64 ELF binary into user address space.
5. **Essential Syscalls**: Core POSIX syscalls respond correctly: `read`, `write`, `open`, `close`, `mmap`, `fork`/`clone`, `execve`, `wait4`, `exit`.
6. **Persistent Storage**: Write a timestamp to `/data/boot.log` via VirtIO-blk $\rightarrow$ trigger system reboot $\rightarrow$ read back and verify contents persist.
7. **Interactive Shell**: User inputs commands via serial console or virtual terminal; standard utilities (`ls`, `cat`, `echo`, `ps`) return expected output.

---

## 3. Evidence-Based Maturity Framework

To preserve absolute engineering integrity and avoid misleading claims, all components and features are categorized under five formal maturity tiers:

| Tier | Classification | Definition | Required Evidence Gate |
|:---:|:---|:---|:---|
| **T0** | `PLANNED` | Architectural specification and API contracts designed. | Documented in `SigmaOS.wiki` with architecture review. |
| **T1** | `SCAFFOLD` | Rust crate exists with public types, traits, and error models. | Clean compile (`cargo check`) and `COMPONENT.toml` contract. |
| **T2** | `UNIT_TESTED` | Subsystem logic passes isolated Arrange-Act-Assert tests. | Passing `cargo test` on host toolchain with zero failures. |
| **T3** | `INTEGRATED` | Subsystem operates inside kernel runtime in QEMU. | Passing automated QEMU integration test with recorded boot logs. |
| **T4** | `HARDWARE_VALIDATED` | Verified on physical bare-metal hardware. | Verified hardware report: board, CPU, chipset, and peripheral logs. |

> [!IMPORTANT]
> A component labeled `UNIT_TESTED` must never be represented as production-ready operating system software. Parity percentages must reflect verified integration test suites, not theoretical catalog comparisons.

---

## 4. Distro Plumbing & Release Engineering

Operating system usability requires dependable distribution infrastructure rather than fragmented package scripts:

1. **Single Release Train (`SigmaOS-release`)**:
   - The main repository serves as the single source of truth (`distro-manifest.toml`), locking every component repository's Git commit hash.
   - Eliminates version skew across the multi-repo ecosystem.
2. **Cryptographic Signing & Keyring (`SigmaOS-keyring`)**:
   - All package manifests, repository indexes, and ISO release artifacts are signed with Ed25519 keys.
   - Package installation strictly rejects unsigned or hash-mismatched binaries.
3. **Transactional Pre-Update Snapshots (`SigmaOS-timeshift`)**:
   - System updates take an automatic atomic Btrfs/ZFS snapshot prior to modifying files.
   - In the event of boot failure or broken dependencies, the bootloader automatically presents a rollback boot entry.
4. **Automated Continuous Integration (CI)**:
   - Every release candidate triggers:
     - Bit-for-bit clean build of kernel and base utilities.
     - Headless QEMU boot test verifying shell reachability within 15 seconds.
     - Storage persistence smoke test.
     - Disposable VM installation validation from Live ISO media.

---

## 5. Development Priority Sequence

```mermaid
flowchart TD
    S1["1. Kernel & Runtime Vertical Slice<br/>(QEMU Boot, Ring 3, Syscalls, VirtIO-blk Storage)"]
    S2["2. Minimal System Platter<br/>(Coreutils, Init Supervisor, Networking, Shell)"]
    S3["3. Distro Infrastructure<br/>(Signed Packages, Automated Installer, Snapshot Rollback)"]
    S4["4. Workstation & Desktop Polish<br/>(Hyprland, Quickshell, Nemo, Driver Manager)"]
    S5["5. Advanced Ecosystem<br/>(Office Shims, Creative Workstation, Sandboxed Agents)"]

    S1 --> S2 --> S3 --> S4 --> S5
```

1. **Step 1 (Immediate Focus)**: Stabilize the QEMU x86_64 vertical slice. Boot to userspace shell, handle POSIX syscalls, read/write persistent VirtIO storage.
2. **Step 2**: Provide init service supervision and standard command-line tools. Connect networking (`virtio-net` $\rightarrow$ DHCP $\rightarrow$ DNS).
3. **Step 3**: Deliver the automated installer (`SigmaOS-installer`), signed package repository (`SigmaOS-packages`), and snapshot rollback integration (`SigmaOS-backup-tool`).
4. **Step 4**: Productize the desktop environment uniting Omarchy's tiling ergonomics with Linux Mint's usability and driver detection.
5. **Step 5**: Expand the application layers (Office shims, Craft creative tools, sandboxed developer agents).

---

## 6. Principle Mapping

- **Gall's Law**: Evolve complex multiserver systems from a simple, bootable, verified core.
- **Fail-Fast System**: Crash visibly with actionable backtraces; never hide errors behind silent fallbacks.
- **Pristine Sources**: Zero `.md` or `.txt` files on `main` branch across all code repositories.
- **Single Responsibility**: Every repository maintains an explicit `COMPONENT.toml` declaring its exact architectural boundary.
- **Transparency & Open Exchange**: Honest capability accounting; explicitly distinguish unit-tested models from hardware-validated runtime code.
