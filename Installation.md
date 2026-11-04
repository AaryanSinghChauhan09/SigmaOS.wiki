# SigmaOS Installation Guide

This guide provides detailed instructions for installing SigmaOS.

## 📋 Prerequisites

### Hardware Requirements
- **Processor**: x86_64 (AMD64) or ARM64
- **RAM**: 4GB minimum (8GB recommended)
- **Storage**: 20GB minimum (SSD recommended)
- **Graphics**: Any GPU with VESA or open driver support
- **Network**: Ethernet or Wi-Fi adapter

### Software Requirements
- USB flash drive (8GB minimum for live USB)
- Internet connection for downloading
- Another computer to create the installation media

## 📥 Downloading SigmaOS

### Official Release
```bash
# Download latest ISO
wget https://github.com/AaryanSinghChauhan09/SigmaOS-ISO/releases/latest/download/sigmaos.iso

# Verify download
sha256sum sigmaos.iso
```

### Development Build
```bash
# Clone ISO builder
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-ISO.git
cd SigmaOS-ISO

# Build ISO
cargo build --release
./build-iso.sh
```

## 🔨 Creating Installation Media

### On Linux
```bash
# Identify USB device
lsblk

# Write ISO to USB (replace /dev/sdX with your device)
sudo dd if=sigmaos.iso of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

### On Windows
Use Rufus or balenaEtcher:
1. Download Rufus from https://rufus.ie
2. Select the USB drive
3. Select the SigmaOS ISO
4. Click Start

### On macOS
```bash
# Identify USB device
diskutil list

# Unmount the disk
diskutil unmountDisk /dev/disk2

# Write ISO to USB
sudo dd if=sigmaos.iso of=/dev/disk2 bs=4m
sync
```

## 🚀 Booting from Installation Media

### UEFI Systems
1. Enter BIOS/UEFI setup (usually F2, F12, or Del)
2. Enable UEFI boot
3. Disable Secure Boot (if required)
4. Set boot order to USB first
5. Save and exit

### Legacy BIOS Systems
1. Enter BIOS setup
2. Set boot order to USB first
3. Save and exit

### Boot Options
SigmaOS live USB provides:
- **Try SigmaOS**: Boot into live environment without installing
- **Install SigmaOS**: Launch installer
- **Boot from Hard Disk**: Boot installed OS
- **Memory Test**: Run memory diagnostics
- **Boot Parameters**: Advanced boot options

## 📦 Installation Process

### Step 1: Welcome Screen
- Select language
- Choose keyboard layout
- Click "Install SigmaOS"

### Step 2: Installation Type

#### Automatic Installation
- Erase disk and install SigmaOS (recommended for new users)
- Use LVM for disk management
- Encrypt system (optional but recommended)

#### Manual Installation
- Manually partition disk
- Select mount points
- Configure filesystems
- Set up LVM/RAID

#### Dual Boot
- Install alongside existing OS
- Resize existing partitions
- Configure bootloader

### Step 3: Partitioning

#### Recommended Partition Scheme
```
/boot/efi    512MB   EFI System Partition (for UEFI)
/boot        1GB     ext4
/            20GB+   ext4 or btrfs
/home        Remainder ext4 or btrfs
swap         2-8GB   swap partition or swap file
```

#### Encryption Setup
If you choose full disk encryption:
- Set encryption passphrase
- Save recovery key
- Choose encryption method (LUKS2 recommended)

### Step 4: User Setup
- Enter your name
- Choose username
- Set password
- Set computer name
- Enable auto-login (optional)

### Step 5: Installation
- Review installation summary
- Click "Install"
- Wait for installation to complete
- Remove installation media when prompted
- Reboot

## ⚙️ Post-Installation Configuration

### System Updates
```bash
# Update package lists
sudo apt update

# Upgrade system
sudo apt upgrade

# Install available updates
sudo apt dist-upgrade
```

### Driver Installation
```bash
# Install NVIDIA drivers
sudo apt install nvidia-driver

# Install AMD GPU drivers
sudo apt install mesa-vulkan-drivers

# Install Intel GPU drivers
sudo apt install intel-media-va-driver
```

### Additional Software
```bash
# Install additional software
sudo apt install <package-name>

# Use software manager
sigmaos-software-manager
```

### System Tweaks
```bash
# Enable additional repositories
sudo add-apt-repository <repository>

# Install codecs
sudo apt install ubuntu-restricted-extras

# Install fonts
sudo apt install fonts-noto-cjk fonts-noto-color-emoji
```

## 🔧 Troubleshooting Installation

### Boot Issues

#### System Won't Boot from USB
- Verify USB was written correctly
- Try different USB port
- Disable Secure Boot
- Try Legacy BIOS mode
- Re-create installation media

#### Black Screen After Boot
- Try nomodeset boot parameter
- Update GPU drivers
- Check display connection
- Try different graphics driver

#### Boot Loop
- Check disk for errors
- Verify bootloader installation
- Try recovery mode
- Reinstall bootloader

### Installation Issues

#### Disk Not Detected
- Check disk connection
- Try different disk
- Check BIOS settings
- Ensure disk is not write-protected

#### Partitioning Errors
- Use GPT partition table for UEFI
- Use MBR for Legacy BIOS
- Ensure disk is not mounted
- Close other partition managers

#### Installation Fails
- Check installation logs
- Verify ISO integrity
- Try different installation method
- Check available disk space

### Post-Installation Issues

#### No Network
- Check network connection
- Install network drivers
- Configure network settings
- Check firewall settings

#### Audio Not Working
- Install audio drivers
- Check audio settings
- Ensure audio service is running
- Test with different audio device

#### Graphics Issues
- Install appropriate GPU drivers
- Configure display settings
- Check resolution settings
- Try different compositor

## 🔄 Upgrading from Previous Versions

### Between Minor Versions
```bash
# Update system
sudo apt update
sudo apt upgrade
sudo apt dist-upgrade

# Reboot if kernel was updated
sudo reboot
```

### Between Major Versions
```bash
# Use upgrade tool
sudo apt install sigmaos-upgrade
sudo sigmaos-upgrade

# Follow prompts
# Backup important data before major upgrade
```

## 🗑️ Uninstalling SigmaOS

### Removing from Dual Boot
1. Boot into other OS
2. Remove SigmaOS partitions
3. Update bootloader
4. Resize partitions if needed

### Complete System Removal
1. Boot from live USB
2. Wipe disk
3. Reinstall other OS
4. Remove bootloader entries

## 📚 Additional Resources

- [Getting Started](Getting-Started.md) - Getting started guide
- [Troubleshooting](Troubleshooting.md) - Troubleshooting guide
- [Hardware Compatibility](Hardware-Compatibility.md) - Hardware compatibility list
- [FAQ](FAQ.md) - Frequently asked questions

## 🆘 Getting Help

If you encounter issues:
1. Check [Troubleshooting](Troubleshooting.md)
2. Search [FAQ](FAQ.md)
3. Check GitHub Issues
4. Ask in GitHub Discussions
5. Provide system information when asking for help

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
