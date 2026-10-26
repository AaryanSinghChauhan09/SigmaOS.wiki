# SigmaOS Filesystem Hierarchy

This document describes SigmaOS's filesystem hierarchy, inspired by Arch Linux and the Filesystem Hierarchy Standard (FHS).

## 🎯 Filesystem Hierarchy Philosophy

SigmaOS follows a filesystem hierarchy philosophy, inspired by Arch Linux:
- **Standard**: Follows Filesystem Hierarchy Standard (FHS)
- **Simple**: Simple and understandable hierarchy
- **Minimal**: Minimal directory structure
- **Organized**: Clear organization of files
- **Compatible**: Compatible with other Linux distributions

## 📐 Root Directory Structure

### Essential Directories
```bash
/                      # Root directory
├── bin/               # User binaries
├── boot/              # Boot loader files
├── dev/               # Device files
├── etc/               # Configuration files
├── home/              # User home directories
├── lib/               # Shared libraries
├── media/             # Mount point for removable media
├── mnt/               # Mount point for temporary filesystems
├── opt/               # Optional application packages
├── proc/              # Process information
├── root/              # Root user home directory
├── run/               # Runtime data
├── sbin/              # System binaries
├── srv/               # Service data
├── sys/               # Kernel information
├── tmp/               # Temporary files
├── usr/               # User utilities and applications
└── var/               # Variable data
```

## 🔧 Configuration Directory

### /etc/sigmaos/ Structure
```bash
/etc/sigmaos/           # SigmaOS configuration
├── sigmaos.conf        # Main configuration file
├── sigpkg.conf         # Package manager configuration
├── network/            # Network configuration
├── security/           # Security configuration
├── boot/               # Boot configuration
├── desktop/            # Desktop configuration
└── system/             # System configuration
```

### Configuration Files
- **sigmaos.conf**: Main system configuration
- **sigpkg.conf**: Package manager configuration
- **hostname**: System hostname
- **hosts**: Hostname resolution
- **resolv.conf**: DNS configuration
- **fstab**: Filesystem table

## 🎨 User Directory Structure

### /home/user/ Structure
```bash
/home/user/            # User home directory
├── .config/           # User configuration
├── .local/            # User local data
├── Documents/         # User documents
├── Downloads/         # User downloads
├── Pictures/          # User pictures
├── Music/             # User music
├── Videos/            # User videos
└── .cache/            # User cache
```

### User Configuration
- **.config/sigmaos/**: SigmaOS user configuration
- **.config/sigpkg/**: Package manager user configuration
- **.bashrc**: Bash configuration
- **.profile**: User profile
- **.Xresources**: X resources

## 📊 Package Directory Structure

### /usr/ Structure
```bash
/usr/                  # User utilities
├── bin/               # User binaries
├── lib/               # User libraries
├── share/             # Shared data
│   ├── doc/          # Documentation
│   ├── man/          # Manual pages
│   └── locale/       # Locale data
├── include/           # Header files
└── local/             # Local data
```

### Package Installation
- **/usr/bin/**: Package binaries
- **/usr/lib/**: Package libraries
- **/usr/share/**: Package shared data
- **/etc/**: Package configuration
- **/var/**: Package variable data

## 🔧 System Data Directory

### /var/ Structure
```bash
/var/                  # Variable data
├── cache/             # Package cache
├── lib/               # Variable state information
├── log/               # Log files
├── spool/             # Spool files
├── tmp/               # Temporary files
└── www/               # Web data
```

### Package Cache
- **/var/cache/sigpkg/**: Package cache
- **/var/cache/sigpkg/pkg/**: Package files
- **/var/cache/sigpkg/db/**: Database cache

## 🔄 Runtime Directory

### /run/ Structure
```bash
/run/                  # Runtime data
├── sigpkg/            # Package manager runtime
├── systemd/           # Systemd runtime
└── user/              # User runtime
```

### Runtime Files
- **/run/sigpkg/**: Package manager runtime files
- **/run/sigpkg/pid**: Package manager PID
- **/run/sigpkg/lock**: Package manager lock

## 🎯 Best Practices

### Filesystem Organization
- Follow FHS standards
- Keep hierarchy simple
- Use standard locations
- Document custom locations
- Maintain compatibility

### Configuration Management
- Use /etc for system configuration
- Use /etc/sigmaos for SigmaOS configuration
- Use .config for user configuration
- Document configuration changes
- Backup configuration files

## 🎓 Learning from Arch Linux

### Arch Linux Filesystem
- **FHS compliant**: Follows FHS
- **Simple**: Simple hierarchy
- **Minimal**: Minimal structure
- **Organized**: Clear organization
- **Standard**: Standard locations

### SigmaOS Adaptation
- Adapt Arch Linux hierarchy
- Follow FHS standards
- Keep hierarchy simple
- Use standard locations
- Maintain compatibility

## ⚠️ Filesystem Security

### Security Considerations
- Secure sensitive directories
- Set appropriate permissions
- Use proper ownership
- Monitor filesystem changes
- Protect configuration files

### Security Best Practices
- Use 755 for directories
- Use 644 for files
- Use 700 for sensitive directories
- Use 600 for sensitive files
- Monitor access logs

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [Installation Guide](Installation-Guide.md) - Installation guide
- [Package Management](Package-Management.md) - Package management guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
