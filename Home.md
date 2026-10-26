# SigmaOS - Next-Generation Operating System

**SigmaOS** is an experimental Rust-based operating system encompassing kernel, userspace, desktop, packaging, and tooling subsystems. It follows the principles of modularity, memory safety, and architectural excellence inspired by Linux Mint, Omarchy Linux, and modern BSD distributions.

## 🏗️ Architecture

SigmaOS follows a **multi-repository architecture** with clear component boundaries:

- **338 separate repositories** for focused, single-responsibility components
- **Modular kernel design** with minimal philosophy
- **Loose coupling** through trait-based interfaces
- **Dependency inversion** with clear contracts

## 📦 Key Repositories

### Core Foundation
- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) - Main integration repository
- [SigmaOS-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel) - Core kernel (x86_64, aarch64)
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) - ISO builder and installer
- [SigmaOS-klib](https://github.com/AaryanSinghChauhan09/SigmaOS-klib) - Kernel library utilities

### Core Services
- [SigmaOS-package](https://github.com/AaryanSinghChauhan09/SigmaOS-package) - Universal package manager
- [SigmaOS-drivers](https://github.com/AaryanSinghChauhan09/SigmaOS-drivers) - Hardware driver management
- [SigmaOS-security](https://github.com/AaryanSinghChauhan09/SigmaOS-security) - Security framework
- [SigmaOS-network](https://github.com/AaryanSinghChauhan09/SigmaOS-network) - Network stack
- [SigmaOS-filesystem](https://github.com/AaryanSinghChauhan09/SigmaOS-filesystem) - VFS abstraction

### Desktop Platform
- [SigmaOS-desktop-environment](https://github.com/AaryanSinghChauhan09/SigmaOS-desktop-environment) - Desktop environment
- [SigmaOS-panel](https://github.com/AaryanSinghChauhan09/SigmaOS-panel) - Desktop panel
- [SigmaOS-launcher](https://github.com/AaryanSinghChauhan09/SigmaOS-launcher) - Application launcher
- [SigmaOS-compositor](https://github.com/AaryanSinghChauhan09/SigmaOS-compositor) - Display compositor

### System Utilities
- [SigmaOS-update](https://github.com/AaryanSinghChauhan09/SigmaOS-update) - System update manager
- [SigmaOS-backup-tool](https://github.com/AaryanSinghChauhan09/SigmaOS-backup-tool) - Backup and restore
- [SigmaOS-timeshift](https://github.com/AaryanSinghChauhan09/SigmaOS-timeshift) - System snapshots
- [SigmaOS-stick](https://github.com/AaryanSinghChauhan09/SigmaOS-stick) - USB image writer

### Subsystems
- [SigmaOS-audio](https://github.com/AaryanSinghChauhan09/SigmaOS-audio) - Audio subsystem
- [SigmaOS-bluetooth](https://github.com/AaryanSinghChauhan09/SigmaOS-bluetooth) - Bluetooth support
- [SigmaOS-accessibility](https://github.com/AaryanSinghChauhan09/SigmaOS-accessibility) - Accessibility features
- [SigmaOS-printing](https://github.com/AaryanSinghChauhan09/SigmaOS-printing) - Printing system

## 🎯 Principles

SigmaOS development follows these core principles:

### Architecture Principles
- **MODULARITY**: Single responsibility per repository
- **MINIMAL KERNEL PHILOSOPHY**: Only essential kernel functionality
- **INTERFACE SEGREGATION**: Minimal, focused public APIs
- **DEPENDENCY INVERSION**: High-level repos depend on abstractions
- **SEPARATION OF CONCERNS**: Clear subsystem boundaries

### Code Quality Principles
- **MEMORY SAFETY**: Safe Rust with controlled unsafe blocks
- **DEFENSIVE PROGRAMMING**: All error cases handled gracefully
- **FAIL-FAST**: Early error detection and reporting
- **ZERO-COPY**: Efficient data passing where applicable
- **DETERMINISTIC TESTING**: Comprehensive test coverage

### Process Principles
- **TALK IS CHEAP, SHOW ME THE CODE**: Code over documentation
- **IF IT AIN'T BROKE, DON'T FIX IT**: Conservative changes
- **OPTIMISE FOR DELETION**: Remove unnecessary code
- **CONTINUOUS IMPROVEMENT**: Long-term sustainability focus
- **SPEC-DRIVEN DEVELOPMENT**: Implementation from specifications

### Governance Principles
- **MERITOCRACY AND INCLUSIVITY**: Open and fair participation
- **COMMUNITY-ORIENTED DEVELOPMENT**: Collaborative development
- **UNIFORM INFORMATION**: Single source of truth in wiki
- **GOVERNANCE AND DO-CRACY**: Action-oriented governance
- **RESPECT & ETHICAL PARTICIPATION**: Professional conduct

## 📊 Status

**Extraction Status**: ✅ Complete
- 338 repositories extracted
- 27 repositories pushed to GitHub
- All directories from source tree accounted for

**Compilation Status**: ✅ Kernel Compiling
- SigmaOS-kernel compiles successfully
- Core modules verified with cargo check
- Dependencies being resolved incrementally

**Documentation Status**: ✅ Consolidated
- All documentation in SigmaOS.wiki
- Main repository kept clean
- Governance and component boundaries documented

## 🚀 Getting Started

### Building SigmaOS

```bash
# Clone the main repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS.git
cd SigmaOS

# Build the kernel
cd ../SigmaOS-kernel
cargo build --release

# Build specific components
cd ../SigmaOS-desktop-environment
cargo build --release
```

### Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Code style and formatting
- Commit message conventions
- Pull request process
- Testing requirements

## 📚 Documentation

- [Governance](GOVERNANCE.md) - Repository governance and management
- [Repository Migration Matrix](REPOSITORY_MIGRATION_MATRIX.md) - Complete repository catalog
- [Component Boundaries](COMPONENT_BOUNDARIES_AND_DEPENDENCY_CONTRACTS.md) - Dependency contracts
- [Agent Instructions](AGENTS.md) - Autonomous agent operating rules

## 🔗 Inspirations

SigmaOS draws inspiration from:

### Linux Distributions
- **Linux Mint** - User-friendly desktop, package management, Cinnamon
- **Omarchy Linux** - Modular architecture, rolling updates
- **Arch Linux** - Minimalism, KISS principle
- **Debian** - Stability, package management
- **Fedora** - Innovation, SELinux integration

### BSD Systems
- **FreeBSD** - Clean architecture, ZFS
- **OpenBSD** - Security focus, pledge/unveil
- **DragonFlyBSD** - HAMMER2, performance

### Innovations
- **Redox OS** - Rust-based microkernel
- **NixOS** - Declarative configuration
- **Qubes OS** - Security by compartmentalization

## 📈 Roadmap

### Phase 1: Foundation ✅ Complete
- Multi-repository architecture established
- Core kernel extracted and compiling
- Essential services packaged

### Phase 2: Desktop Platform 🔄 In Progress
- Desktop environment refinement
- Component integration
- User experience polish

### Phase 3: Advanced Features ⏳ Planned
- Virtualization support
- Container orchestration
- AI/ML integration

### Phase 4: Production Ready ⏳ Planned
- Comprehensive testing
- Security audits
- Performance optimization
- Release candidates

## 🤝 Community

- **GitHub**: https://github.com/AaryanSinghChauhan09/SigmaOS
- **Wiki**: https://github.com/AaryanSinghChauhan09/SigmaOS.wiki
- **Discussions**: GitHub Discussions

## 📄 License

SigmaOS is licensed under **GPL-3.0-or-later**. See individual repositories for specific license details.

---

**Generated with [Devin](https://devin.ai)**
