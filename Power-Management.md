# SigmaOS Power Management

This document describes SigmaOS's power management, inspired by Arch Linux.

## 🎯 Power Management Philosophy

SigmaOS follows a power management philosophy, inspired by Arch Linux:
- **Efficient**: Efficient power usage
- **Configurable**: Configurable power settings
- **User-controlled**: User controls power management
- **Balanced**: Balanced performance and power
- **Transparent**: Power usage is transparent

## 📐 CPU Power Management

### CPU Frequency Scaling
```bash
# View CPU frequency
cpupower frequency-info

# Set performance governor
cpupower frequency-set -g performance

# Set powersave governor
cpupower frequency-set -g powersave

# Set conservative governor
cpupower frequency-set -g conservative
```

### CPU Governors
```bash
# performance: Maximum performance
# powersave: Maximum power saving
# conservative: Dynamic adjustment
# ondemand: Dynamic adjustment
# schedutil: Scheduler-based
```

## 🔧 Display Power Management

### Display Power
```bash
# Enable display power management
xset dpms force on

# Disable display power management
xset -dpms

# Set display timeout
xset dpms 600 1200 1800

# Turn off display
xset dpms force off
```

### Backlight Control
```bash
# View backlight level
xbacklight -get

# Set backlight level
xbacklight -set 50

# Increase backlight
xbacklight -inc 10

# Decrease backlight
xbacklight -dec 10
```

## 🎨 System Power Management

### System Sleep
```bash
# Suspend to RAM
systemctl suspend

# Hibernate to disk
systemctl hibernate

# Hybrid sleep
systemctl hybrid-sleep

# Suspend then hibernate
systemctl suspend-then-hibernate
```

### Power Off
```bash
# Power off system
systemctl poweroff

# Reboot system
systemctl reboot

# Halt system
systemctl halt
```

## 📊 Battery Management

### Battery Information
```bash
# View battery status
upower -i /org/freedesktop/UPower/devices/battery_BAT0

# View battery percentage
acpi -b

# View battery details
cat /proc/acpi/battery/BAT0/info

# View battery capacity
cat /sys/class/power_supply/BAT0/capacity
```

### Battery Optimization
```bash
# Enable battery saving
tlp start

# Disable battery saving
tlp stop

# View battery statistics
tlp-stat -b

# Configure battery settings
/etc/tlp.conf
```

## 🔧 Laptop Power Tools

### TLP
```bash
# Install TLP
sigpkg install tlp

# Enable TLP
systemctl enable tlp
systemctl start tlp

# View TLP status
tlp-stat

# Configure TLP
/etc/tlp.conf
```

### PowerTOP
```bash
# Install PowerTOP
sigpkg install powertop

# Run PowerTOP
sudo powertop

# Calibrate PowerTOP
sudo powertop --calibrate

# View power usage
sudo powertop --html
```

## 🔄 Power Profiles

### Power Profiles
```bash
# View power profiles
powerprofilesctl list

# Set power profile
powerprofilesctl set power-saver

# Set performance profile
powerprofilesctl set performance

# Set balanced profile
powerprofilesctl set balanced
```

### Custom Profiles
```bash
# Create custom profile
/etc/power-profiles-daemon/profiles/

# Configure profile settings
# Set CPU governor
# Set device power settings
# Set display power settings
```

## 🎯 Best Practices

### Power Management
- Use appropriate power profile
- Enable power saving on battery
- Monitor battery health
- Calibrate battery regularly
- Use efficient applications

### Power Optimization
- Use power-saving governor
- Disable unused devices
- Reduce display brightness
- Close unused applications
- Use SSD instead of HDD

## 🎓 Learning from Arch Linux

### Arch Linux Power Management
- **Efficient**: Efficient power usage
- **Configurable**: Configurable settings
- **Documented**: Well documented
- **Community**: Community tools
- **Flexible**: Flexible options

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide efficient power management
- Make settings configurable
- Document thoroughly
- Provide flexible options

## ⚠️ Power Management Risks

### Power Risks
- Power settings may affect performance
- Hibernate may fail
- Suspend may not work
- Battery calibration may be inaccurate
- Power profiles may conflict

### Risk Mitigation
- Test power settings
- Monitor battery health
- Have recovery plan
- Document working settings
- Test suspend/hibernate

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [System Monitoring](System-Monitoring.md) - System monitoring guide
- [Troubleshooting Guide](Troubleshooting-Guide.md) - Troubleshooting guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
