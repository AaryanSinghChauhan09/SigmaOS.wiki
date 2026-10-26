# SigmaOS Network Configuration

This document describes SigmaOS's network configuration, inspired by Arch Linux.

## 🎯 Network Configuration Philosophy

SigmaOS follows a network configuration philosophy, inspired by Arch Linux:
- **Simple**: Simple network configuration
- **Flexible**: Flexible network management
- **User-controlled**: User controls network configuration
- **Transparent**: Network configuration is transparent
- **Standard**: Follows network standards

## 📐 Network Configuration Tools

### NetworkManager
```bash
# NetworkManager is the default network manager
# Provides GUI and CLI tools
# Supports multiple connection types
# Manages network interfaces
# Handles network profiles
```

### systemd-networkd
```bash
# Alternative network manager
# Built into systemd
# Simple configuration files
- Suitable for servers
# Lightweight option
```

## 🔧 NetworkManager Configuration

### nmcli Commands
```bash
# List network devices
nmcli device

# List network connections
nmcli connection

# Show connection details
nmcli connection show connection-name

# Connect to network
nmcli connection up connection-name

# Disconnect from network
nmcli connection down connection-name
```

### Network Configuration Files
```bash
# NetworkManager configuration
/etc/NetworkManager/NetworkManager.conf

# Connection profiles
/etc/NetworkManager/system-connections/

# DNS configuration
/etc/resolv.conf
```

## 🎨 Network Configuration Examples

### Wired Connection
```bash
# Configure wired connection
nmcli connection add type ethernet \
  con-name wired-connection \
  ifname eth0 \
  ip4 192.168.1.100/24 \
  gw4 192.168.1.1

# Set DNS
nmcli connection modify wired-connection \
  ipv4.dns "8.8.8.8 8.8.4.4"
```

### Wireless Connection
```bash
# Configure wireless connection
nmcli connection add type wifi \
  con-name wireless-connection \
  ifname wlan0 \
  ssid "WiFi-Name" \
  wifi-sec.key-management wpa-psk \
  wifi-sec.psk "password"

# Connect to wireless
nmcli connection up wireless-connection
```

## 📊 Network Configuration Files

### /etc/sigmaos/network/
```bash
/etc/sigmaos/network/           # SigmaOS network configuration
├── interfaces.conf            # Interface configuration
├── wireless.conf              # Wireless configuration
├── dns.conf                   # DNS configuration
└── firewall.conf              # Firewall configuration
```

### Interface Configuration
```bash
# /etc/sigmaos/network/interfaces.conf
[interface eth0]
type=ethernet
address=192.168.1.100/24
gateway=192.168.1.1
dns=8.8.8.8,8.8.4.4
```

## 🔧 DNS Configuration

### Manual DNS Configuration
```bash
# Edit /etc/resolv.conf
nameserver 8.8.8.8
nameserver 8.8.4.4

# Or use NetworkManager
nmcli connection modify connection-name \
  ipv4.dns "8.8.8.8 8.8.4.4"
```

### DNS Resolution
```bash
# Test DNS resolution
nslookup example.com

# Test DNS resolution with specific server
nslookup example.com 8.8.8.8

# Flush DNS cache
systemd-resolve --flush-caches
```

## 🔄 Network Troubleshooting

### Check Network Status
```bash
# Check interface status
ip link show

# Check IP address
ip addr show

# Check routing table
ip route show

# Check DNS resolution
nslookup example.com
```

### Network Diagnostics
```bash
# Ping test
ping example.com

# Trace route
traceroute example.com

# Check ports
netstat -tuln

# Check network interfaces
ip a
```

## 🎯 Best Practices

### Network Configuration
- Use NetworkManager for flexibility
- Use systemd-networkd for servers
- Document network configuration
- Backup network configuration
- Test network changes

### Network Security
- Use WPA2/WPA3 for wireless
- Use firewalls
- Disable unused services
- Monitor network traffic
- Update network software

## 🎓 Learning from Arch Linux

### Arch Linux Network Configuration
- **NetworkManager**: Default network manager
- **systemd-networkd**: Alternative option
- **Simple**: Simple configuration
- **Flexible**: Flexible options
- **Documented**: Well documented

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Use NetworkManager by default
- Provide systemd-networkd option
- Keep configuration simple
- Document thoroughly

## ⚠️ Network Security

### Security Considerations
- Use encrypted connections
- Use strong passwords
- Disable unused services
- Use firewalls
- Monitor network access

### Security Best Practices
- Use WPA3 for wireless
- Use strong passwords
- Disable remote access when not needed
- Use VPN for remote access
- Monitor network logs

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [Filesystem Hierarchy](Filesystem-Hierarchy.md) - Filesystem hierarchy guide
- [Security](Security.md) - Security features and best practices

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
