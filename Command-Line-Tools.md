# SigmaOS Command Line Tools

This document describes SigmaOS's command line tools, inspired by Arch Linux.

## 🎯 Command Line Philosophy

SigmaOS follows a command line philosophy, inspired by Arch Linux:
- **Powerful**: Powerful command line tools
- **Simple**: Simple and intuitive commands
- **Composable**: Commands can be composed
- **Documented**: Well-documented tools
- **Standard**: Follows POSIX standards

## 📐 Package Management CLI

### sigpkg Commands
```bash
# Update package databases
sigpkg update

# Upgrade packages
sigpkg upgrade

# Install package
sigpkg install package-name

# Remove package
sigpkg remove package-name

# Search packages
sigpkg search keyword

# Query package information
sigpkg info package-name

# List installed packages
sigpkg list
```

### Advanced sigpkg
```bash
# Install from SigmaUR
sigpkg -A package-name

# Remove package and dependencies
sigpkg remove --recursive package-name

# Remove orphans
sigpkg remove --orphans

# Clear package cache
sigpkg cache --clean
```

## 🔧 System Configuration CLI

### sigmaos-config
```bash
# Show system configuration
sigmaos-config show

# Set configuration value
sigmaos-config set key value

# Get configuration value
sigmaos-config get key

# Reset configuration
sigmaos-config reset key
```

### sigmaos-service
```bash
# List services
sigmaos-service list

# Start service
sigmaos-service start service-name

# Stop service
sigmaos-service stop service-name

# Enable service
sigmaos-service enable service-name

# Disable service
sigmaos-service disable service-name
```

## 🎨 Network CLI

### sigmaos-network
```bash
# Show network status
sigmaos-network status

# Show connections
sigmaos-network connections

# Configure network
sigmaos-network configure

# Test network
sigmaos-network test
```

### sigmaos-wifi
```bash
# List WiFi networks
sigmaos-wifi list

# Connect to WiFi
sigmaos-wifi connect SSID

# Disconnect from WiFi
sigmaos-wifi disconnect

# Show WiFi status
sigmaos-wifi status
```

## 📊 User Management CLI

### sigmaos-user
```bash
# Add user
sigmaos-user add username

# Remove user
sigmaos-user remove username

# Modify user
sigmaos-user modify username

# List users
sigmaos-user list

# Show user info
sigmaos-user info username
```

### sigmaos-group
```bash
# Add group
sigmaos-group add groupname

# Remove group
sigmaos-group remove groupname

# Add user to group
sigmaos-group add-user username groupname

# Remove user from group
sigmaos-group remove-user username groupname
```

## 🔧 Security CLI

### sigmaos-security
```bash
# Show security status
sigmaos-security status

# Enable firewall
sigmaos-security firewall enable

# Disable firewall
sigmaos-security firewall disable

# Show firewall rules
sigmaos-security firewall rules

# Add firewall rule
sigmaos-security firewall add rule
```

### sigmaos-ssh
```bash
# Generate SSH key
sigmaos-ssh keygen

# Copy SSH key
sigmaos-ssh copy-id user@host

# Show SSH keys
sigmaos-ssh keys

# Test SSH connection
sigmaos-ssh test user@host
```

## 🔄 Backup CLI

### sigmaos-backup
```bash
# Create backup
sigmaos-backup create

# Restore backup
sigmaos-backup restore backup-id

# List backups
sigmaos-backup list

# Delete backup
sigmaos-backup delete backup-id

# Schedule backup
sigmaos-backup schedule
```

## 🎯 Best Practices

### Command Line Usage
- Use tab completion
- Read command help
- Use manual pages
- Test commands in safe environment
- Document custom commands

### Scripting
- Use scripts for automation
- Make scripts executable
- Add shebang line
- Use error handling
- Document scripts

## 🎓 Learning from Arch Linux

### Arch Linux CLI
- **Powerful**: Powerful tools
- **Simple**: Simple commands
- **Composable**: Composable tools
- **Documented**: Well documented
- **Standard**: POSIX compliant

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide powerful tools
- Keep commands simple
- Make tools composable
- Document thoroughly

## ⚠️ CLI Troubleshooting

### Common Issues
- Command not found
- Permission denied
- Invalid arguments
- Command fails
- Unexpected behavior

### Troubleshooting Steps
1. Check command syntax
2. Check command help
3. Check manual pages
4. Check permissions
5. Check logs

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [System Configuration](System-Configuration.md) - System configuration guide
- [Network Configuration](Network-Configuration.md) - Network configuration guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
