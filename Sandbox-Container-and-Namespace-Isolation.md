# SigmaOS Substrate Sandbox & Isolation Container

## Overview
To provide a dedicated environment that runs exactly like an independent Arch / Omarchy userspace while safely running directly on top of your Linux Mint host, SigmaOS includes an **Isolated Sandbox Container** (`scripts/sigmaos_sandbox_container.sh`).

## How It Works
- **Bubblewrap (`bwrap`) Unprivileged Namespaces**: Creates a sandboxed user, PID, mount, and UTS namespace without requiring root (`sudo`).
- **Filesystem Virtualization**:
  - Mounts `/sigmaos` directly from your local repository.
  - Keeps `/usr`, `/lib`, `/bin` in read-only mode to guarantee host stability.
  - Provides sandboxed `/proc`, `/dev`, and `/tmp`.
  - Sets hostname to `sigmaos-box` with priority PATH to SigmaOS binaries (`sigmaos`, `omarchy`, `sigpkg`, `pacman`).

## Running the Sandbox
```bash
cd ~/SigmaOS
./scripts/sigmaos_sandbox_container.sh
```
Inside the container:
```
[✓] Inside SigmaOS Isolated Substrate.
sigmaos-box:~$
```
You can now test, build, and run all SigmaOS and Omarchy commands inside a self-contained runtime environment.
