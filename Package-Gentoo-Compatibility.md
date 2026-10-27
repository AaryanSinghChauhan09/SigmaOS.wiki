# SigmaOS Package Gentoo Compatibility

This document describes SigmaOS's Gentoo package compatibility procedures, inspired by Arch Linux.

## 🎯 Gentoo Compatibility Philosophy

SigmaOS follows a Gentoo compatibility philosophy, inspired by Arch Linux:
- **Source**: Source-based package management
- **Flexible**: Flexible compilation options
- **User-controlled**: User controls compilation
- **Documented**: Well-documented procedures
- **Transparent**: Transparent compilation

## 📐 Gentoo Basics

### Portage Installation
```bash
# Install Portage
sigpkg install portage

# Configure Portage
/etc/sigpkg/portage.conf

# Sync Portage tree
sigpkg sync --portage
```

### Ebuild Installation
```bash
# Install from ebuild
sigpkg install --ebuild package.ebuild

# Install with USE flags
sigpkg install --use "flag1 flag2" package-name

# Install from overlay
sigpkg install --overlay overlay-name package-name
```

## 🔧 Gentoo Operations

### Compile Package
```bash
# Compile package
sigpkg compile package-name

# Compile with specific CFLAGS
sigpkg compile --cflags "-O2 -march=native" package-name

# Compile with optimization
sigpkg compile --optimize package-name
```

### Install Compiled Package
```bash
# Install compiled package
sigpkg install --compiled package-name

# Install with dependencies
sigpkg install --compiled --deps package-name

# Install from binary
sigpkg install --binary package.tbz2
```

## 🎨 USE Flags

### USE Flag Management
```bash
# Set USE flags
sigpkg use --set "flag1 flag2" package-name

# List USE flags
sigpkg use --list package-name

# Global USE flags
/etc/sigpkg/make.conf
USE="flag1 flag2 -flag3"
```

### USE Flag Configuration
```bash
# Configure USE flags
/etc/sigpkg/package.use

# Profile USE flags
/etc/sigpkg/profiles/
```

## 📊 Gentoo Overlays

### Overlay Management
```bash
# Add overlay
sigpkg overlay --add overlay-name

# List overlays
sigpkg overlay --list

# Sync overlay
sigpkg overlay --sync overlay-name
```

### Overlay Configuration
```bash
# Configure overlays
/etc/sigpkg/repos.conf/

[overlay-name]
location = /var/db/repos/overlay-name
sync-type = git
sync-uri = https://github.com/user/overlay.git
```

## 🔧 Compilation Options

### CFLAGS Configuration
```bash
# Configure CFLAGS
/etc/sigpkg/make.conf

CFLAGS="-O2 -pipe"
CXXFLAGS="${CFLAGS}"
```

### MAKEOPTS Configuration
```bash
# Configure MAKEOPTS
/etc/sigpkg/make.conf

MAKEOPTS="-j$(nproc)"
```

## 🔄 Gentoo Automation

### Gentoo Script
```bash
#!/bin/bash
# Gentoo script
sigpkg sync --portage
sigpkg compile package-name
sigpkg install --compiled package-name
```

### Automated Gentoo
```bash
# Enable automated Gentoo monitoring
systemctl enable sigpkg-gentoo.timer

# Configure Gentoo schedule
/etc/systemd/system/sigpkg-gentoo.timer
```

## 🎯 Best Practices

### Gentoo Practices
- Configure USE flags carefully
- Optimize compilation for your hardware
- Test compiled packages
- Document compilation procedures
- Monitor compilation time

### Gentoo Safety
- Review USE flags before compilation
- Test compilation in safe environment
- Monitor compilation errors
- Document compilation decisions
- Keep backups

## 🎓 Learning from Arch Linux

### Arch Linux Gentoo Compatibility
- **Source**: Source-based package management
- **Flexible**: Flexible compilation options
- **Documented**: Well documented
- **Community**: Community knowledge
- **Transparent**: Transparent compilation

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide Gentoo compatibility
- Maintain flexibility
- Document thoroughly
- Leverage community knowledge
- Ensure transparency

## ⚠️ Gentoo Risks

### Gentoo Risks
- Compilation may fail
- Compilation may take long time
- Compilation may have errors
- Compilation may not be optimal
- Compilation may break system

### Risk Mitigation
- Test compilation in safe environment
- Monitor compilation errors
- Review USE flags carefully
- Keep backups
- Document compilation decisions

## 🔗 Resources

- [Package Building](Package-Building.md) - Package building guide
- [Package Compilation](Package-Compilation.md) - Package compilation guide
- [Package Configuration](Package-Configuration.md) - Package configuration guide

---

**Last Updated:** 2026-10-27
**Generated with [Devin](https://devin.ai)**
