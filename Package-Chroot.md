# SigmaOS Package Chroot

This document describes SigmaOS's package chroot procedures, inspired by Arch Linux.

## 🎯 Package Chroot Philosophy

SigmaOS follows a package chroot philosophy, inspired by Arch Linux:
- **Isolated**: Isolated package operations
- **Safe**: Safe chroot environment
- **User-controlled**: User controls chroot
- **Documented**: Well-documented procedures
- **Transparent**: Transparent chroot operations

## 📐 Chroot Basics

### Create Chroot
```bash
# Create chroot directory
mkdir -p /mnt/chroot

# Mount filesystems
mount /dev/sdX1 /mnt/chroot
mount --bind /dev /mnt/chroot/dev
mount --bind /proc /mnt/chroot/proc
mount --bind /sys /mnt/chroot/sys
```

### Enter Chroot
```bash
# Enter chroot
chroot /mnt/chroot /bin/bash

# Enter chroot with environment
chroot /mnt/chroot /usr/bin/env -i HOME=/root TERM=$TERM /bin/bash

# Enter chroot with user
chroot --userspec=user:group /mnt/chroot /bin/bash
```

## 🔧 Package Operations in Chroot

### Install Packages in Chroot
```bash
# Install package in chroot
sigpkg install --root /mnt/chroot package-name

# Install with dependencies
sigpkg install --root /mnt/chroot --deps package-name

# Install from file
sigpkg install --root /mnt/chroot package-file.pkg.tar.zst
```

### Remove Packages in Chroot
```bash
# Remove package in chroot
sigpkg remove --root /mnt/chroot package-name

# Remove with dependencies
sigpkg remove --root /mnt/chroot --deps package-name

# Remove configuration files
sigpkg remove --root /mnt/chroot --config package-name
```

## 🎨 Chroot Configuration

### Configure Chroot
```bash
# Copy resolv.conf
cp /etc/resolv.conf /mnt/chroot/etc/resolv.conf

# Copy hosts file
cp /etc/hosts /mnt/chroot/etc/hosts

# Configure locale
echo "en_US.UTF-8 UTF-8" > /mnt/chroot/etc/locale.gen
chroot /mnt/chroot locale-gen
```

### Chroot Environment
```bash
# Set environment variables
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8

# Set PATH
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# Set home directory
export HOME=/root
```

## 📊 Chroot Maintenance

### Update Chroot
```bash
# Update package database in chroot
sigpkg --root /mnt/chroot update

# Upgrade packages in chroot
sigpkg --root /mnt/chroot upgrade --all

# Clean cache in chroot
sigpkg --root /mnt/chroot cache --clean
```

### Chroot Backup
```bash
# Backup chroot
tar -czf chroot-backup.tar.gz /mnt/chroot

# Backup specific directories
tar -czf chroot-config-backup.tar.gz /mnt/chroot/etc

# Backup using timeshift
timeshift --snapshot --create --comments "Chroot backup"
```

## 🔧 Chroot Exit

### Exit Chroot
```bash
# Exit chroot
exit

# Unmount filesystems
umount /mnt/chroot/dev
umount /mnt/chroot/proc
umount /mnt/chroot/sys
umount /mnt/chroot
```

### Chroot Cleanup
```bash
# Remove chroot directory
rm -rf /mnt/chroot

# Clean temporary files
rm -rf /tmp/chroot-*

# Clean mount points
umount -l /mnt/chroot
```

## 🔄 Chroot Automation

### Chroot Script
```bash
#!/bin/bash
# Chroot script
mount --bind /dev /mnt/chroot/dev
mount --bind /proc /mnt/chroot/proc
mount --bind /sys /mnt/chroot/sys
chroot /mnt/chroot /bin/bash
umount /mnt/chroot/dev
umount /mnt/chroot/proc
umount /mnt/chroot/sys
```

### Automated Chroot
```bash
# Enable automated chroot operations
systemctl enable sigpkg-chroot.timer

# Configure chroot schedule
/etc/systemd/system/sigpkg-chroot.timer
```

## 🎯 Best Practices

### Chroot Practices
- Keep chroot environment minimal
- Test packages in chroot before installation
- Document chroot procedures
- Monitor chroot operations
- Clean chroot after use

### Chroot Safety
- Backup before chroot operations
- Test chroot environment
- Understand chroot limitations
- Monitor chroot performance
- Document chroot decisions

## 🎓 Learning from Arch Linux

### Arch Linux Package Chroot
- **Isolated**: Isolated package operations
- **Safe**: Safe chroot environment
- **Documented**: Well documented
- **Community**: Community knowledge
- **Transparent**: Transparent chroot operations

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide isolated operations
- Maintain safety
- Document thoroughly
- Leverage community knowledge
- Ensure transparency

## ⚠️ Chroot Risks

### Chroot Risks
- Chroot may break system
- Chroot may have limitations
- Chroot may not work
- Chroot may be incomplete
- Chroot may be unpredictable

### Risk Mitigation
- Test chroot environment
- Monitor chroot operations
- Document chroot procedures
- Backup before chroot
- Have fallback plan

## 🔗 Resources

- [Chroot and Recovery](Chroot-and-Recovery.md) - Chroot and recovery guide
- [Package Installation](Package-Installation.md) - Package installation guide
- [System Debugging](System-Debugging.md) - System debugging guide

---

**Last Updated:** 2026-10-27
**Generated with [Devin](https://devin.ai)**
