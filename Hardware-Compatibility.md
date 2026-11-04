# SigmaOS Hardware Compatibility

This document lists hardware that is compatible with SigmaOS.

## 💻 Desktop Computers

### Minimum Requirements
- **CPU**: x86_64 (AMD64) or ARM64 processor
- **RAM**: 4GB minimum (8GB recommended)
- **Storage**: 20GB minimum (SSD recommended)
- **Graphics**: VESA-compatible or GPU with open driver
- **Network**: Ethernet or Wi-Fi adapter

### Recommended Requirements
- **CPU**: Modern multi-core processor (Intel Core i5/i7, AMD Ryzen 5/7)
- **RAM**: 8GB minimum (16GB recommended)
- **Storage**: 256GB SSD or larger
- **Graphics**: Dedicated GPU with 2GB+ VRAM
- **Network**: Gigabit Ethernet or Wi-Fi 5/6

### Tested Desktop Hardware

#### Intel Systems
- Intel Core i3/i5/i7/i9 (6th gen and later)
- Intel UHD Graphics, Iris Xe, Arc GPUs
- Intel NUC systems
- Intel Compute Stick

#### AMD Systems
- AMD Ryzen 3/5/7/9 (Zen 2 and later)
- AMD Radeon RX series GPUs
- AMD A-series APUs
- AMD Threadripper

#### Custom Builds
- Custom builds with compatible components
- Motherboards with UEFI support
- Systems with Secure Boot support

## 🖥️ Laptops

### Intel-Based Laptops
- Dell XPS series
- Lenovo ThinkPad series
- HP EliteBook series
- ASUS ZenBook series
- Microsoft Surface devices

#### Known Issues
- Some devices may require proprietary drivers
- Touchscreen support may vary
- Power management may need tuning
- Suspend/Resume may have issues on some models

### AMD-Based Laptops
- Dell G series
- Lenovo Legion series
- HP Omen series
- ASUS ROG series
- Framework laptops

#### Known Issues
- GPU switching may require configuration
- Fan control may need tuning
- Some devices may need firmware updates

### ARM-Based Laptops
- Raspberry Pi 4/5
- Apple Silicon (M1/M2/M3) - Experimental
- Rockchip devices
- Snapdragon ARM laptops

#### Known Issues
- Limited software compatibility
- May require ARM-specific builds
- Performance varies by device

## 🖥️ All-in-One Computers

### Tested Systems
- Dell Inspiron All-in-One
- HP Pavilion All-in-One
- Lenovo IdeaCentre All-in-One
- Apple iMac (with Boot Camp)

### Notes
- Touchscreen support varies
- Built-in peripherals generally work
- May require driver installation

## 🎮 Gaming Consoles

### Unsupported
- PlayStation
- Xbox
- Nintendo Switch

SigmaOS is not designed for gaming consoles.

## 📱 Mobile Devices

### Phones and Tablets
SigmaOS is not designed for mobile devices. Consider:
- Ubuntu Touch
- PostmarketOS
- LineageOS

## 🔧 Servers

### Server Hardware
- Dell PowerEdge
- HP ProLiant
- Lenovo ThinkServer
- Supermicro servers
- Custom server builds

### Server-Specific Features
- RAID controller support
- IPMI support
- ECC memory support
- Multiple network interfaces
- Hot-swappable drives

## 🎨 Graphics Cards

### NVIDIA
- GeForce GTX 10 series and later
- GeForce RTX 20/30/40 series
- Quadro series
- Tesla series (compute only)

#### Driver Status
- Open drivers (nouveau): Basic support
- Proprietary drivers: Full support
- CUDA support: With proprietary drivers

### AMD
- Radeon RX 400 series and later
- Radeon RX 5000/6000/7000 series
- Radeon VII
- FirePro series

#### Driver Status
- Open drivers (AMDGPU): Full support
- Vulkan support: Available
- ROCm: Available for compute

### Intel
- Intel HD Graphics (4th gen and later)
- Intel UHD Graphics
- Intel Iris Xe
- Intel Arc GPUs

#### Driver Status
- Open drivers: Full support
- Vulkan support: Available on modern GPUs
- Video encoding/decoding: Supported

### Other
- VIA/S3: Limited support
- Matrox: Limited support
- Older GPUs: May not be supported

## 🔊 Audio Hardware

### Audio Controllers
- Intel HD Audio
- Realtek ALC series
- VIA audio
- Creative Sound Blaster

### Status
- Most onboard audio works
- USB audio devices supported
- Professional audio interfaces: Varies
- MIDI devices: Supported

## 🌐 Network Hardware

### Ethernet
- Intel I2xx/I219/IXXV series
- Realtek RTL8111/8168/8125
- Broadcom NetXtreme
- Killer E-series

### Wi-Fi
- Intel Wi-Fi 6/6E/7 (AX200/AX210/AX411)
- Realtek RTL8822/8852
- Broadcom (may require firmware)
- Atheros (mostly supported)

### Known Issues
- Some Broadcom chips require proprietary firmware
- Some Wi-Fi 6E/7 features may not be fully supported
- Bluetooth support varies by device

## 💾 Storage

### SSDs
- SATA SSDs (all major brands)
- NVMe SSDs (PCIe 3.0/4.0/5.0)
- M.2 SSDs
- U.2 SSDs

### HDDs
- 3.5" HDDs
- 2.5" HDDs
- SAS drives (with controller)

### Storage Controllers
- Intel RST
- AMD RAID
- RAID controllers (LSI, Adaptec)
- NVMe controllers

### Notes
- Most storage devices supported
- Hardware RAID may require drivers
- NVMe SSDs supported natively

## 🖱️ Input Devices

### Keyboards
- USB keyboards (all)
- PS/2 keyboards (legacy)
- Bluetooth keyboards
- Wireless keyboards

### Mice
- USB mice (all)
- Bluetooth mice
- Wireless mice
- Gaming mice (basic functionality)

### Trackpads
- Synaptics trackpads
- ELAN trackpads
- Apple trackpads (limited gesture support)

### Other Input
- Graphics tablets (Wacom, Huion)
- Game controllers (Xbox, PlayStation, generic)
- Webcams (USB)
- Microphones (USB, analog)

## 📷 Cameras and Imaging

### Webcams
- USB webcams (most supported)
- Integrated laptop webcams
- IP cameras (via software)

### Scanners
- USB scanners (via SANE)
- Network scanners
- All-in-one printer/scanners

## 🖨️ Printers

### Supported Printer Types
- Inkjet printers
- Laser printers
- All-in-one printers
- Network printers
- Wireless printers

### Printer Drivers
- Most modern printers supported via CUPS
- HP printers (via HPLIP)
- Canon printers (via drivers)
- Epson printers (via drivers)
- Brother printers (via drivers)

### Notes
- Check printer compatibility before purchase
- Some features may not be available
- Scanner support varies

## 🔌 Peripherals

### USB Devices
- USB 2.0/3.0/3.1/3.2/4.0 devices
- USB hubs
- USB card readers
- USB adapters

### Thunderbolt
- Thunderbolt 3/4
- eGPU support (experimental)
- External drives

### Other
- SD card readers
- ExpressCard devices
- PCIe expansion cards

## 🚫 Incompatible Hardware

### Generally Incompatible
- Very old hardware (pre-2010)
- Hardware without open drivers
- Proprietary systems (consoles, some appliances)
- Hardware requiring Windows-only drivers

### May Work with Effort
- Some older GPUs
- Some Wi-Fi chips
- Some specialized hardware
- Some proprietary devices

## 📋 Before Purchasing

### Checklists
- [ ] Verify CPU architecture (x86_64 or ARM64)
- [ ] Check GPU compatibility
- [ ] Verify Wi-Fi support
- [ ] Check audio support
- [ ] Verify storage compatibility
- [ ] Check BIOS/UEFI support
- [ ] Verify Secure Boot compatibility

### Resources
- Check GitHub Issues for similar hardware
- Search community forums
- Check Linux hardware compatibility databases
- Ask in GitHub Discussions

## 🔄 Reporting Compatibility

### How to Report
If you have hardware that works or doesn't work:
1. Create GitHub Issue
2. Include hardware details
3. Describe what works/doesn't work
4. Include diagnostic information
5. Attach logs if applicable

### Diagnostic Information
```bash
# System information
sudo inxi -Fazy

# Hardware details
sudo lshw

# PCI devices
lspci -vv

# USB devices
lsusb -v

# Audio devices
aplay -l

# Network devices
ip link show
```

## 🔗 Resources

- [Installation](Installation.md) - Installation guide
- [Troubleshooting](Troubleshooting.md) - Troubleshooting guide
- [FAQ](FAQ.md) - Frequently asked questions

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
