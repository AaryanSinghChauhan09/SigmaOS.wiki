# SigmaOS System Configuration

This document describes system configuration for SigmaOS, inspired by Arch Linux's configuration philosophy.

## ⚙️ Configuration Philosophy

SigmaOS system configuration follows these principles:
- **KISS**: Keep It Simple, Stupid - Simple and understandable
- **User control**: User has full control over system
- **Minimal defaults**: Minimal default configuration
- **Explicit configuration**: Configuration is explicit and clear
- **Modular**: Configuration is modular and composable

## 📁 Configuration Structure

### Configuration Hierarchy
```
/etc/sigmaos/
├── sigmaos.conf          # Main system configuration
├── system.conf           # System-wide settings
├── network.conf          # Network configuration
├── kernel.conf           # Kernel parameters
├── boot.conf             # Boot configuration
├── locale.conf           # Locale and keyboard
├── users.conf            # User settings
└── services.conf         # Service configuration

/etc/sigmaos/conf.d/
├── network/              # Network-specific configs
├── kernel/               # Kernel-specific configs
├── services/             # Service-specific configs
└── users/                # User-specific configs
```

## 🔧 Main Configuration File

### sigmaos.conf
```toml
# /etc/sigmaos/sigmaos.conf
# Main SigmaOS configuration file

[system]
hostname = "sigmaos-host"
timezone = "UTC"
locale = "en_US.UTF-8"
keymap = "us"

[network]
enable = true
dhcp = true
hostname_file = "/etc/hostname"

[boot]
timeout = 5
default_target = "multi-user.target"
quiet_boot = false

[security]
enable_firewall = true
enable_audit = true
secure_boot = false

[updates]
auto_update = false
update_frequency = "weekly"
notify_updates = true

[logging]
enable = true
log_level = "info"
log_rotation = true
```

## 🌐 Network Configuration

### network.conf
```toml
# /etc/sigmaos/network.conf
# Network configuration

[general]
enable = true
wait_for_network = true

[dhcp]
enable = true
fallback = false

[static]
ip_address = ""
netmask = ""
gateway = ""
dns_servers = []

[wireless]
enable = false
ssid = ""
psk = ""

[firewall]
enable = true
default_policy = "deny"
allowed_ports = [22, 80, 443]
```

### Network Profiles
```bash
# /etc/sigmaos/conf.d/network/ethernet.conf
[ethernet]
interface = "eth0"
type = "wired"
method = "dhcp"

# /etc/sigmaos/conf.d/network/wireless.conf
[wireless]
interface = "wlan0"
type = "wireless"
method = "dhcp"
ssid = "MyNetwork"
psk = "password"
```

## 🔐 Security Configuration

### Security Settings
```toml
# /etc/sigmaos/security.conf
[firewall]
enable = true
default_policy = "deny"
logging = true

[audit]
enable = true
log_rules = true
log_events = true

[authentication]
password_policy = "strong"
max_attempts = 3
lockout_time = 300

[secure_boot]
enable = false
key_path = "/etc/sigmaos/keys/db.key"

[encryption]
enable = false
method = "luks"
key_file = ""
```

## 🚀 Boot Configuration

### Boot Parameters
```toml
# /etc/sigmaos/boot.conf
[boot]
timeout = 5
default_target = "multi-user.target"
quiet_boot = false
verbose_boot = false

[kernel]
cmdline = "quiet splash"
modules = []
blacklist = []

[init]
init_path = "/sbin/init"
log_level = "info"
```

### Kernel Parameters
```bash
# /etc/sigmaos/conf.d/kernel/cmdline.conf
# Kernel command line parameters
# Add custom kernel parameters here

# Example:
# quiet splash
# mitigations=off
# video=1920x1080
```

## 🎨 Desktop Configuration

### Desktop Environment
```toml
# /etc/sigmaos/desktop.conf
[desktop]
environment = "sigmaos-desktop"
display_manager = "sigmaos-display-manager"
autologin = false
autologin_user = ""

[theme]
name = "default"
icon_theme = "default"
cursor_theme = "default"
font = "Inter 10"

[accessibility]
enable = false
screen_reader = false
high_contrast = false
large_text = false
```

## 🌍 Locale Configuration

### Locale Settings
```toml
# /etc/sigmaos/locale.conf
[locale]
LANG = "en_US.UTF-8"
LC_ALL = "en_US.UTF-8"
LC_CTYPE = "en_US.UTF-8"
LC_NUMERIC = "en_US.UTF-8"
LC_TIME = "en_US.UTF-8"
LC_COLLATE = "en_US.UTF-8"
LC_MONETARY = "en_US.UTF-8"
LC_MESSAGES = "en_US.UTF-8"
LC_PAPER = "en_US.UTF-8"
LC_NAME = "en_US.UTF-8"
LC_ADDRESS = "en_US.UTF-8"
LC_TELEPHONE = "en_US.UTF-8"
LC_MEASUREMENT = "en_US.UTF-8"
LC_IDENTIFICATION = "en_US.UTF-8"

[keyboard]
keymap = "us"
variant = ""
options = ""
```

## 📦 Package Configuration

### Package Manager Settings
```toml
# /etc/sigmaos/package.conf
[repositories]
core = "https://repo.sigmaos.org/core"
extra = "https://repo.sigmaos.org/extra"
community = "https://repo.sigmaos.org/community"
testing = "https://repo.sigmaos.org/testing"

[sigaur]
enable = true
url = "https://sigaur.sigmaos.org"

[updates]
auto_update = false
update_frequency = "weekly"
notify_updates = true
update_time = "03:00"

[cache]
enable = true
max_size = "5G"
clean_frequency = "monthly"
```

## 🔧 Service Configuration

### Service Management
```toml
# /etc/sigmaos/services.conf
[systemd]
enable = true
default_target = "multi-user.target"

[essential_services]
network = true
logging = true
cron = true
ssh = false

[optional_services]
bluetooth = false
printing = false
scanning = false
```

## 📊 Monitoring Configuration

### System Monitoring
```toml
# /etc/sigmaos/monitoring.conf
[metrics]
enable = true
collection_interval = 60
retention_days = 30

[alerts]
enable = false
email = ""
webhook = ""

[logging]
log_level = "info"
log_file = "/var/log/sigmaos/metrics.log"
log_rotation = true
```

## 🔄 Configuration Management

### Configuration Tools

#### sigmaos-config
```bash
# View configuration
sigmaos-config show

# Edit configuration
sigmaos-config edit <section>

# Validate configuration
sigmaos-config validate

# Apply configuration
sigmaos-config apply
```

#### Configuration Files
```bash
# List all configuration files
sigmaos-config list

# Show specific configuration
sigmaos-config show network

# Backup configuration
sigmaos-config backup

# Restore configuration
sigmaos-config restore <backup>
```

## 🎯 Configuration Best Practices

### Best Practices
- Keep configuration simple
- Document custom changes
- Use version control for configuration
- Test configuration changes
- Backup before major changes
- Use configuration validation

### Configuration Validation
```bash
# Validate all configuration
sigmaos-config validate --all

# Validate specific section
sigmaos-config validate network

# Check for syntax errors
sigmaos-config check-syntax
```

## 🔗 Resources

- [Architecture](Architecture.md) - Architecture documentation
- [Installation](Installation.md) - Installation guide
- [Package Management](Package-Management.md) - Package management guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
