# SigmaOS Package Metadata

This document describes SigmaOS's package metadata procedures, inspired by Arch Linux.

## 🎯 Package Metadata Philosophy

SigmaOS follows a package metadata philosophy, inspired by Arch Linux:
- **Informative**: Rich package metadata
- **Searchable**: Searchable package information
- **Consistent**: Consistent metadata format
- **User-controlled**: User controls metadata
- **Documented**: Well-documented procedures

## 📐 Package Metadata Fields

### Core Metadata
```bash
# Package name
pkgname="package-name"

# Package version
pkgver="1.0.0"

# Package release
pkgrel=1

# Package description
pkgdesc="Package description"

# Package architecture
arch=('x86_64' 'aarch64')
```

### License Metadata
```bash
# Package license
license=('GPL-3.0-or-later' 'MIT')

# Custom license
license=('custom:custom-license')
```

### URL Metadata
```bash
# Package URL
url="https://example.com/package"

# Source URL
source=("https://example.com/package-${pkgver}.tar.gz")

# Homepage
homepage="https://example.com"
```

## 🔧 Dependency Metadata

### Build Dependencies
```bash
# Build dependencies
makedepends=('gcc' 'make' 'rust')

# Check dependencies
checkdepends=('pytest' 'shellcheck')

# Source dependencies
source=("package-${pkgver}.tar.gz")
```

### Runtime Dependencies
```bash
# Runtime dependencies
depends=('dependency1' 'dependency2')

# Optional dependencies
optdepends=('optional1: description' 'optional2: description')

# Conflicts
conflicts=('conflicting-package')
```

## 🎨 Package Groups

### Group Membership
```bash
# Package groups
groups=('base' 'development' 'graphics')

# Group dependencies
provides=('package-name=1.0.0')
```

### Virtual Packages
```bash
# Virtual package
provides=('virtual-package')

# Virtual package version
provides=('virtual-package=1.0.0')
```

## 📊 Package Backup

### Backup Files
```bash
# Backup files
backup=('/etc/config/file.conf' '/etc/config/file2.conf')

# Backup directories
backup=('/etc/config/')
```

### Configuration Files
```bash
# Configuration files
backup=('/etc/sigpkg/sigpkg.conf')

# System configuration
backup=('/etc/system.conf')
```

## 🔧 Package Validation

### Checksums
```bash
# SHA256 checksums
sha256sums=('checksum1' 'checksum2')

# MD5 checksums
md5sums=('checksum1' 'checksum2')

# Skip checksums
skipsums=1
```

### GPG Verification
```bash
# GPG signature
validpgpkeys=('key-id')

# Skip GPG verification
skipgpg=1
```

## 🔄 Package Installation

### Install Script
```bash
# Pre-install script
pre_install() {
    echo "Pre-install"
}

# Post-install script
post_install() {
    echo "Post-install"
}

# Pre-remove script
pre_remove() {
    echo "Pre-remove"
}

# Post-remove script
post_remove() {
    echo "Post-remove"
}
```

### Pre/Post Upgrade
```bash
# Pre-upgrade script
pre_upgrade() {
    echo "Pre-upgrade"
}

# Post-upgrade script
post_upgrade() {
    echo "Post-upgrade"
}
```

## 🎯 Best Practices

### Metadata Practices
- Use descriptive package names
- Provide clear descriptions
- Document dependencies
- Specify correct licenses
- Maintain consistent metadata

### Metadata Safety
- Verify metadata accuracy
- Test metadata changes
- Document metadata decisions
- Monitor metadata impact
- Keep metadata current

## 🎓 Learning from Arch Linux

### Arch Linux Package Metadata
- **Informative**: Rich package metadata
- **Searchable**: Searchable package information
- **Consistent**: Consistent metadata format
- **Documented**: Well documented
- **Community**: Community knowledge

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide rich metadata
- Maintain consistency
- Document thoroughly
- Leverage community knowledge
- Ensure searchability

## ⚠️ Metadata Risks

### Metadata Risks
- Metadata may be incorrect
- Metadata may be incomplete
- Metadata may be inconsistent
- Metadata may cause conflicts
- Metadata may be misleading

### Risk Mitigation
- Verify metadata accuracy
- Test metadata changes
- Document metadata decisions
- Monitor metadata impact
- Keep metadata current

## 🔗 Resources

- [Package Building](Package-Building.md) - Package building guide
- [Package Configuration](Package-Configuration.md) - Package configuration guide
- [Package Management](Package-Management.md) - Package management guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
