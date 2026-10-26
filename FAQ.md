# SigmaOS FAQ

Frequently asked questions about SigmaOS.

## 🎯 General Questions

### What is SigmaOS?

SigmaOS is a modular Linux distribution inspired by Linux Mint and Omarchy. It features a multi-repository architecture where each component is a separate repository, following principles of modularity, security, and developer experience.

### What makes SigmaOS different from other Linux distributions?

SigmaOS differs in its architecture:
- **Multi-repository design**: Each component is a separate repository
- **Modular kernel**: Minimal kernel with pluggable modules
- **Clear separation of concerns**: Each repository has one responsibility
- **Explicit dependency contracts**: Well-defined interfaces between components
- **Linux Mint/Omarchy inspiration**: User-friendly with modern architecture

### Is SigmaOS production-ready?

SigmaOS is currently in active development. The foundation is complete with 338 repositories extracted and 39 pushed to GitHub. It is not yet production-ready but is progressing through the roadmap phases.

### What Linux distributions is SigmaOS based on?

SigmaOS takes inspiration from:
- **Linux Mint**: User-friendly desktop experience
- **Omarchy Linux**: Modular architecture and design
- **Arch Linux**: Rolling release and minimalism
- **Debian**: Stability and package management
- **Fedora**: Latest technologies
- **FreeBSD/OpenBSD**: Security and correctness

## 🏗️ Architecture Questions

### Why does SigmaOS use multiple repositories?

The multi-repository architecture provides:
- Clear separation of concerns
- Independent development and versioning
- Focused, maintainable codebases
- Explicit dependency contracts
- Better security through isolation

### How do components communicate?

Components communicate through:
- System calls (kernel to userspace)
- D-Bus (desktop services)
- Unix domain sockets (system services)
- Shared memory (high-performance data)
- Message passing (async communication)

### What is the kernel architecture?

SigmaOS uses a modular kernel design:
- Minimal kernel with core abstractions
- Pluggable modules for extended functionality
- Microkernel-inspired design principles
- Policy in userspace, mechanism in kernel
- Security through capability-based access

### How is package management handled?

SigmaOS uses a dedicated package management system:
- Separate SigmaOS-package repository
- Dependency resolution
- Repository management
- Update management
- Compatibility with Debian/Ubuntu packages

## 🔧 Installation Questions

### How do I install SigmaOS?

Currently, SigmaOS is in development. For installation instructions when available, see the [Getting-Started](Getting-Started.md) guide.

### What are the system requirements?

System requirements will be finalized closer to release. Expected requirements:
- x86_64 or ARM64 processor
- 4GB RAM minimum (8GB recommended)
- 20GB disk space minimum
- UEFI or BIOS boot support

### Can I dual-boot SigmaOS with other OS?

Yes, SigmaOS will support dual-boot configurations. The installer will include options for:
- Automatic partitioning
- Manual partitioning
- Bootloader configuration
- GRUB integration

### Can I run SigmaOS in a virtual machine?

Yes, SigmaOS will support virtualization. Tested platforms will include:
- VirtualBox
- VMware
- QEMU/KVM
- Hyper-V

## 💻 Usage Questions

### What desktop environment does SigmaOS use?

SigmaOS uses a custom desktop environment built from:
- SigmaOS-desktop-environment repository
- SigmaOS-panel for taskbar
- SigmaOS-launcher for application launching
- SigmaOS-compositor for display compositing
- Inspired by Cinnamon and modern desktop environments

### What applications are included?

SigmaOS includes:
- Screen capture (SigmaOS-screen-shot)
- Screen recording (SigmaOS-screen-recorder)
- Software manager (SigmaOS-software-manager)
- System utilities (SigmaOS-system)
- And many more component applications

### Can I install third-party applications?

Yes, SigmaOS will support:
- Native packages through package manager
- Flatpak support
- Snap support
- AppImage support
- Compatibility with Debian/Ubuntu packages

### How do I update SigmaOS?

Updates are managed through:
- SigmaOS-update repository
- Automatic updates option
- Manual update triggers
- Update notifications
- Rollback support via Timeshift

## 🔒 Security Questions

### How secure is SigmaOS?

SigmaOS implements multiple security layers:
- Defense in depth approach
- Kernel-level security policies
- User-space privilege separation
- Sandbox frameworks (pledge, unveil, Capsicum)
- Mandatory access control (SELinux/AppArmor)
- Secure Boot support

### What security features are included?

Security features include:
- seccomp for syscall filtering
- Namespaces for process isolation
- cgroups for resource management
- Capability-based security
- Encrypted storage (LUKS)
- Network namespaces
- Firewall integration

### How are updates handled securely?

Updates include:
- Signed packages
- GPG verification
- Secure download channels
- Integrity checks
- Rollback capability
- Delta updates for efficiency

## 🤝 Community Questions

### How can I contribute?

You can contribute by:
- Reporting bugs
- Suggesting features
- Submitting code
- Writing documentation
- Testing releases
- Helping other users
- See [Contributing](Contributing.md) for details

### Is there a community forum?

Community discussions happen at:
- GitHub Issues: For bugs and features
- GitHub Discussions: For questions and ideas
- Wiki: For documentation

### How can I get help?

Get help by:
- Reading the [Troubleshooting](Troubleshooting.md) guide
- Searching existing issues
- Asking in GitHub Discussions
- Checking the wiki documentation

## 📚 Development Questions

### What programming languages are used?

SigmaOS primarily uses:
- **Rust** for kernel and system components
- **Shell** for scripts and utilities
- Other languages as needed for specific components

### How do I build SigmaOS from source?

See the [Getting-Started](Getting-Started.md) guide for build instructions.

### What are the development requirements?

Development requires:
- Rust toolchain (stable)
- Build tools (gcc, make, etc.)
- Git for version control
- Clang for compilation
- System-specific dependencies

### How do I run tests?

Run tests with:
```bash
cargo test
./run_sigma_tests.sh
```

See [Contributing](Contributing.md) for full verification commands.

## 🗺️ Roadmap Questions

### What is the current status?

Current status:
- 338 repositories extracted
- 39 repositories pushed to GitHub
- Kernel compiling (minimal version)
- Wiki documentation complete
- Foundation complete

See [Repository-Status](Repository-Status.md) for details.

### When will SigmaOS be released?

Release timeline (estimated):
- Alpha: Q4 2026
- Beta: Q1 2027
- Stable: Q2 2027

See [Roadmap](Roadmap.md) for details.

### What features are planned?

Planned features include:
- Complete kernel development
- Full desktop environment
- Package management
- System services
- Advanced features (virtualization, AI, etc.)
- Integration and testing
- Production readiness

See [Roadmap](Roadmap.md) for full roadmap.

## 🔗 Links

- [Home](Home.md) - Project overview
- [Getting-Started](Getting-Started.md) - Getting started guide
- [Architecture](Architecture.md) - Architecture documentation
- [Contributing](Contributing.md) - Contributing guide
- [Troubleshooting](Troubleshooting.md) - Troubleshooting guide
- [Principles](Principles.md) - Design principles
- [Roadmap](Roadmap.md) - Development roadmap
- [Repository-Status](Repository-Status.md) - Repository tracking
- [Component-Catalog](Component-Catalog.md) - Component catalog

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
