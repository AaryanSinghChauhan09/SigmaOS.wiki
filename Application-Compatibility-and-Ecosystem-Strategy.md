# Application Compatibility & Ecosystem Strategy

> **Governing Axiom**: Linux distributions do not make every GitHub project run natively. They combine a **stable core platform** with a **curated package ecosystem**, **portable packaging formats**, and **targeted compatibility layers**. For SigmaOS, compatibility must be built in disciplined dependency order, backed by reproducible runtime verification.

---

## 1. The Anatomy of Software Compatibility

Understanding how mature platforms achieve software availability is essential:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       APPLICATION RUNTIME CHANNELS                          │
├──────────────────────┬──────────────────────┬───────────────────────────────┤
│    Native Builds     │   Portable Formats   │     Compatibility Layers      │
│ (Targeted to Libc/OS)│ (Flatpak, AppImage)  │    (Linux ABI, Wine, VMs)     │
├──────────────────────┼──────────────────────┼───────────────────────────────┤
│ Direct syscalls &    │ Bundled libraries &  │ Syscall translation, emulated │
│ native graphics/GPU  │ sandboxed portals    │ kernel interfaces, VM isolation│
└──────────────────────┴──────────────────────┴───────────────────────────────┘
```

1. **Shared Platform Interfaces**: Standardized kernel syscalls, ELF binary formatting, POSIX filesystem contracts, and standard C library (`libc`) interfaces allow software to compile and run across distributions.
2. **Curated Package Repositories**: Maintainers select software, resolve dependencies, verify licenses, build for target architectures, and publish cryptographically signed packages.
3. **Portable Packaging Formats**: Flatpak, AppImage, and OCI containers decouple applications from the underlying distribution’s base libraries.
4. **Compatibility Layers**: Wine provides Windows API translation; virtual machines and emulators handle foreign operating systems.
5. **Source Portability**: Cross-platform open-source projects support standard POSIX/C/Rust environments, but maintainers must handle build configurations and patches collaboratively.

---

## 2. The 8-Point Native Application Roadmap

SigmaOS pursues broad compatibility through native execution, stable system APIs, and carefully scoped compatibility layers—not by claiming unverified native support for arbitrary repositories.

### Step 1: Define "Runs Natively"
A project is classified as **Native** on SigmaOS only when it:
- Builds cleanly for a supported SigmaOS architecture target (`x86_64-unknown-sigmaos`).
- Consumes documented SigmaOS system APIs or supported portable standards.
- Executes directly in userspace (Ring 3) without Linux/Windows emulation.
- Passes its own project test suite running on SigmaOS.
- Has an automated, license-compliant package manifest and update path.

*Non-native execution (Linux ABI translation, containerization, virtual machines, web runtimes) is tracked under separate, explicit categories.*

### Step 2: Build the Execution Foundation
Prioritize a single hardware target first: **`x86_64` inside QEMU**:
- Stable process, thread, signal, and syscall handling (`syscall`/`sysret`).
- Static and dynamic ELF loading (`ld.so`), dynamic linking, and basic POSIX `libc`.
- File I/O, file permissions, UNIX domain sockets, TCP/IP networking, DNS, and TLS.
- Stable userspace display protocols (Wayland), input event dispatch (libinput), and audio output.
- Atomic package installation, dependency resolution, removal, and transactional rollback.

### Step 3: Support Language Ecosystems in Dependency Order
Runtimes must be stabilized in strict prerequisite order:

```
1. C/C++ Toolchain (LLVM/Clang + Musl/Newlib)
   └──► 2. Rust Toolchain (rustc + cargo + core/alloc/std)
        └──► 3. Python Runtime (CPython + pip + native extensions)
             └──► 4. JavaScript/Node.js (V8 / Node runtime)
                  └──► 5. Java Virtual Machine (OpenJDK headless)
                       └──► 6. Go Toolchain (gc + standard library)
                            └──► 7. .NET Core Runtime
```

For each runtime, SigmaOS documents supported versions, build targets, system calls, FFI constraints, and known gaps. Upstream build systems are preserved without proprietary patches.

### Step 4: Establish Common Compatibility Interfaces
Standardized interfaces unlock hundreds of existing tools simultaneously:
- **POSIX API Layer**: `fork`, `execve`, `waitpid`, `pipe`, `dup2`, `pthreads`, `poll`/`epoll`.
- **ELF & Dynamic Linking**: Relocations, symbol resolution, thread-local storage (TLS).
- **Security & Certificates**: Standard X.509 certificate store (`/etc/ssl/certs`).
- **Graphics & Input**: Wayland client protocol, buffer sharing, evdev input mapping.
- **Desktop Portals**: XDG desktop portal specifications for file open/save, notifications, and clipboard sharing.
- **Environment & Standards**: XDG Base Directory specification (`$XDG_CONFIG_HOME`, `$XDG_DATA_HOME`).

### Step 5: Create a Package & Build Service
Implement an isolated, reproducible build pipeline that:
- Ingests upstream source tarballs and build instructions.
- Verifies licenses (SPDX), dependency bounds, and cryptographic checksums.
- Compiles inside isolated, ephemeral build containers or virtual workers.
- Executes project unit and integration test suites.
- Generates cryptographically signed package archives and Software Bill of Materials (SBOMs).
- Publishes build logs, reproducible hashes, and artifact provenance.
- Tracks upstream CVEs and triggers rebuilds when security patches are committed.

*Unvetted GitHub repositories are never imported automatically. Repositories must undergo curation, license validation, and build verification.*

### Step 6: Prioritize by User Value & Feasibility
Package development is prioritized in functional tiers:
1. **Tier 1 (Core CLI & Libraries)**: `coreutils`, `bash`, `zsh`, `grep`, `sed`, `awk`, `curl`, `git`, `openssl`, `libz`, `tar`.
2. **Tier 2 (Developer Toolchains)**: `clang`, `rustc`, `cargo`, `python3`, `make`, `cmake`, `gdb`.
3. **Tier 3 (Terminal & Productivity)**: `tmux`, `neovim`, `ripgrep`, `htop`, `alacritty`, `foot`.
4. **Tier 4 (Desktop & Media)**: Wayland compositor, terminal emulator, file manager, image viewer, audio player.
5. **Tier 5 (Workstation Applications)**: Web browser, document editor, media workstation, virtualization tools.

### Step 7: Make Porting Contributor-Friendly
- **SigmaOS SDK**: Canonical headers, sysroot, and C/Rust library bindings.
- **Cross-Compilation Toolchain**: Pre-built Docker/Podman images for cross-compiling software from Linux hosts to SigmaOS.
- **Porting Documentation**: Step-by-step guides, port templates, and patch conventions.
- **Upstream-First Discipline**: Porting patches are written to be upstreamable to the original open-source project, minimizing maintenance overhead.

### Step 8: Measure Progress with Public Evidence
A public compatibility dashboard categorizes applications by verifiable runtime state:
- **`Builds Successfully`**: Compiles cleanly with the target toolchain.
- **`Passes Tests`**: Upstream test suite completes without regressions.
- **`Interactive Validated`**: Application launches, accepts input, and performs core workflows in QEMU.
- **`Runs via Compatibility Layer`**: Runs under POSIX translation or Linux ABI layer.
- **`Container / VM Only`**: Requires full container or virtual machine isolation.
- **`Blocked / Unmaintained`**: Dependent on missing hardware or proprietary upstream services.

---

## 3. Dedicated Ecosystem Repository Layout

To prevent monolithic clutter and maintain clear ownership boundaries:

| Repository | Scope & Purpose |
|---|---|
| [`SigmaOS-sdk`](https://github.com/AaryanSinghChauhan09/SigmaOS-sdk) | Canonical C/Rust headers, system interface libraries, and API bindings. |
| [`SigmaOS-toolchains`](https://github.com/AaryanSinghChauhan09/SigmaOS-toolchains) | LLVM/Clang, rustc target specs, cross-compilers, and runtime environments. |
| [`SigmaOS-packages`](https://github.com/AaryanSinghChauhan09/SigmaOS-packages) | Package manifests, build recipes, dependency solver rules, and signing keys. |
| [`SigmaOS-build`](https://github.com/AaryanSinghChauhan09/SigmaOS-build) | Isolated build harness, containerized runners, and reproducible SBOM pipelines. |
| [`SigmaOS-compat`](https://github.com/AaryanSinghChauhan09/SigmaOS-compat) | POSIX subsystem implementation, Linux syscall translation, and libc shim. |
| [`SigmaOS-ci`](https://github.com/AaryanSinghChauhan09/SigmaOS-ci) | Automated QEMU integration runners and headless application smoke tests. |
| [`SigmaOS-ports`](https://github.com/AaryanSinghChauhan09/SigmaOS-ports) | Maintained upstream application patches organized by functional ecosystem. |
| [`SigmaOS-compatibility-status`](https://github.com/AaryanSinghChauhan09/SigmaOS-compatibility-status) | Evidence-backed public dashboard tracking application test status and metrics. |
