# SigmaOS Multi-Repository Governance

## Overview
SigmaOS is organized as a multi-repository architecture inspired by Linux Mint and Omarchy Linux. This document defines the governance structure linking all repositories.

## Repository Catalog

### Core Foundation (Tier 0) - No Dependencies
- **SigmaOS-kernel**: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel
  - CPU architecture support, memory management, scheduler, syscall dispatch, signal handling
  - Foundation for all other repositories

- **SigmaOS-klib**: https://github.com/AaryanSinghChauhan09/SigmaOS-klib
  - Kernel library with common utilities and abstractions

- **SigmaOS-bootloader**: https://github.com/AaryanSinghChauhan09/SigmaOS-bootloader
  - UEFI 2.10 ESP bootloader with PCIe NVMe 1.4 storage driver

### Core Services (Tier 1) - Depend on Tier 0
- **SigmaOS-iso**: https://github.com/AaryanSinghChauhan09/SigmaOS-ISO
  - ISO image builder with multi-architecture support
  - Status: ✅ Extracted

- **SigmaOS-package**: https://github.com/AaryanSinghChauhan09/SigmaOS-package
  - Universal package manager (APT, pacman, Flatpak, Snap)
  - Status: ✅ Extracted

- **SigmaOS-drivers**: https://github.com/AaryanSinghChauhan09/SigmaOS-drivers
  - Driver management with hardware detection
  - Status: ✅ Extracted

- **SigmaOS-security**: https://github.com/AaryanSinghChauhan09/SigmaOS-security
  - Security framework (SELinux, AppArmor, Landlock, seccomp, pledge, Capsicum)
  - Status: ✅ Extracted

- **SigmaOS-network**: https://github.com/AaryanSinghChauhan09/SigmaOS-network
  - Network interface management
  - Status: ✅ Extracted

- **SigmaOS-filesystem**: https://github.com/AaryanSinghChauhan09/SigmaOS-filesystem
  - VFS abstraction layer with Ext4, FAT32, NTFS drivers
  - Status: ✅ Extracted

- **SigmaOS-storage**: https://github.com/AaryanSinghChauhan09/SigmaOS-storage
  - Storage management and abstraction
  - Status: ✅ Extracted

- **SigmaOS-bootloader**: https://github.com/AaryanSinghChauhan09/SigmaOS-bootloader
  - UEFI bootloader and boot configuration
  - Status: ✅ Extracted

- **SigmaOS-init**: https://github.com/AaryanSinghChauhan09/SigmaOS-init
  - System initialization and init system
  - Status: ✅ Extracted

- **SigmaOS-hardware**: https://github.com/AaryanSinghChauhan09/SigmaOS-hardware
  - Hardware abstraction and device management
  - Status: ✅ Extracted

- **SigmaOS-installer**: https://github.com/AaryanSinghChauhan09/SigmaOS-installer
  - System installer and setup wizard
  - Status: ✅ Extracted

- **SigmaOS-klib**: https://github.com/AaryanSinghChauhan09/SigmaOS-klib
  - Kernel library with common utilities and abstractions
  - Status: ✅ Extracted

### Subsystem Services (Tier 1.5) - Depend on Tier 0
- **SigmaOS-audio**: https://github.com/AaryanSinghChauhan09/SigmaOS-audio
  - Audio subsystem and management (PipeWire, ALSA)
  - Status: ✅ Extracted

- **SigmaOS-bluetooth**: https://github.com/AaryanSinghChauhan09/SigmaOS-bluetooth
  - Bluetooth management and support (BlueZ)
  - Status: ✅ Extracted

- **SigmaOS-accessibility**: https://github.com/AaryanSinghChauhan09/SigmaOS-accessibility
  - Accessibility features and support (screen reader, magnifier)
  - Status: ✅ Extracted

- **SigmaOS-power-manager**: https://github.com/AaryanSinghChauhan09/SigmaOS-power-manager
  - Power management and battery optimization
  - Status: ✅ Extracted

- **SigmaOS-input**: https://github.com/AaryanSinghChauhan09/SigmaOS-input
  - Input device management (keyboard, mouse, touch)
  - Status: ✅ Extracted

- **SigmaOS-crypto**: https://github.com/AaryanSinghChauhan09/SigmaOS-crypto
  - Cryptographic primitives and libraries
  - Status: ✅ Extracted

- **SigmaOS-auth**: https://github.com/AaryanSinghChauhan09/SigmaOS-auth
  - Authentication and authorization framework (PAM)
  - Status: ✅ Extracted

- **SigmaOS-printing**: https://github.com/AaryanSinghChauhan09/SigmaOS-printing
  - Printing system and printer management (CUPS)
  - Status: ✅ Extracted

- **SigmaOS-gpu**: https://github.com/AaryanSinghChauhan09/SigmaOS-gpu
  - GPU and graphics subsystem
  - Status: ✅ Extracted

- **SigmaOS-compositor**: https://github.com/AaryanSinghChauhan09/SigmaOS-compositor
  - Display compositor (Wayland-based)
  - Status: ✅ Extracted

- **SigmaOS-brand-logo**: https://github.com/AaryanSinghChauhan09/SigmaOS-brand-logo
  - Brand assets and logo management
  - Status: ✅ Extracted

- **SigmaOS-locale**: https://github.com/AaryanSinghChauhan09/SigmaOS-locale
  - Locale and time management
  - Status: ✅ Extracted

- **SigmaOS-clipboard**: https://github.com/AaryanSinghChauhan09/SigmaOS-clipboard
  - Clipboard management
  - Status: ✅ Extracted

- **SigmaOS-notification**: https://github.com/AaryanSinghChauhan09/SigmaOS-notification
  - Notification system
  - Status: ✅ Extracted

- **SigmaOS-launcher**: https://github.com/AaryanSinghChauhan09/SigmaOS-launcher
  - Application launcher
  - Status: ✅ Extracted

- **SigmaOS-wallpaper**: https://github.com/AaryanSinghChauhan09/SigmaOS-wallpaper
  - Wallpaper and background management
  - Status: ✅ Extracted

- **SigmaOS-diagnostics**: https://github.com/AaryanSinghChauhan09/SigmaOS-diagnostics
  - System diagnostics and troubleshooting
  - Status: ✅ Extracted

- **SigmaOS-onboarding**: https://github.com/AaryanSinghChauhan09/SigmaOS-onboarding
  - User onboarding and welcome wizard
  - Status: ✅ Extracted

- **SigmaOS-panel**: https://github.com/AaryanSinghChauhan09/SigmaOS-panel
  - Desktop panel and bar widgets
  - Status: ✅ Extracted

- **SigmaOS-session-manager**: https://github.com/AaryanSinghChauhan09/SigmaOS-session-manager
  - Session management
  - Status: ✅ Extracted

- **SigmaOS-display-manager**: https://github.com/AaryanSinghChauhan09/SigmaOS-display-manager
  - Display manager and screen management
  - Status: ✅ Extracted

- **SigmaOS-remote-desktop**: https://github.com/AaryanSinghChauhan09/SigmaOS-remote-desktop
  - Remote desktop support
  - Status: ✅ Extracted

- **SigmaOS-automation**: https://github.com/AaryanSinghChauhan09/SigmaOS-automation
  - Automation and scripting framework
  - Status: ✅ Extracted

- **SigmaOS-ai**: https://github.com/AaryanSinghChauhan09/SigmaOS-ai
  - AI and ML integration
  - Status: ✅ Extracted

- **SigmaOS-gaming**: https://github.com/AaryanSinghChauhan09/SigmaOS-gaming
  - Gaming support and optimization
  - Status: ✅ Extracted

- **SigmaOS-container**: https://github.com/AaryanSinghChauhan09/SigmaOS-container
  - Container and virtualization support
  - Status: ✅ Extracted

- **SigmaOS-database**: https://github.com/AaryanSinghChauhan09/SigmaOS-database
  - Database and storage engines
  - Status: ✅ Extracted

- **SigmaOS-sandbox**: https://github.com/AaryanSinghChauhan09/SigmaOS-sandbox
  - Sandbox and confinement
  - Status: ✅ Extracted

- **SigmaOS-toolchain**: https://github.com/AaryanSinghChauhan09/SigmaOS-toolchain
  - Toolchain and build system
  - Status: ✅ Extracted

- **SigmaOS-browser**: https://github.com/AaryanSinghChauhan09/SigmaOS-browser
  - Browser and web integration
  - Status: ✅ Extracted

- **SigmaOS-creative**: https://github.com/AaryanSinghChauhan09/SigmaOS-creative
  - Creative and media tools
  - Status: ✅ Extracted

- **SigmaOS-smartcard**: https://github.com/AaryanSinghChauhan09/SigmaOS-smartcard
  - Smartcard and hardware token support
  - Status: ✅ Extracted

- **SigmaOS-theming**: https://github.com/AaryanSinghChauhan09/SigmaOS-theming
  - Theming system and UI styling
  - Status: ✅ Extracted

- **SigmaOS-virtualization**: https://github.com/AaryanSinghChauhan09/SigmaOS-virtualization
  - Virtualization and VM support
  - Status: ✅ Extracted

- **SigmaOS-testing**: https://github.com/AaryanSinghChauhan09/SigmaOS-testing
  - Testing framework and validation suite
  - Status: ✅ Extracted

- **SigmaOS-tools**: https://github.com/AaryanSinghChauhan09/SigmaOS-tools
  - System tools and utilities
  - Status: ✅ Extracted

- **SigmaOS-video**: https://github.com/AaryanSinghChauhan09/SigmaOS-video
  - Video processing and codecs
  - Status: ✅ Extracted

- **SigmaOS-ui**: https://github.com/AaryanSinghChauhan09/SigmaOS-ui
  - UI framework and quickshell
  - Status: ✅ Extracted

- **SigmaOS-userland**: https://github.com/AaryanSinghChauhan09/SigmaOS-userland
  - Userland libraries and utilities
  - Status: ✅ Extracted

- **SigmaOS-support**: https://github.com/AaryanSinghChauhan09/SigmaOS-support
  - Support and help system
  - Status: ✅ Extracted

- **SigmaOS-memory**: https://github.com/AaryanSinghChauhan09/SigmaOS-memory
  - Memory management and thermal control
  - Status: ✅ Extracted

- **SigmaOS-warpinator**: https://github.com/AaryanSinghChauhan09/SigmaOS-warpinator
  - LAN file sharing (Warpinator-inspired)
  - Status: ✅ Extracted

- **SigmaOS-logging**: https://github.com/AaryanSinghChauhan09/SigmaOS-logging
  - Logging and tracing system
  - Status: ✅ Extracted

- **SigmaOS-usb**: https://github.com/AaryanSinghChauhan09/SigmaOS-usb
  - USB and TPM support
  - Status: ✅ Extracted

- **SigmaOS-system**: https://github.com/AaryanSinghChauhan09/SigmaOS-system
  - System management and systemd integration
  - Status: ✅ Extracted

- **SigmaOS-audit**: https://github.com/AaryanSinghChauhan09/SigmaOS-audit
  - Audit and compliance system
  - Status: ✅ Extracted

- **SigmaOS-integration**: https://github.com/AaryanSinghChauhan09/SigmaOS-integration
  - Integration framework and bridges
  - Status: ✅ Extracted

- **SigmaOS-workflow**: https://github.com/AaryanSinghChauhan09/SigmaOS-workflow
  - Workflow and orchestration engine
  - Status: ✅ Extracted

- **SigmaOS-customization**: https://github.com/AaryanSinghChauhan09/SigmaOS-customization
  - Customization and configuration framework
  - Status: ✅ Extracted

- **SigmaOS-plugin**: https://github.com/AaryanSinghChauhan09/SigmaOS-plugin
  - Plugin and extension system
  - Status: ✅ Extracted

- **SigmaOS-virt**: https://github.com/AaryanSinghChauhan09/SigmaOS-virt
  - VirtIO drivers and paravirtualization
  - Status: ✅ Extracted

### Desktop Platform (Tier 2) - Depend on Tier 0-1
- **SigmaOS-desktop-environment**: https://github.com/AaryanSinghChauhan09/SigmaOS-desktop-environment
  - Main desktop environment (Zenith/Cinnamon-based)
  - Status: ✅ Extracted

- **SigmaOS-window-management-library**: https://github.com/AaryanSinghChauhan09/SigmaOS-window-management-library
  - Window management library with tiling/floating support

- **SigmaOS-theme-desktop-environment**: https://github.com/AaryanSinghChauhan09/SigmaOS-theme-desktop-environment
  - Desktop themes with Mint-Y color palette

### User Applications (Tier 3) - Depend on Tier 0-2
- **SigmaOS-software-manager**: https://github.com/AaryanSinghChauhan09/SigmaOS-software-manager
  - GUI software manager with plugin backend architecture
  - Status: ✅ Extracted

- **SigmaOS-file-manager-system**: https://github.com/AaryanSinghChauhan09/SigmaOS-file-manager-system
  - File manager with dual-pane, preview, batch operations

- **SigmaOS-terminal**: https://github.com/AaryanSinghChauhan09/SigmaOS-terminal
  - Terminal emulator with modern features, tabs, splits

- **SigmaOS-screen-recorder**: https://github.com/AaryanSinghChauhan09/SigmaOS-screen-recorder
  - Screen recording with multiple formats
  - Status: ✅ Extracted

- **SigmaOS-screen-shot**: https://github.com/AaryanSinghChauhan09/SigmaOS-screen-shot
  - Screenshot tool with multiple modes
  - Status: ✅ Extracted

- **SigmaOS-player**: https://github.com/AaryanSinghChauhan09/SigmaOS-player
  - Media player with multiple codec support

- **SigmaOS-photo-viewer**: https://github.com/AaryanSinghChauhan09/SigmaOS-photo-viewer
  - Image viewer with basic editing

- **SigmaOS-draw**: https://github.com/AaryanSinghChauhan09/SigmaOS-draw
  - Drawing application

### System Utilities (Tier 4) - Depend on Tier 0-2
- **SigmaOS-update**: https://github.com/AaryanSinghChauhan09/SigmaOS-update
  - System update manager with kernel selection
  - Status: ✅ Extracted

- **SigmaOS-backup-tool**: https://github.com/AaryanSinghChauhan09/SigmaOS-backup-tool
  - System backup and restore with snapshot support
  - Status: ✅ Extracted

- **SigmaOS-stick**: https://github.com/AaryanSinghChauhan09/SigmaOS-stick
  - USB image writer and formatter
  - Status: ✅ Extracted

- **SigmaOS-timeshift**: https://github.com/AaryanSinghChauhan09/SigmaOS-timeshift
  - System snapshot and restore tool
  - Status: ✅ Extracted

### Additional Repositories
See `wiki/REPOSITORY_MIGRATION_MATRIX.md` for complete catalog of 195 repositories.

## Dependency Graph

```
SigmaOS-kernel (foundation)
├── SigmaOS-iso ✅
├── SigmaOS-package
├── SigmaOS-drivers
├── SigmaOS-security
├── SigmaOS-network
├── SigmaOS-filesystem
├── SigmaOS-audio
├── SigmaOS-bluetooth
├── SigmaOS-accessibility
├── SigmaOS-power-manager
├── SigmaOS-input
├── SigmaOS-crypto
├── SigmaOS-auth
├── SigmaOS-printing
└── SigmaOS-klib

SigmaOS-klib
├── SigmaOS-desktop-environment
├── SigmaOS-terminal
└── SigmaOS-filesystem

SigmaOS-desktop-environment
├── SigmaOS-window-management-library
├── SigmaOS-theme-desktop-environment
├── SigmaOS-file-manager-system
├── SigmaOS-software-manager ✅
├── SigmaOS-screen-recorder ✅
└── SigmaOS-screen-shot ✅

SigmaOS-package
├── SigmaOS-software-manager ✅
└── SigmaOS-update

SigmaOS-crypto
└── SigmaOS-auth
```

## Release Coordination

### Version Bumping Strategy
- Tier 0 repos: Monthly LTS releases
- Tier 1 repos: Bi-weekly releases
- Tier 2 repos: Weekly releases
- Tier 3+ repos: Weekly or as needed

### Breaking Change Process
1. Deprecate old API (with warning) for 1 release cycle
2. Introduce new API alongside old API
3. Remove old API in next major version
4. Update dependent repositories
5. Coordinate release across all affected repos

## Principles Applied

### MODULARITY
- Each repository has single, well-defined responsibility
- Clear boundaries between components

### LOOSE COUPLING
- Minimal dependencies between repositories
- Communication via well-defined trait interfaces

### INTERFACE SEGREGATION
- Minimal, focused public APIs
- No repository depends on internal implementation details

### DEPENDENCY INVERSION
- High-level repositories depend on abstractions (traits)
- Kernel provides trait definitions that userland implements

### DETERMINISTIC TESTING
- Each repository has standalone tests
- Cross-repo integration tests in main SigmaOS repo

### ZERO-COPY
- Design APIs to avoid unnecessary data copying
- Use shared memory where appropriate

### FAIL-FAST
- Validate dependencies at build time
- Detect version conflicts early

## CI/CD Strategy

### Per-Repository CI
- Each repository has its own CI pipeline
- Runs unit tests, linting, formatting checks

### Cross-Repository Integration Tests
- Main SigmaOS repository runs integration tests
- Tests actual usage of repository combinations

### Release Pipeline
- Automated release for each repository
- Coordinated releases for dependent repositories

## Governance

### Repository Ownership
- Each repository has designated maintainers
- Maintainers approve PRs to their repository
- Cross-repo changes require approval from all affected maintainers

### API Review Process
1. Proposed API change documented in RFC
2. Community review (2 weeks minimum)
3. SIG (Special Interest Group) approval
4. Implementation
5. Testing and validation
6. Release

### Backward Compatibility Policy
- Public APIs cannot break without major version bump
- Internal APIs may break at any time
- Document deprecated APIs with removal timeline

## Documentation

### Wiki Repository
- Centralized documentation in SigmaOS.wiki
- Architecture documentation, development plans, user guides
- API documentation

### Per-Repository Documentation
- README.md with overview and usage
- API documentation in code comments
- Contributing guidelines

## Success Metrics

### Code Quality
- Each repository has > 80% test coverage
- Zero high-severity security vulnerabilities
- Code complexity metrics within thresholds

### Build Performance
- Full build of all repositories < 30 minutes
- Incremental build < 2 minutes
- CI/CD pipeline < 10 minutes per PR

### Developer Experience
- Clear documentation for all public APIs
- Easy to add new repositories
- Minimal boilerplate for new components

## Migration Status

### Completed ✅
- Phase 1: Repository migration matrix
- Phase 2: Component boundaries and dependency contracts
- Phase 3: GitHub organization structure (144/195 repos initialized)
- Phase 4: SigmaOS-kernel extraction
- Phase 5: Desktop environment extraction
- Phase 6: Screen subsystem extraction (recorder, screenshot)
- Phase 7: Software manager extraction
- Phase 8: ISO builder extraction
- Phase 9: Governance document (this file)
- Phase 10: Wiki consolidation
- Phase 11: Documentation cleanup in main repo
- Phase 12: Cross-repo CI/CD setup
- Phase 13: Tier 1 core services extraction (package, drivers, security, network, filesystem)
- Phase 14: Tier 4 system utilities extraction (update, backup, timeshift, stick)
- Phase 15: Tier 1.5 subsystems extraction (audio, bluetooth, accessibility, power, input, crypto, auth, printing)
- Phase 16: Additional core services extraction (storage, bootloader, init, hardware, installer)
- Phase 17: Graphics and UI extraction (gpu, compositor, brand-logo)
- Phase 18: Desktop utilities extraction (locale, clipboard, notification, launcher, wallpaper, diagnostics, onboarding)
- Phase 19: Extended subsystems extraction (panel, session-manager, display-manager, remote-desktop, automation, ai, gaming, container, database, sandbox, toolchain, browser, creative, smartcard)
- Phase 20: Advanced subsystems extraction (theming, virtualization, testing, tools, video, ui, userland, support, memory, warpinator, logging, usb, system, audit, integration, workflow, customization, plugin, virt)
- Phase 21: Framework extraction (location, community, legal, dashboard, microphone, governance, cli-router, compatibility, loader, distro, compiler, development, fs, lang, io, ipc, interrupt, snapshot, acpi, system-apps, access)
- Phase 22: Additional extraction (device, functions, sigpkg, cinnamon, bin)

### Pending ⏳
- Remaining 55+ repository extractions (Tier 2-6 repos, themes, documentation, etc.)
- Note: GitHub rate limit reached for repository creation; 52 repos ready locally to push when limit resets

## References

- Linux Mint: https://github.com/linuxmint
- Omarchy: https://github.com/omacom
- Repository Migration Matrix: wiki/REPOSITORY_MIGRATION_MATRIX.md
- Component Boundaries: wiki/COMPONENT_BOUNDARIES_AND_DEPENDENCY_CONTRACTS.md
