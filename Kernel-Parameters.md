# SigmaOS Kernel Parameters

This document describes SigmaOS's kernel parameters, inspired by Arch Linux.

## 🎯 Kernel Parameters Philosophy

SigmaOS follows a kernel parameters philosophy, inspired by Arch Linux:
- **Flexible**: Flexible kernel configuration
- **Documented**: Well-documented parameters
- **User-controlled**: User controls kernel parameters
- **Safe**: Safe parameter defaults
- **Transparent**: Parameter effects are transparent

## 📐 Kernel Parameter Basics

### Viewing Current Parameters
```bash
# View current kernel parameters
cat /proc/cmdline

# View kernel boot parameters
dmesg | grep "Command line"

# View loaded kernel modules
lsmod

# View module parameters
modinfo module-name
```

### Editing Kernel Parameters
```bash
# Edit GRUB configuration
sudo nano /etc/default/grub

# Update GRUB
sudo grub-mkconfig -o /boot/grub/grub.cfg

# Reboot to apply
sudo reboot
```

## 🔧 Common Kernel Parameters

### Performance Parameters
```bash
# Disable CPU frequency scaling
intel_pstate=disable

# Enable performance governor
cpufreq.performance

# Disable C-states
intel_idle.max_cstate=1

# Enable turbo boost
intel_iommu=on
```

### Hardware Parameters
```bash
# Enable ACPI
acpi=on

# Disable ACPI (for troubleshooting)
acpi=off

# Enable IOMMU
intel_iommu=on
amd_iommu=on

# Enable early KMS
video=efifb:nobgrt
```

## 🎨 Display Parameters

### Graphics Parameters
```bash
# Set framebuffer resolution
video=1920x1080

# Enable early KMS
nomodeset (disable for troubleshooting)

# Set video driver
video=vesafb

# Enable framebuffer
video=efifb
```

### NVIDIA Parameters
```bash
# Disable nouveau (for NVIDIA)
modprobe.blacklist=nouveau

# Enable NVIDIA DRM
nvidia-drm.modeset=1

# Set NVIDIA power management
nvidia.NVreg_EnableGpuFirmware=0
```

## 📊 Network Parameters

### Network Parameters
```bash
# Disable IPv6
ipv6.disable=1

# Enable IPv6
ipv6.disable=0

# Set network interface names
net.ifnames=0

# Enable network boot
ip=dhcp
```

### Wireless Parameters
```bash
# Enable wireless
rfkill.unblock=all

# Disable wireless
rfkill.block=all

# Set wireless regulatory domain
cfg80211.ieee80211_regdom=US
```

## 🔧 Storage Parameters

### Filesystem Parameters
```bash
# Enable TRIM
rootflags=discard

# Disable TRIM
rootflags=nodiscard

# Set filesystem options
rootflags=data=ordered

# Enable quota
rootflags=usrquota,grpquota
```

### Storage Parameters
```bash
# Enable AHCI
ahci.enable=1

# Disable AHCI
ahci.enable=0

# Enable NCQ
libata.force=ncq

# Set SATA link speed
libata.force=1.5
```

## 🔄 System Parameters

### System Parameters
```bash
# Set maximum CPUs
maxcpus=4

# Set memory limit
mem=4G

# Enable NUMA
numa=on

# Disable NUMA
numa=off
```

### Boot Parameters
```bash
# Quiet boot
quiet

# Verbose boot
verbose

# Log level
loglevel=3

# Debug mode
debug
```

## 🎯 Best Practices

### Kernel Parameter Configuration
- Document parameter changes
- Test parameters in safe environment
- Understand parameter effects
- Use minimal necessary parameters
- Revert problematic parameters

### Parameter Safety
- Start with default parameters
- Add parameters one at a time
- Test after each change
- Have recovery plan
- Document successful parameters

## 🎓 Learning from Arch Linux

### Arch Linux Kernel Parameters
- **Flexible**: Flexible configuration
- **Documented**: Well documented
- **Community**: Community knowledge
- **Wiki**: Arch Wiki comprehensive
- **Testing**: Thoroughly tested

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide flexible configuration
- Document parameters thoroughly
- Leverage community knowledge
- Test parameters extensively

## ⚠️ Kernel Parameter Risks

### Parameter Risks
- Wrong parameters may prevent boot
- Parameters may cause instability
- Parameters may reduce performance
- Parameters may break hardware
- Parameters may cause data loss

### Risk Mitigation
- Test in safe environment
- Have recovery plan
- Document parameter changes
- Keep default parameters
- Revert problematic parameters

## 🔗 Resources

- [Boot Configuration](Boot-Configuration.md) - Boot configuration guide
- [System Configuration](System-Configuration.md) - System configuration guide
- [Troubleshooting Guide](Troubleshooting-Guide.md) - Troubleshooting guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
