# SigmaOS Installation Guide

This guide covers the installation of SigmaOS, inspired by Arch Linux's installation philosophy.

## 🎯 Installation Philosophy

SigmaOS installation follows these principles:
- **KISS**: Keep It Simple, Stupid - Simple and straightforward
- **User control**: User has full control during installation
- **Minimal base**: Install only what you need
- **Transparent**: Clear and understandable process
- **Flexible**: Adapt to different use cases

## 📋 Prerequisites

### Hardware Requirements
- **Architecture**: x86_64 (amd64)
- **RAM**: Minimum 2GB, recommended 4GB+
- **Storage**: Minimum 20GB, recommended 50GB+
- **Network**: Internet connection for package downloads
- **UEFI**: UEFI firmware recommended, BIOS supported

### Software Requirements
- **Bootable USB**: 4GB+ USB drive
- **ISO image**: SigmaOS installation ISO
- **Partitioning tool**: GParted or similar (optional)

## 🚀 Installation Methods

### Method 1: Live ISO Installation
Boot from the SigmaOS ISO and run the interactive installer.

### Method 2: Manual Installation
Boot from the ISO and manually configure the system.

### Method 3: Automated Installation
Use an automated installation script for reproducible setups.

## 📥 Step-by-Step Installation

### Step 1: Download the ISO
```bash
# Download from official repository
wget https://releases.sigmaos.org/sigmaos-latest.iso

# Verify checksum
sha256sum sigmaos-latest.iso
```

### Step 2: Create Bootable USB
```bash
# Using dd (Linux)
dd if=sigmaos-latest.iso of=/dev/sdX bs=4M status=progress sync

# Using Rufus (Windows)
# Use Rufus to write the ISO to USB
```

### Step 3: Boot from USB
1. Insert USB drive
2. Boot computer
3. Select USB drive from boot menu
4. Boot into SigmaOS live environment

### Step 4: Partition the Disk
```bash
# List disks
lsblk

# Partition using fdisk
fdisk /dev/sda

# Example partition scheme:
# /dev/sda1: EFI System Partition (512M)
# /dev/sda2: Boot partition (1G)
# /dev/sda3: Root partition (remaining space)
```

### Step 5: Format Partitions
```bash
# Format EFI partition
mkfs.fat -F32 /dev/sda1

# Format boot partition
mkfs.ext4 /dev/sda2

# Format root partition
mkfs.ext4 /dev/sda3
```

### Step 6: Mount Filesystems
```bash
# Mount root partition
mount /dev/sda3 /mnt

# Create boot directory
mkdir /mnt/boot

# Mount boot partition
mount /dev/sda2 /mnt/boot

# Create EFI directory
mkdir /mnt/boot/efi

# Mount EFI partition
mount /dev/sda1 /mnt/boot/efi
```

### Step 7: Install Base System
```bash
# Install base packages
sigpkg install base base-devel linux linux-firmware

# Install essential tools
sigpkg install vim sudo networkmanager

# Install bootloader
sigpkg install grub efibootmgr
```

### Step 8: Configure the System
```bash
# Generate fstab
genfstab -U /mnt >> /mnt/etc/fstab

# Chroot into the system
chroot /mnt /bin/bash

# Set timezone
ln -sf /usr/share/zoneinfo/UTC /etc/localtime

# Set locale
echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf

# Set hostname
echo "sigmaos-host" > /etc/hostname

# Configure hosts file
echo "127.0.0.1 localhost" >> /etc/hosts
echo "::1 localhost" >> /etc/hosts
echo "127.0.1.1 sigmaos-host.localdomain sigmaos-host" >> /etc/hosts
```

### Step 9: Install and Configure Bootloader
```bash
# Install GRUB
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=SigmaOS

# Generate GRUB config
grub-mkconfig -o /boot/grub/grub.cfg
```

### Step 10: Configure Network
```bash
# Enable NetworkManager
systemctl enable NetworkManager

# Configure network (optional)
# Edit /etc/sigmaos/network.conf
```

### Step 11: Set Root Password
```bash
# Set root password
passwd
```

### Step 12: Create User Account
```bash
# Create user
useradd -m -G wheel -s /bin/bash sigmaosuser

# Set user password
passwd sigmaosuser

# Configure sudo
echo "%wheel ALL=(ALL) ALL" >> /etc/sudoers
```

### Step 13: Install Desktop Environment (Optional)
```bash
# Install desktop environment
sigpkg install sigmaos-desktop-environment

# Enable display manager
systemctl enable sigmaos-display-manager
```

### Step 14: Finish Installation
```bash
# Exit chroot
exit

# Unmount filesystems
umount -R /mnt

# Reboot
reboot
```

## 🔧 Post-Installation

### System Update
```bash
# Update system
sigpkg update
```

### Install Additional Software
```bash
# Install common packages
sigpkg install git htop curl wget

# Install development tools
sigpkg install rust cargo python nodejs
```

### Configure System
```bash
# Edit system configuration
vim /etc/sigmaos/sigmaos.conf

# Apply configuration
sigmaos-config apply
```

## 🌐 Network Configuration

### Wired Network
```bash
# Enable DHCP
systemctl enable dhcpcd

# Or use NetworkManager
systemctl enable NetworkManager
```

### Wireless Network
```bash
# Install wireless tools
sigpkg install wireless_tools wpa_supplicant

# Connect to network
wifi-menu
```

## 🔐 Security Configuration

### Enable Firewall
```bash
# Install firewall
sigpkg install sigmaos-firewall

# Enable firewall
systemctl enable sigmaos-firewall
```

### Configure Authentication
```bash
# Edit authentication settings
vim /etc/sigmaos/security.conf
```

## 📊 Custom Installation

### Minimal Installation
Install only the base system without desktop environment.

### Desktop Installation
Install base system with desktop environment.

### Server Installation
Install base system with server packages.

### Development Installation
Install base system with development tools.

## 🔄 Reinstallation

### Backup Data
```bash
# Backup important data
tar -czf backup.tar.gz /home/
```

### Reinstall System
Follow the installation steps again, preserving data partitions.

## 🐛 Troubleshooting

### Boot Issues
- Check GRUB configuration
- Verify kernel parameters
- Check filesystem integrity

### Network Issues
- Verify network interface
- Check NetworkManager status
- Test network connectivity

### Package Issues
- Update package database
- Clear package cache
- Verify repository configuration

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [Package Management](Package-Management.md) - Package management guide
- [Hardware Compatibility](Hardware-Compatibility.md) - Hardware compatibility list

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
