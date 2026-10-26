# Getting Started with SigmaOS

This guide helps you get started with SigmaOS, a modular Linux distribution inspired by Linux Mint and Omarchy.

## 🚀 Quick Start

### Prerequisites

- Linux, BSD, or Unix-like operating system
- Rust toolchain (for building components)
- Git (for cloning repositories)
- Basic familiarity with command line

### Installation

#### Option 1: Build from Source

```bash
# Clone the main SigmaOS repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS.git
cd SigmaOS

# Build the kernel
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-kernel.git
cd SigmaOS-kernel
cargo build --release

# Build the desktop environment
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-desktop-environment.git
cd SigmaOS-desktop-environment
cargo build --release

# Build core services
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-package.git
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-network.git
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-filesystem.git
```

#### Option 2: Use ISO Image

```bash
# Download the latest SigmaOS ISO
wget https://github.com/AaryanSinghChauhan09/SigmaOS-ISO/releases/latest/download/sigmaos.iso

# Create bootable USB
sudo dd if=sigmaos.iso of=/dev/sdX bs=4M status=progress
sync
```

### Building Individual Components

Each SigmaOS component is a separate repository. Build them as needed:

```bash
# Build audio subsystem
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-audio.git
cd SigmaOS-audio
cargo build --release

# Build Bluetooth support
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-bluetooth.git
cd SigmaOS-bluetooth
cargo build --release

# Build package manager
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-package.git
cd SigmaOS-package
cargo build --release
```

## 📁 Repository Structure

SigmaOS follows a multi-repository architecture inspired by Linux Mint and Omarchy:

- **SigmaOS** - Main integration repository
- **SigmaOS-kernel** - Core kernel implementation
- **SigmaOS-desktop-environment** - Desktop environment
- **SigmaOS-package** - Package management
- **SigmaOS-network** - Network stack
- **SigmaOS-filesystem** - VFS abstraction
- **SigmaOS-audio** - Audio subsystem
- **SigmaOS-bluetooth** - Bluetooth support
- **And 330+ more component repositories**

See [Repository-Status.md](Repository-Status.md) for the complete list.

## 🔧 Development Setup

### Setting Up Development Environment

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install build dependencies (Debian/Ubuntu)
sudo apt install build-essential git clang libssl-dev pkg-config

# Clone a component repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-package.git
cd SigmaOS-package

# Run tests
cargo test

# Run development build
cargo build

# Run release build
cargo build --release
```

### Contributing to SigmaOS

1. Fork the repository you want to contribute to
2. Create a feature branch
3. Make your changes following the [Principles](Principles.md)
4. Run tests: `cargo test`
5. Submit a pull request

## 📚 Documentation

- [Home](Home.md) - Project overview and architecture
- [Principles](Principles.md) - Design and development principles
- [Repository-Status](Repository-Status.md) - Repository tracking
- [GOVERNANCE.md](GOVERNANCE.md) - Governance and do-cracy

## 🏗️ Architecture Overview

SigmaOS follows these architectural principles:

- **Modular Kernel Design** - Minimal kernel with pluggable modules
- **Multiple Repository** - Each component in its own repository
- **Interface Segregation** - Minimal, focused public APIs
- **Dependency Inversion** - High-level repos depend on abstractions
- **Separation of Concerns** - Clear subsystem boundaries
- **Single Responsibility** - Each repo has one clear purpose

See [Principles.md](Principles.md) for complete documentation.

## 🎯 Next Steps

1. Explore the [Home](Home.md) page for architecture overview
2. Read the [Principles](Principles.md) for development guidelines
3. Check [Repository-Status](Repository-Status.md) for available components
4. Build individual components as needed
5. Join the community and contribute

## 💡 Inspiration

SigmaOS takes inspiration from:

- **Linux Mint** - User-friendly desktop distribution
- **Omarchy Linux** - Modular architecture and design
- **Arch Linux** - Rolling release and minimalism
- **Debian** - Stability and package management
- **Fedora** - Latest technologies
- **FreeBSD/OpenBSD** - Security and correctness
- **Redox OS** - Rust-based operating system
- **NixOS** - Declarative configuration
- **Qubes OS** - Security through isolation

## 🤝 Community

- GitHub: https://github.com/AaryanSinghChauhan09/SigmaOS
- Wiki: https://github.com/AaryanSinghChauhan09/SigmaOS.wiki
- Issues: https://github.com/AaryanSinghChauhan09/SigmaOS/issues

---

**Generated with [Devin](https://devin.ai)**
