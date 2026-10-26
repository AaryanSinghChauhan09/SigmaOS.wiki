# SigmaOS Boot Configuration

This document describes SigmaOS's boot configuration, inspired by Arch Linux.

## 🎯 Boot Configuration Philosophy

SigmaOS follows a boot configuration philosophy, inspired by Arch Linux:
- **GRUB-based**: Uses GRUB as bootloader
- **Simple**: Simple boot configuration
- **Flexible**: Flexible boot options
- **User-controlled**: User controls boot configuration
- **Recoverable**: Recoverable boot configuration

## 📐 Bootloader

### GRUB Configuration
```bash
# GRUB configuration location
/boot/grub/grub.cfg

# GRUB default configuration
/etc/default/grub

# GRUB scripts
/etc/grub.d/
```

### GRUB Update
```bash
# Update GRUB configuration
grub-mkconfig -o /boot/grub/grub.cfg

# Update GRUB after kernel update
grub-mkconfig -o /boot/grub/grub.cfg

# Update GRUB with custom options
grub-mkconfig -o /boot/grub/grub.cfg -o /boot/efi/EFI/sigmaos/grub.cfg
```

## 🔧 Boot Configuration File

### /etc/default/grub
```bash
# /etc/default/grub
GRUB_DEFAULT=0
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="SigmaOS"
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
GRUB_PRELOAD_MODULES="part_gpt part_msdos"
GRUB_TIMEOUT_STYLE=menu
GRUB_THEME=/boot/grub/themes/sigmaos/theme.txt
```

### Kernel Parameters
```bash
# Add kernel parameters
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash loglevel=3"

# Add custom parameters
GRUB_CMDLINE_LINUX="acpi_osi=Linux"

# Disable splash screen
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3"
```

## 🎨 Boot Entries

### Manual Boot Entries
```bash
# /etc/grub.d/40_custom
menuentry "SigmaOS (Recovery Mode)" {
    set root=(hd0,1)
    linux /boot/vmlinuz-linux root=/dev/sda1 ro single
    initrd /boot/initramfs-linux.img
}
```

### Boot Options
- **Normal boot**: Standard boot
- **Recovery mode**: Single-user mode
- **Safe mode**: Minimal boot
- **Debug mode**: Debug boot
- **Custom mode**: Custom boot options

## 📊 Kernel Parameters

### Common Parameters
```bash
# Log level
loglevel=3

# Quiet boot
quiet

# Splash screen
splash

# ACPI
acpi_osi=Linux

# Video
video=1920x1080

# Network
net.ifnames=0
```

### Advanced Parameters
```bash
# Disable specific module
modprobe.blacklist=module-name

# Enable specific module
module-name.enable=1

# Memory limit
mem=4G

# CPU limit
maxcpus=4
```

## 🔧 Boot Recovery

### GRUB Recovery
```bash
# Enter GRUB rescue mode
# Press c during boot

# List devices
grub> ls

# Set root
grub> set root=(hd0,1)

# Load kernel
grub> linux /boot/vmlinuz-linux root=/dev/sda1 ro

# Load initramfs
grub> initrd /boot/initramfs-linux.img

# Boot
grub> boot
```

### Recovery Mode
```bash
# Boot into recovery mode
# Select "SigmaOS (Recovery Mode)" from GRUB menu

# Or add single to kernel parameters
GRUB_CMDLINE_LINUX_DEFAULT="single"
```

## 🔄 Boot Analysis

### Boot Time Analysis
```bash
# Analyze boot time
systemd-analyze

# Boot time graph
systemd-analyze graph

# Boot time blame
systemd-analyze blame

# Critical chain
systemd-analyze critical-chain
```

### Boot Logs
```bash
# View boot logs
journalctl -b

# View boot errors
journalctl -b -p err

# View boot warnings
journalctl -b -p warn
```

## 🎯 Best Practices

### Boot Configuration
- Keep boot configuration simple
- Document custom boot parameters
- Test boot configuration changes
- Backup boot configuration
- Know recovery procedures

### Boot Security
- Use GRUB password
- Secure boot configuration
- Disable boot from external devices
- Use disk encryption
- Monitor boot logs

## 🎓 Learning from Arch Linux

### Arch Linux Boot Configuration
- **GRUB-based**: Uses GRUB
- **Simple**: Simple configuration
- **Flexible**: Flexible options
- **Documented**: Well documented
- **Recoverable**: Easy recovery

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Use GRUB as bootloader
- Keep configuration simple
- Provide flexible options
- Document thoroughly

## ⚠️ Boot Troubleshooting

### Common Issues
- Boot fails after kernel update
- GRUB not found
- Boot loader not installed
- Kernel panic
- Boot takes too long

### Troubleshooting Steps
1. Check GRUB configuration
2. Check kernel parameters
3. Check boot logs
4. Boot into recovery mode
5. Reinstall GRUB if needed

## 🔗 Resources

- [Installation Guide](Installation-Guide.md) - Installation guide
- [System Configuration](System-Configuration.md) - System configuration guide
- [Filesystem Hierarchy](Filesystem-Hierarchy.md) - Filesystem hierarchy guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
