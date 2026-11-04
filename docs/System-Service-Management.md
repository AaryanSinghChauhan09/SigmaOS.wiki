# SigmaOS System Service Management

This document describes SigmaOS's system service management, inspired by Arch Linux.

## 🎯 Service Management Philosophy

SigmaOS follows a service management philosophy, inspired by Arch Linux:
- **Systemd-based**: Uses systemd for service management
- **Standard**: Follows systemd standards
- **Simple**: Simple service management
- **User-controlled**: User controls services
- **Compatible**: Compatible with systemd ecosystem

## 📐 Service Management Basics

### systemd Commands
```bash
# List all services
systemctl list-units --type=service

# List running services
systemctl list-units --type=service --state=running

# List failed services
systemctl list-units --type=service --state=failed
```

### Service Status
```bash
# Check service status
systemctl status service-name

# Check if service is enabled
systemctl is-enabled service-name

# Check if service is active
systemctl is-active service-name
```

## 🔧 Service Control

### Starting Services
```bash
# Start service
systemctl start service-name

# Start service immediately
systemctl start --now service-name

# Start multiple services
systemctl start service1 service2
```

### Stopping Services
```bash
# Stop service
systemctl stop service-name

# Stop service immediately
systemctl stop --now service-name

# Stop multiple services
systemctl stop service1 service2
```

### Restarting Services
```bash
# Restart service
systemctl restart service-name

# Reload service (if supported)
systemctl reload service-name

# Reload or restart
systemctl reload-or-restart service-name
```

## 🎨 Service Enablement

### Enabling Services
```bash
# Enable service (start on boot)
systemctl enable service-name

# Enable and start service
systemctl enable --now service-name

# Enable multiple services
systemctl enable service1 service2
```

### Disabling Services
```bash
# Disable service (don't start on boot)
systemctl disable service-name

# Disable and stop service
systemctl disable --now service-name

# Disable multiple services
systemctl disable service1 service2
```

## 📊 Service Configuration

### Service Files
```bash
# Service file location
/etc/systemd/system/service-name.service

# User service location
~/.config/systemd/user/service-name.service

# Override service configuration
/etc/systemd/system/service-name.service.d/override.conf
```

### Service File Format
```ini
[Unit]
Description=Service Description
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/service-binary
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## 🔧 Service Logs

### Viewing Logs
```bash
# View service logs
journalctl -u service-name

# View recent logs
journalctl -u service-name -n 100

# Follow logs in real-time
journalctl -u service-name -f

# View logs since boot
journalctl -u service-name -b
```

### Log Management
```bash
# Clear journal logs
journalctl --vacuum-time=1d

# Limit journal size
journalctl --vacuum-size=500M

# View disk usage
journalctl --disk-usage
```

## 🔄 Service Dependencies

### Dependency Types
- **Requires**: Hard dependency
- **Wants**: Soft dependency
- **After**: Start after
- **Before**: Start before
- **Conflicts**: Conflicts with

### Viewing Dependencies
```bash
# View required dependencies
systemctl show service-name -p Requires

# View wanted dependencies
systemctl show service-name -p Wants

# View dependency tree
systemctl list-dependencies service-name
```

## 🎯 Best Practices

### Service Management
- Enable only necessary services
- Disable unused services
- Monitor service status
- Review service logs
- Document custom services

### Service Security
- Run services as non-root
- Use service-specific users
- Restrict service capabilities
- Secure service files
- Monitor service access

## 🎓 Learning from Arch Linux

### Arch Linux Service Management
- **Systemd-based**: Uses systemd
- **Standard**: Follows systemd standards
- **Simple**: Simple commands
- **Comprehensive**: Comprehensive logging
- **Flexible**: Flexible configuration

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Use systemd for services
- Follow systemd standards
- Provide simple commands
- Enable comprehensive logging

## ⚠️ Service Troubleshooting

### Common Issues
- Service fails to start
- Service fails to stop
- Service crashes repeatedly
- Service logs not available
- Service conflicts with other services

### Troubleshooting Steps
1. Check service status
2. Check service logs
3. Check service configuration
4. Check service dependencies
5. Check service resources

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [Installation Guide](Installation-Guide.md) - Installation guide
- [Security](Security.md) - Security features and best practices

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
