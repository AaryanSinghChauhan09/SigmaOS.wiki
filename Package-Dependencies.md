# SigmaOS Package Dependencies

This document describes SigmaOS's package dependency procedures, inspired by Arch Linux.

## 🎯 Package Dependency Philosophy

SigmaOS follows a package dependency philosophy, inspired by Arch Linux:
- **Explicit**: Explicit dependency declaration
- **Resolvable**: Resolvable dependency tree
- **Minimal**: Minimal dependency footprint
- **User-controlled**: User controls dependencies
- **Documented**: Well-documented procedures

## 📐 Dependency Types

### Runtime Dependencies
```bash
# Runtime dependencies
depends=('dependency1' 'dependency2')

# Versioned dependencies
depends=('dependency1>=1.0.0' 'dependency2<2.0.0')

# Optional dependencies
optdepends=('optional1: description' 'optional2: description')
```

### Build Dependencies
```bash
# Build dependencies
makedepends=('gcc' 'make' 'rust')

# Check dependencies
checkdepends=('pytest' 'shellcheck')

# Source dependencies
source=("package-${pkgver}.tar.gz")
```

## 🔧 Dependency Resolution

### Resolve Dependencies
```bash
# Resolve dependencies
sigpkg resolve package-name

# Resolve with conflicts
sigpkg resolve --conflicts package-name

# Resolve recursively
sigpkg resolve --recursive package-name
```

### Dependency Tree
```bash
# Show dependency tree
sigpkg query --tree package-name

# Show reverse dependencies
sigpkg query --requiredby package-name

# Show circular dependencies
sigpkg query --circular package-name
```

## 🎨 Dependency Conflicts

### Conflict Resolution
```bash
# Check for conflicts
sigpkg check --conflicts package-name

# Resolve conflicts
sigpkg resolve --conflicts

# Force installation
sigpkg install --force package-name
```

### Conflicting Packages
```bash
# Conflicting packages
conflicts=('conflicting-package')

# Replaces packages
replaces=('old-package')

# Provides virtual packages
provides=('virtual-package')
```

## 📊 Dependency Analysis

### Analyze Dependencies
```bash
# Analyze dependencies
sigpkg analyze --deps package-name

# Analyze reverse dependencies
sigpkg analyze --rdeps package-name

# Analyze dependency size
sigpkg analyze --size package-name
```

### Dependency Statistics
```bash
# Count dependencies
sigpkg query --deps package-name | wc -l

# Calculate dependency size
sigpkg query --deps --size package-name

# Calculate dependency download size
sigpkg query --deps --download-size package-name
```

## 🔧 Dependency Management

### Install Dependencies
```bash
# Install with dependencies
sigpkg install package-name

# Install dependencies only
sigpkg install --deps-only package-name

# Install optional dependencies
sigpkg install --optdeps package-name
```

### Remove Dependencies
```bash
# Remove with dependencies
sigpkg remove package-name

# Remove dependencies only
sigpkg remove --deps-only package-name

# Remove unused dependencies
sigpkg remove --orphans
```

## 🔄 Dependency Automation

### Dependency Script
```bash
#!/bin/bash
# Dependency script
sigpkg resolve package-name
sigpkg install package-name
sigpkg check --conflicts package-name
```

### Automated Dependency Management
```bash
# Enable automated dependency monitoring
systemctl enable sigpkg-dep-monitor.timer

# Configure dependency schedule
/etc/systemd/system/sigpkg-dep-monitor.timer
```

## 🎯 Best Practices

### Dependency Practices
- Declare dependencies explicitly
- Use minimal dependencies
- Document optional dependencies
- Resolve conflicts early
- Monitor dependency changes

### Dependency Safety
- Test dependency changes
- Understand dependency impact
- Backup before changes
- Monitor after changes
- Document dependency decisions

## 🎓 Learning from Arch Linux

### Arch Linux Package Dependencies
- **Explicit**: Explicit dependency declaration
- **Resolvable**: Resolvable dependency tree
- **Minimal**: Minimal dependency footprint
- **Documented**: Well documented
- **Community**: Community knowledge

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide explicit dependencies
- Maintain resolvability
- Minimize footprint
- Document thoroughly
- Leverage community knowledge

## ⚠️ Dependency Risks

### Dependency Risks
- Dependencies may conflict
- Dependencies may be unavailable
- Dependencies may have security issues
- Dependencies may be outdated
- Dependencies may be circular

### Risk Mitigation
- Test dependency changes
- Monitor dependency availability
- Update dependencies regularly
- Resolve conflicts early
- Document dependency decisions

## 🔗 Resources

- [Dependency Resolution](Dependency-Resolution.md) - Dependency resolution guide
- [Package Management](Package-Management.md) - Package management guide
- [Package Metadata](Package-Metadata.md) - Package metadata guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
