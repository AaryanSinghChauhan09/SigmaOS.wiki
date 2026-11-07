# SigmaOS Wiki - Consolidated Documentation

## Overview

This document consolidates the SigmaOS wiki content following the principle of **Uniform Information in GitHub Repo & GitHub Wiki**. All documentation is structured to be consistent across repositories and the wiki.

## Engineering Principles

SigmaOS follows 103+ engineering principles including:

### Core Principles
- **SOLID**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
- **KISS**: Keep It Simple, Stupid
- **DRY**: Don't Repeat Yourself
- **YAGNI**: You Aren't Gonna Need It
- **Component Isolation**: Independent, testable modules
- **Loose Coupling**: Minimal dependencies
- **High Cohesion**: Related functionality grouped
- **Secure Defaults**: Security-first design
- **Fail-Fast**: Early error detection
- **Defensive Programming**: Robust error handling

### Architecture Principles
- **Modularity**: Modular component design
- **Abstraction**: Clear abstraction layers
- **Layered Design**: Structured architecture
- **Separation of Concerns**: Clear boundaries
- **Separation of Mechanism & Policy**: Implementation separate from configuration
- **Composition Over Inheritance**: Prefer composition
- **Encapsulation**: Hide implementation details
- **Information Hiding**: Expose only necessary interfaces
- **Interface Segregation**: Minimal, focused interfaces
- **Polymorphism**: Flexible, extensible design

### Performance Principles
- **Zero-Copy**: Efficient data transfer
- **Cache Conscious Design**: Cache-optimized structures
- **Locality of Reference**: Data access optimization
- **Efficient Scheduling**: Optimized task scheduling
- **Deterministic Testing**: Reproducible results

### Security Principles
- **Memory Safety**: Rust-based implementation
- **Process Isolation**: Independent process execution
- **Safe Concurrency**: Thread-safe operations
- **Race-Free Design**: Concurrent safety
- **Deadlock Avoidance**: Prevent deadlock conditions
- **Least Privilege**: Minimal permissions
- **Secure Defaults**: Security-first configuration

### Quality Principles
- **Spec-Driven Development**: Specification-first
- **Stable APIs**: Stable, versioned interfaces
- **Refactoring**: Continuous improvement
- **Rule of Three**: Refactor when code appears three times
- **Boy Scout Rule**: Leave code better than found
- **Code Reusability**: Reusable components
- **Clear Abstraction**: Clear boundaries
- **Maximise Cohesion**: High cohesion within modules
- **Minimise Coupling**: Low coupling between modules

### Development Principles
- **Command-Query Separation**: CQRS pattern
- **Law of Demeter**: Minimize coupling
- **Uniform Access**: Consistent patterns
- **Least Astonishment**: Intuitive behavior
- **Discoverability**: Easy to discover and use
- **Instrumentation**: Observability and monitoring
- **Avoid Fragmentation**: Unified codebase
- **Cross Compilation**: Cross-platform building
- **Portability**: Cross-platform compatibility

### Testing Principles
- **Arrange-Act-Assert**: Testing pattern
- **Fast-Isolated-Repeatable-Self Validating-Timely**: Testing philosophy
- **Deterministic Testing**: Reproducible test results

### Community Principles
- **Community-Oriented Development**: Community-driven
- **Governance and Do-Cracy**: Meritocratic governance
- **Meritocracy and Inclusivity**: Inclusive meritocracy
- **Respect & Ethical Participation**: Ethical guidelines
- **Free and Open Source Software**: FOSS principles
- **Open Standard and Interoperability**: Open standards
- **User Freedom and Control**: User empowerment
- **Transparency & Open Exchange**: Open development

### Sustainability Principles
- **Continuous Improvement & Long Term Sustainability**: Sustainable development
- **If It Ain't Broke, Don't Fix It**: Conservative changes
- **Optimise for Deletion**: Code removal over addition
- **Gall's Law**: Start simple
- **Ninety-Ninety Rule**: Realistic estimation
- **Worse Is Better**: Simplicity over perfection
- **Talk Is Cheap, Show Me the Code**: Code over talk
- **Zen of Python**: Guiding principles (adapted for Rust)

### Systems Principles
- **Power of Ten**: System design principles
- **Deutsch Limit**: Human comprehension limits
- **Zero-One-Infinity**: Proper cardinality rules
- **Normalisation**: Normalized data structures
- **Virtual Memory Abstraction**: Memory management abstraction
- **Interrupt Handling Discipline**: Proper interrupt handling
- **Memory Discipline**: Proper memory management
- **Manual Memory Control**: Explicit memory control where needed
- **Low Level Control**: Direct hardware access when necessary
- **Low Level Languages**: Rust for systems programming
- **Direct Device Control**: Hardware abstraction layer
- **Bootloader Integration**: System boot integration
- **Plug-In Driver Model**: Modular driver architecture
- **Minimal Kernel Philosophy**: Lean kernel design
- **Modular Kernel Design**: Modular kernel architecture

### Project Principles
- **Multiple Repository**: Separate repositories per component
- **Single Repository**: Monorepo approach (per component family)
- **Uniform Information in GitHub Repo & GitHub Wiki**: Consistent documentation
- **Blackbox**: Encapsulated components
- **Booch Method**: Object-oriented design methodology
- **Theirs**: Borrow ideas from other projects
- **Software Support Program**: Linux-style support
- **Software Updating Program**: Automatic updates
- **Version Control Practices**: Git best practices
- **Practical Licensing Awareness**: License compliance
- **Pristine Sources**: Clean upstream sources

## Component Architecture

### Core Components

1. **SigmaOS-core** - Core infrastructure and system services
2. **SigmaOS-kernel** - Kernel components and low-level services
3. **SigmaOS-common** - Shared utilities and libraries
4. **SigmaOS-config** - Configuration management
5. **SigmaOS-community** - Community management and collaboration

### Desktop Components

1. **SigmaOS-desktop** - Desktop environment
2. **SigmaOS-window-manager** - Window management
3. **SigmaOS-panel** - Desktop panel
4. **SigmaOS-menus** - Menu system
5. **SigmaOS-notification** - Notification system

### Package Management

1. **SigmaOS-packages** - Package management
2. **SigmaOS-packages-kit** - Package kit
3. **SigmaOS-packages-tools** - Package tools
4. **SigmaOS-pacman** - Pacman wrapper
5. **SigmaOS-software-manager** - Software manager

### Security Components

1. **SigmaOS-crypto** - Cryptographic services
2. **SigmaOS-security-authentication** - Authentication
3. **SigmaOS-security-authorization** - Authorization
4. **SigmaOS-security-encryption** - Encryption
5. **SigmaOS-security-key-management** - Key management

### Network Components

1. **SigmaOS-network-tcp** - TCP networking
2. **SigmaOS-network-udp** - UDP networking
3. **SigmaOS-network-ipv4** - IPv4 networking
4. **SigmaOS-network-ipv6** - IPv6 networking
5. **SigmaOS-network-dns** - DNS resolution

### Storage Components

1. **SigmaOS-storage** - Storage management
2. **SigmaOS-filesystem** - File system
3. **SigmaOS-database** - Database services
4. **SigmaOS-backup** - Backup services
5. **SigmaOS-timeshift** - Snapshot management

### Hardware Components

1. **SigmaOS-audio** - Audio support
2. **SigmaOS-graphics** - Graphics support
3. **SigmaOS-input** - Input devices
4. **SigmaOS-bluetooth** - Bluetooth support
5. **SigmaOS-printer** - Printer support

### Theme Components

1. **SigmaOS-theme-mdm** - MDM theme
2. **SigmaOS-theme-support** - Theme support
3. **SigmaOS-theme-sync** - Theme sync
4. **SigmaOS-theme-registry** - Theme registry
5. **SigmaOS-theme-cursor** - Cursor themes

### Virtualization Components

1. **SigmaOS-virtualization** - Virtualization support
2. **SigmaOS-container** - Container runtime
3. **SigmaOS-herdr-runtime-live-coding-agents** - Live coding agents
4. **SigmaOS-docker** - Docker support
5. **SigmaOS-kvm** - KVM support

## Development Guidelines

### Code Style

- Follow Rust best practices
- Use meaningful variable names
- Add comments explaining why, not what
- Keep functions small and focused
- Use type annotations where helpful

### Testing

- Write tests for all public functions
- Use Arrange-Act-Assert pattern
- Test both success and failure cases
- Keep tests independent
- Use descriptive test names

### Documentation

- Document all public APIs
- Provide usage examples
- Explain engineering principles used
- Keep documentation up-to-date
- Use consistent formatting

### Version Control

- Use meaningful commit messages
- Follow conventional commits
- Keep commits focused
- Write detailed PR descriptions
- Review code before merging

## References

- [Arch Linux Philosophy](https://wiki.archlinux.org/title/Arch_philosophy)
- [Debian Policy Manual](https://www.debian.org/doc/debian-policy/)
- [Linux Mint Development](https://linuxmint.com/development.php)
- [Omarchy Linux](https://github.com/omarchy/omarchy)
- [Rust Guidelines](https://rust-lang.github.io/api-guidelines/)

## Contributing

Contributions are welcome! Please follow the engineering principles outlined above and ensure:

1. All tests pass
2. Code follows Rust best practices
3. Documentation is updated
4. PRs are focused and well-described
5. Community guidelines are followed

## License

All SigmaOS components are licensed under the GPL-3.0 License unless otherwise specified in individual repositories.

## Arch Linux–Inspired Infrastructure Components (added 2026-11-05)

34 new single-component repositories mirroring `github.com/archlinux` org repos,
each with `main` branch, Rust crate, docs/, MIT license, and deterministic tests:

signstar, buildbtw, official-images, gluebuddy, archwiki, arch-signoff,
archlinux-repro, neoasknot, arch-boxes, arch-security-tracker,
mkinitcpio-archiso, arch-rebuild-order, libudev0-shim, svntogit-community,
svntogit-packages, arch-repro-status, arch-historical-archive,
arch-release-promotion, archmanweb, releng, dbscripts, repod, archivetools,
rebuilderd-website, archbbs, tu-bylaws, conf-archlinux-org, sandcrawler,
state, pyalpm, alpm-rs, pytest-pacman, linux.

## Linux Mint & Omarchy–Inspired Subsystems (added 2026-11-07)

Component repositories created, verified, and integrated following pristine source standards, AAA testing, and zero documentation files on main:

- **Linux Mint Subsystems**:
  - `SigmaOS-hypnotix`: Streaming IPTV player and M3U playlist engine
  - `SigmaOS-xviewer`: Fast image viewer, EXIF inspection, and viewport zoom
  - `SigmaOS-pix`: Photo collection organizer and tag catalog
  - `SigmaOS-slick-greeter`: LightDM display manager greeter with secure PAM authentication
  - `SigmaOS-mintmenu`: Advanced category-indexed application launcher
  - `SigmaOS-mintreport`: Automated system diagnostic engine and hardware crash auditor
  - `SigmaOS-bulky`: Batch file renamer with regular expression substitution planning
- **Omarchy Subsystems**:
  - `SigmaOS-omarchy-desktop`: Modern dynamic tiling workspace manager and Wayland compositor glue
  - `SigmaOS-omarchy-theme`: Unified design tokens, GTK/Qt colour adapters, and Nord Dark palette
  - `SigmaOS-omarchy-control-center`: Hardware management and power profile governor (Performance/Balanced/PowerSaver)
  - `SigmaOS-omarchy-installer`: Declarative disk partitioner and filesystem validator
  - `SigmaOS-omarchy-core`: Minimal runtime daemon and thread-safe system IPC
  - `SigmaOS-omarchy-config`: Declarative configuration parser and schema validator
  - `SigmaOS-omarchy-tweaks`: Advanced font rendering adjustments and desktop customization
- **Arch Parity**:
  - `SigmaOS-rebuild-detector`: Dynamic linkage scanner and SONAME ABI breakage detector

## Data Science Tools Architecture (added 2026-11-07)

- `SigmaOS-data-science-tools-ms-excel`: Native XLSX parsing, cell formulas, coordinate grids, and zero-copy tabular streams
- `SigmaOS-data-science-tools-ms`: Enterprise OpenXML connectors, Azure ML runtime bridge, and PowerBI tabular models
- Detailed design and architecture: see [[Data-Science-Tools]]

## Wiki Master Index & Consolidated Documentation

All architecture policies, specifications, and plans are consolidated within this GitHub Wiki:
- [[Principles]]: Definitive reference for all 103+ software engineering and design principles
- [[Architecture]]: Multi-tier microkernel and component isolation architecture
- [[Components-Catalog]]: Complete directory of all SigmaOS repositories and contracts
- [[Distro-Parity-Status]]: Cross-distro parity verification vs Arch, Mint, Debian, and Omarchy
- [[Tri-Distro-Superiority-Architecture]]: Comprehensive synthesis of Arch, Mint, and Debian paradigms
- [[Data-Science-Tools]]: Tabular compute, Excel OpenXML, and analytics strategy
- [[Craft-Creative-Tools-Strategy]]: Creative suite architecture (3D, Vector, Sound, Word, CAD, Animation)
- [[BetterOffice-and-RDBMS-Strategy]]: Office suite and enterprise relational database engines
