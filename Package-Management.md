# SigmaOS Package Management

This document describes the package management system for SigmaOS, inspired by Arch Linux's pacman and AUR.

## 📦 Package Management Philosophy

SigmaOS package management follows these principles:
- **KISS**: Keep It Simple, Stupid - Simple and predictable
- **Minimalism**: Only install what you need
- **User-centric**: Put the user in control
- **Rolling updates**: Continuous updates, no major version jumps
- **Community-driven**: Community contributes packages

## 🎯 Package Manager Overview

SigmaOS uses a modern package management system inspired by Arch Linux:
- **sigpkg**: Primary package manager
- **Repository-based**: Binary packages from official repositories
- **AUR-inspired**: Community repository for user packages
- **Dependency resolution**: Automatic dependency handling
- **Rolling updates**: Continuous delivery model

## 📋 Package Repositories

### Official Repositories
- **Core**: Essential packages for a functional system
- **Extra**: Additional packages not in core
- **Community**: Community-maintained packages
- **Testing**: Packages being tested for stability

### Community Repository
- **SigmaUR**: SigmaOS User Repository (AUR-inspired)
- User-submitted package builds
- Community reviewed
- Build from source

## 🔧 Package Manager Commands

### Package Operations

#### Installing Packages
```bash
# Install a package
sigpkg install package-name

# Install multiple packages
sigpkg install package1 package2 package3

# Install from local file
sigpkg install ./package.sig
```

#### Removing Packages
```bash
# Remove a package
sigpkg remove package-name

# Remove package and dependencies
sigpkg remove --cascade package-name

# Remove package and config files
sigpkg remove --nosave package-name
```

#### Updating Packages
```bash
# Update all packages
sigpkg update

# Update specific package
sigpkg update package-name

# Update and sync repositories
sigpkg update --sync
```

#### Querying Packages
```bash
# Search for a package
sigpkg search package-name

# List installed packages
sigpkg list

# Show package information
sigpkg info package-name

# Check which package owns a file
sigpkg query --owns /path/to/file
```

### Repository Operations

#### Syncing Repositories
```bash
# Sync all repositories
sigpkg sync

# Sync specific repository
sigpkg sync core
```

#### Cleaning Cache
```bash
# Clean package cache
sigpkg clean

# Remove uninstalled packages from cache
sigpkg clean --removed
```

## 📦 Package Format

### Package Structure
```
package.sig
├── .SIGINFO          # Package metadata
├── .INSTALL          # Installation script
├── .CHANGELOG        # Changelog
├── usr/
│   ├── bin/          # Binaries
│   ├── lib/          # Libraries
│   └── share/        # Shared data
├── etc/              # Configuration files
└── var/              # Variable data
```

### Package Metadata
```toml
# .SIGINFO
name = "sigmaos-package"
version = "1.0.0"
release = "1"
arch = "x86_64"
depends = ["dependency1", "dependency2"]
optdepends = ["optional1", "optional2"]
provides = ["alias"]
conflicts = ["conflicting-package"]
description = "Package description"
url = "https://github.com/example/package"
```

## 🏗️ Building Packages

### Package Build File
```bash
# SIGBUILD
pkgname="example-package"
pkgver="1.0.0"
pkgrel="1"
pkgdesc="Example package description"
arch=("x86_64")
url="https://github.com/example/package"
license=("MIT")
depends=("dependency1" "dependency2")
makedepends=("rust" "cargo")

build() {
    cd "$pkgname-$pkgver"
    cargo build --release
}

package() {
    cd "$pkgname-$pkgver"
    install -Dm755 target/release/example "$pkgdir/usr/bin/example"
}
```

### Building from Source
```bash
# Build package from SIGBUILD
sigpkg build SIGBUILD

# Install built package
sigpkg install ./example-package-1.0.0-1-x86_64.sig
```

## 🌐 SigmaUR (User Repository)

### Package Submission
```bash
# Clone package from SigmaUR
sigpkg clone package-name

# Build package
cd package-name
sigpkg build SIGBUILD

# Install package
sigpkg install ./package.sig
```

### Package Guidelines
- Follow packaging standards
- Provide working SIGBUILD
- Include proper dependencies
- Test before submission
- Update regularly

## 🔍 Dependency Resolution

### Dependency Types
- **Hard dependencies**: Required for package to function
- **Optional dependencies**: Optional features
- **Make dependencies**: Required only for building
- **Check dependencies**: Required for testing

### Conflict Resolution
```bash
# Check for conflicts before install
sigpkg install --check-conflicts package-name

# Force installation despite conflicts
sigpkg install --force package-name
```

## 🔄 Rolling Updates

### Update Policy
- Continuous updates
- No major version jumps
- Testing before promotion
- Backward compatibility

### Update Process
1. Package updated in testing repository
2. Community testing
3. Promotion to core/extra
4. User systems updated

## 📊 Package Statistics

### Repository Statistics
- Total packages in core
- Total packages in extra
- Total packages in community
- Total packages in SigmaUR

### Usage Statistics
- Most installed packages
- Most popular packages
- Update frequency
- Download counts

## 🔐 Package Security

### Package Signing
```bash
# Sign package
sigpkg sign package.sig

# Verify package signature
sigpkg verify package.sig
```

### Security Checks
- Package signature verification
- Hash verification
- Trusted repositories only
- Regular security audits

## 🎯 Integration with SigmaOS

### System Integration
- **SigmaOS-package**: Package manager implementation
- **SigmaOS-kernel**: Kernel package
- **SigmaOS-desktop**: Desktop environment packages
- **SigmaOS-tools**: System tools packages

### Update Integration
- System update integration
- Desktop update notifications
- Automatic update scheduling
- Rollback support

## 📝 Package Documentation

### Documentation Requirements
- Package description
- Usage instructions
- Configuration examples
- Troubleshooting guide

### Documentation Standards
- Clear and concise
- Include examples
- Cover common use cases
- Link to upstream docs

## 🔗 Resources

- [Architecture](Architecture.md) - Architecture documentation
- [Installation](Installation.md) - Installation guide
- [Contributing](Contributing.md) - Contribution guidelines

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
