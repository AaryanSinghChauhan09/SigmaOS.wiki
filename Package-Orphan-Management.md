# SigmaOS Package Orphan Management

This document describes SigmaOS's package orphan management, inspired by Arch Linux.

## 🎯 Package Orphan Philosophy

SigmaOS follows a package orphan philosophy, inspired by Arch Linux:
- **Clean**: Keep system clean of orphans
- **Optional**: Orphan removal is optional
- **User-controlled**: User controls orphan removal
- **Safe**: Orphan removal is safe
- **Transparent**: Orphan status is transparent

## 📐 Package Orphans

### What are Orphans
- Packages installed as dependencies
- No longer required by any package
- Safe to remove
- Can be identified by package manager

### Orphan Types
- **Dependency orphans**: Installed as dependencies, no longer needed
- **Explicit orphans**: Explicitly installed but no longer needed
- **Unused orphans**: Installed but not used

## 🔧 Orphan Detection

### Find Orphans
```bash
# Find orphan packages
sigpkg query --orphans

# Find unused packages
sigpkg query --unused

# Find dependency orphans
sigpkg query --deps
```

### Orphan Analysis
```bash
# Analyze orphans
sigpkg analyze --orphans

# Show orphan details
sigpkg info orphan-package

# Show orphan dependencies
sigpkg depends --orphans
```

## 🎨 Orphan Removal

### Remove Orphans
```bash
# Remove orphans
sigpkg remove --orphans

# Remove orphans and dependencies
sigpkg remove --recursive --orphans

# Remove specific orphan
sigpkg remove orphan-package
```

### Safe Removal
```bash
# Preview orphan removal
sigpkg remove --orphans --preview

# Remove with confirmation
sigpkg remove --orphans --confirm

# Remove without confirmation
sigpkg remove --orphans --noconfirm
```

## 📊 Orphan Prevention

### Mark as Explicit
```bash
# Mark package as explicitly installed
sigpkg install --asexplicit package-name

# Mark dependency as explicit
sigpkg install --asexplicit --asdeps package-name

# Change install reason
sigpkg install --asexplicit package-name
```

### Check Install Reason
```bash
# Check install reason
sigpkg query --info package-name

# Show explicitly installed packages
sigpkg query --explicit

# Show dependencies
sigpkg query --deps
```

## 🔧 Orphan Management

### Orphan Monitoring
```bash
# Monitor orphans regularly
sigpkg monitor --orphans

# Enable orphan monitoring
# /etc/sigmaos/sigpkg.conf
OrphanMonitoring=true

# Orphan notification frequency
OrphanNotification=weekly
```

### Orphan Cleanup
```bash
# Schedule orphan cleanup
# Use systemd timer
# /etc/systemd/system/sigpkg-orphan-cleanup.timer

# Run orphan cleanup weekly
sigpkg remove --orphans
```

## 🔄 Orphan and Dependencies

### Dependency Tree
```bash
# Show dependency tree
sigpkg deps --tree package-name

# Show reverse dependencies
sigpkg deps --reverse package-name

# Show required by
sigpkg query --requiredby package-name
```

### Dependency Changes
```bash
# When dependency is removed
# Dependent packages become orphans
# Dependent packages can be removed
# Orphan status changes
```

## 🎯 Best Practices

### Orphan Management
- Regularly check for orphans
- Remove orphans regularly
- Mark important packages as explicit
- Review orphans before removal
- Test after removal

### Orphan Safety
- Preview orphan removal
- Understand what will be removed
- Keep important packages explicit
- Test system after removal
- Have rollback plan

## 🎓 Learning from Arch Linux

### Arch Linux Orphan Management
- **Clean**: Keep system clean
- **Optional**: Orphan removal optional
- **User-controlled**: User controls removal
- **Simple**: Simple commands
- **Documented**: Well documented

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Keep system clean
- Make removal optional
- Give user control
- Keep commands simple
- Document thoroughly

## ⚠️ Orphan Risks

### Removal Risks
- Removing orphans may break functionality
- Removing orphans may remove dependencies
- Removing orphans may cause conflicts
- Removing orphans may require reinstall
- Removing orphans may change behavior

### Risk Mitigation
- Preview orphan removal
- Understand dependencies
- Test after removal
- Keep important packages explicit
- Have rollback plan

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [Dependency Resolution](Dependency-Resolution.md) - Dependency resolution guide
- [Package Cache Management](Package-Cache-Management.md) - Package cache management guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
