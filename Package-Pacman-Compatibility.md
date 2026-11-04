# SigmaOS Package Pacman Compatibility

This document describes SigmaOS's pacman compatibility procedures, inspired by Arch Linux.

## 🎯 Pacman Compatibility Philosophy

SigmaOS follows a pacman compatibility philosophy, inspired by Arch Linux:
- **Compatible**: Compatible with pacman ecosystem
- **Compatible**: Compatible with pacman packages
- **User-controlled**: User controls compatibility
- **Documented**: Well-documented procedures
- **Transparent**: Transparent compatibility

## 📐 Pacman Compatibility

### Pacman Command Compatibility
```bash
# pacman-compatible commands
sigpkg -S package-name          # Install package
sigpkg -R package-name          # Remove package
sigpkg -Syu                     # Update system
sigpkg -Ss package-name         # Search package
sigpkg -Qi package-name         # Query package info
```

### Pacman Database Compatibility
```bash
# pacman-compatible database operations
sigpkg -Sy                      # Update database
sigpkg -Q                       # Query database
sigpkg -Qm                      # Query foreign packages
sigpkg -Qe                      # Query explicitly installed
```

## 🔧 Package Compatibility

### Arch Package Installation
```bash
# Install Arch package
sigpkg install --arch package-name

# Install from Arch repository
sigpkg install --repo core package-name

# Install Arch dependencies
sigpkg install --arch-deps package-name
```

### Package Conversion
```bash
# Convert Arch package
sigpkg convert --arch package-file.pkg.tar.zst

# Convert to SigmaOS format
sigpkg convert --to-sigmaos package-file.pkg.tar.zst

# Convert with dependencies
sigpkg convert --with-deps package-file.pkg.tar.zst
```

## 🎨 Repository Compatibility

### Arch Repository Sync
```bash
# Sync Arch repository
sigpkg sync --arch-repo core

# Sync multiple Arch repositories
sigpkg sync --arch-repo core,extra,community

# Sync with verification
sigpkg sync --arch-repo --verify core
```

### Mirror Compatibility
```bash
# Use Arch mirrors
sigpkg mirror --arch mirror-url

# Use Arch mirror list
sigpkg mirror --arch-list

# Configure Arch mirrors
/etc/sigpkg/arch-mirrors.conf
```

## 📊 Configuration Compatibility

### Pacman Configuration
```bash
# Pacman-compatible configuration
/etc/sigpkg/pacman.conf

# Repository configuration
[core]
SigLevel = Required
Server = https://repo.sigmaos.org/$repo/os/$arch

[extra]
SigLevel = Optional
Server = https://repo.sigmaos.org/$repo/os/$arch
```

### Pacman Hooks
```bash
# Pacman-compatible hooks
/etc/sigpkg/hooks/

# Hook execution
[Trigger]
Type = Package
Operation = Install
Target = package-name

[Action]
Description = Running pacman-compatible hook
When = Post
Exec = /usr/share/libalpm/scripts/hook-script
```

## 🔧 Migration Tools

### Arch Migration
```bash
# Migrate from Arch
sigpkg migrate --arch

# Migrate with backup
sigpkg migrate --arch --backup

# Migrate specific packages
sigpkg migrate --arch package1 package2
```

### Package Migration
```bash
# Migrate package database
sigpkg migrate --database

# Migrate configuration
sigpkg migrate --config

# Migrate with verification
sigpkg migrate --verify
```

## 🔄 Compatibility Automation

### Compatibility Script
```bash
#!/bin/bash
# Compatibility script
sigpkg -Syu
sigpkg -S package-name
sigpkg -Qi package-name
sigpkg -Qm
```

### Automated Compatibility
```bash
# Enable automated compatibility monitoring
systemctl enable sigpkg-pacman-compat.timer

# Configure compatibility schedule
/etc/systemd/system/sigpkg-pacman-compat.timer
```

## 🎯 Best Practices

### Compatibility Practices
- Test compatibility before migration
- Verify package integrity
- Document compatibility procedures
- Monitor compatibility issues
- Maintain compatibility layer

### Compatibility Safety
- Backup before migration
- Test in safe environment
- Understand compatibility limitations
- Monitor system after migration
- Document compatibility decisions

## 🎓 Learning from Arch Linux

### Arch Linux Pacman
- **Compatible**: Compatible with pacman ecosystem
- **Compatible**: Compatible with pacman packages
- **Documented**: Well documented
- **Community**: Community knowledge
- **Transparent**: Transparent compatibility

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide pacman compatibility
- Maintain compatibility
- Document thoroughly
- Leverage community knowledge
- Ensure transparency

## ⚠️ Compatibility Risks

### Compatibility Risks
- Compatibility may break system
- Compatibility may have limitations
- Compatibility may not work
- Compatibility may be incomplete
- Compatibility may be unpredictable

### Risk Mitigation
- Test compatibility thoroughly
- Monitor compatibility issues
- Document compatibility procedures
- Backup before compatibility changes
- Have fallback plan

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [Package Installation](Package-Installation.md) - Package installation guide
- [Arch Compatibility](Arch-Compatibility.md) - Arch compatibility guide

---

**Last Updated:** 2026-10-27
**Generated with [Devin](https://devin.ai)**
