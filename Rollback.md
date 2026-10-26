# SigmaOS Rollback

This document describes SigmaOS's rollback capabilities, inspired by Arch Linux.

## 🎯 Rollback Philosophy

SigmaOS follows a rollback philosophy, inspired by Arch Linux:
- **Safety**: Rollback provides safety net
- **Simple**: Rollback is simple to perform
- **Flexible**: Rollback can be granular
- **Transparent**: Rollback history is visible
- **User-controlled**: User controls rollback

## 📐 Rollback Types

### Package Rollback
- Rollback specific package to previous version
- Rollback package and dependencies
- Rollback package from cache
- Rollback package from repository
- Rollback package manually

### System Rollback
- Rollback entire system to previous state
- Rollback system snapshot
- Rollback system configuration
- Rollback system packages
- Rollback system manually

### Configuration Rollback
- Rollback configuration files
- Rollback system configuration
- Rollback package configuration
- Rollback user configuration
- Rollback configuration manually

## 🔧 Package Rollback

### Rollback Single Package
```bash
# Rollback package to previous version
sigpkg downgrade package-name

# Rollback to specific version
sigpkg downgrade package-name version

# Rollback from cache
sigpkg downgrade --from-cache package-name

# Rollback from repository
sigpkg downgrade --from-repo package-name
```

### Rollback with Dependencies
```bash
# Rollback package and dependencies
sigpkg downgrade --recursive package-name

# Rollback package and reverse dependencies
sigpkg downgrade --reverse package-name

# Rollback package and all related
sigpkg downgrade --all package-name
```

## 🎨 System Rollback

### System Snapshot Rollback
```bash
# List system snapshots
sigpkg snapshot list

# Rollback to snapshot
sigpkg snapshot rollback snapshot-id

# Create snapshot before rollback
sigpkg snapshot create

# Rollback with backup
sigpkg snapshot rollback --backup snapshot-id
```

### System Package Rollback
```bash
# Rollback all packages
sigpkg rollback --all

# Rollback to date
sigpkg rollback --date 2026-10-20

# Rollback to transaction
sigpkg rollback --transaction transaction-id

# Rollback system state
sigpkg rollback --state state-id
```

## 📊 Rollback History

### Viewing Rollback History
```bash
# View package history
sigpkg history package-name

# View system history
sigpkg history --system

# View transaction history
sigpkg history --transactions

# View rollback history
sigpkg history --rollbacks
```

### Rollback Logging
- All rollbacks are logged
- Rollback logs include details
- Rollback logs are accessible
- Rollback logs are searchable
- Rollback logs are retained

## 🔧 Rollback Configuration

### Rollback Settings
```bash
# Configure rollback in /etc/sigmaos/sigpkg.conf
KeepInstalled = 3
KeepUninstalled = 3

# Configure snapshot retention
SnapshotRetention = 7d

# Configure rollback limits
MaxRollbacks = 10
```

### Rollback Permissions
```bash
# Require sudo for system rollback
sigpkg requires sudo for system rollback

# Configure user rollback permissions
# in /etc/sigmaos/sigpkg.conf
AllowUserRollback = false
```

## 🔄 Rollback and Cache

### Cache for Rollback
- Package cache enables rollback
- Previous versions retained in cache
- Cache retention affects rollback capability
- Cache size affects rollback capability
- Cache cleaning affects rollback capability

### Rollback from Cache
```bash
# Check cache for rollback
sigpkg cache --versions package-name

# Rollback from cache
sigpkg downgrade --from-cache package-name version

# Force cache retention
sigpkg cache --retain package-name
```

## 🎯 Best Practices

### Rollback Best Practices
- Test rollback regularly
- Keep sufficient cache
- Create snapshots before major updates
- Document rollback procedures
- Monitor rollback history

### Rollback Safety
- Always backup before rollback
- Test rollback in safe environment
- Verify rollback success
- Document rollback results
- Report rollback issues

## 🎓 Learning from Arch Linux

### Arch Linux Rollback
- **Package downgrade**: pacman -U for downgrade
- **Cache-based**: Cache enables rollback
- **Manual**: Manual rollback process
- **Flexible**: Flexible rollback options
- **User-controlled**: User controls rollback

### SigmaOS Adaptation
- Adapt Arch Linux rollback
- Implement package downgrade
- Use cache for rollback
- Add system snapshots
- Give user control

## ⚠️ Rollback Limitations

### Rollback Limitations
- Rollback may not always be possible
- Cache size limits rollback
- Repository availability limits rollback
- Configuration changes may not rollback
- System state may not fully rollback

### Rollback Risks
- Rollback may break dependencies
- Rollback may lose data
- Rollback may cause conflicts
- Rollback may not complete
- Rollback may require manual intervention

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [Package Cache Management](Package-Cache-Management.md) - Package cache management guide
- [Rolling Release](Rolling-Release.md) - Rolling release model guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
