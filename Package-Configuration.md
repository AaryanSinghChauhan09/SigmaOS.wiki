# SigmaOS Package Configuration

This document describes SigmaOS's package configuration procedures, inspired by Arch Linux.

## 🎯 Package Configuration Philosophy

SigmaOS follows a package configuration philosophy, inspired by Arch Linux:
- **Configurable**: Packages are configurable
- **Flexible**: Flexible configuration options
- **User-controlled**: User controls configuration
- **Documented**: Well-documented procedures
- **Transparent**: Transparent configuration

## 📐 Package Configuration Files

### Configuration File Locations
```bash
# System-wide configuration
/etc/sigpkg/sigpkg.conf

# Repository configuration
/etc/sigpkg/repositories.conf

# Mirror configuration
/etc/sigpkg/mirrors.conf

# Package configuration
/etc/sigpkg/packages.conf
```

### Configuration File Structure
```bash
# Main configuration file
/etc/sigpkg/sigpkg.conf

[options]
HoldPkg     = sigpkg kernel
Architecture = auto
CheckSpace
Color
VerbosePkgLists

# Cache directory
CacheDir = /var/cache/sigpkg/pkg/
CacheDir = /var/cache/sigpkg/pkg/

# Log file
LogFile = /var/log/sigpkg.log
```

## 🔧 Repository Configuration

### Repository Configuration
```bash
# Add repository
[sig-core]
SigLevel = Required DatabaseOptional
Server = https://repo.sigmaos.org/$repo/os/$arch

[sig-extra]
SigLevel = Optional
Server = https://repo.sigmaos.org/$repo/os/$arch
```

### Multiple Repositories
```bash
# Multiple repositories
[sig-core]
SigLevel = Required
Server = https://repo1.sigmaos.org/$repo/os/$arch

[sig-extra]
SigLevel = Optional
Server = https://repo2.sigmaos.org/$repo/os/$arch

[sig-community]
SigLevel = Optional
Server = https://repo3.sigmaos.org/$repo/os/$arch
```

## 🎨 Mirror Configuration

### Mirror Configuration
```bash
# Mirror configuration
/etc/sigpkg/mirrors.conf

Server = https://mirror1.sigmaos.org/$repo/os/$arch
Server = https://mirror2.sigmaos.org/$repo/os/$arch
Server = https://mirror3.sigmaos.org/$repo/os/$arch
```

### Mirror Ranking
```bash
# Rank mirrors
sigpkg-mirrors --rank

# Update mirror list
sigpkg-mirrors --update

# Select mirrors
sigpkg-mirrors --select
```

## 📊 Package Signing Configuration

### GPG Configuration
```bash
# GPG key configuration
/etc/sigpkg/gnupg/gpg.conf

# Trust database
/etc/sigpkg/gnupg/trustdb.gpg

# Public keyring
/etc/sigpkg/gnupg/pubring.gpg
```

### Signature Levels
```bash
# Signature levels
SigLevel = Required           # Require signature
SigLevel = Optional           # Optional signature
SigLevel = Never              # Never check signature
SigLevel = TrustedOnly        # Only trusted signatures
```

## 🔧 Cache Configuration

### Cache Configuration
```bash
# Cache directory
CacheDir = /var/cache/sigpkg/pkg/

# Cache retention
CacheKeepOld = 3

# Cache size limit
CacheSizeLimit = 5G
```

### Cache Management
```bash
# Clean cache
sigpkg cache --clean

# Clean old cache
sigpkg cache --clean-old

# Set cache retention
sigpkg cache --keep-old 5
```

## 🔄 Network Configuration

### Network Configuration
```bash
# Network configuration
/etc/sigpkg/network.conf

# Download timeout
DownloadTimeout = 30

# Parallel downloads
ParallelDownloads = 5

# User agent
UserAgent = sigpkg/1.0
```

### Proxy Configuration
```bash
# Proxy configuration
/etc/sigpkg/proxy.conf

# HTTP proxy
HTTPProxy = http://proxy.example.com:8080

# HTTPS proxy
HTTPSProxy = https://proxy.example.com:8443
```

## 🎯 Best Practices

### Configuration Practices
- Backup configuration files
- Document configuration changes
- Test configuration changes
- Monitor configuration impact
- Keep configuration simple

### Configuration Safety
- Backup before changing
- Test in safe environment
- Understand configuration impact
- Have rollback plan
- Monitor after changes

## 🎓 Learning from Arch Linux

### Arch Linux Package Configuration
- **Configurable**: Packages are configurable
- **Flexible**: Flexible configuration options
- **Documented**: Well documented
- **Community**: Community knowledge
- **Transparent**: Transparent configuration

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide comprehensive configuration
- Maintain flexibility
- Document thoroughly
- Leverage community knowledge
- Ensure transparency

## ⚠️ Configuration Risks

### Configuration Risks
- Configuration may break system
- Configuration may cause conflicts
- Configuration may have security issues
- Configuration may not work
- Configuration may be difficult to revert

### Risk Mitigation
- Backup before changing
- Test configuration changes
- Document configuration
- Monitor configuration impact
- Have rollback plan

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [Repository Management](Repository-Management.md) - Repository management guide
- [Package Signing](Package-Signing.md) - Package signing guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
