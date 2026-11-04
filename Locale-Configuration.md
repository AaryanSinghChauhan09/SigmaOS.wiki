# SigmaOS Locale Configuration

This document describes SigmaOS's locale configuration, inspired by Arch Linux.

## 🎯 Locale Configuration Philosophy

SigmaOS follows a locale configuration philosophy, inspired by Arch Linux:
- **Standard**: Follows locale standards
- **Simple**: Simple locale configuration
- **Flexible**: Flexible locale options
- **User-controlled**: User controls locale
- **Inclusive**: Inclusive of all locales

## 📐 Locale Configuration Files

### /etc/locale.conf
```bash
# /etc/locale.conf
LANG=en_US.UTF-8
LC_ALL=en_US.UTF-8
LC_COLLATE=C
LC_TIME=en_US.UTF-8
LC_NUMERIC=en_US.UTF-8
LC_MONETARY=en_US.UTF-8
LC_MESSAGES=en_US.UTF-8
LC_PAPER=en_US.UTF-8
LC_NAME=en_US.UTF-8
LC_ADDRESS=en_US.UTF-8
LC_TELEPHONE=en_US.UTF-8
LC_MEASUREMENT=en_US.UTF-8
LC_IDENTIFICATION=en_US.UTF-8
```

### /etc/locale.gen
```bash
# /etc/locale.gen
en_US.UTF-8 UTF-8
en_GB.UTF-8 UTF-8
de_DE.UTF-8 UTF-8
fr_FR.UTF-8 UTF-8
es_ES.UTF-8 UTF-8
zh_CN.UTF-8 UTF-8
ja_JP.UTF-8 UTF-8
ru_RU.UTF-8 UTF-8
```

## 🔧 Locale Generation

### Generate Locales
```bash
# Uncomment locales in /etc/locale.gen
# Then generate locales
locale-gen

# Generate specific locale
locale-gen en_US.UTF-8

# Generate all locales
locale-gen -a
```

### View Available Locales
```bash
# List available locales
locale -a

# List installed locales
locale -a | grep UTF-8

# Show current locale
locale
```

## 🎨 Locale Configuration

### System-Wide Locale
```bash
# Set system-wide locale
echo "LANG=en_US.UTF-8" > /etc/locale.conf

# Set all locale variables
localectl set-locale LANG=en_US.UTF-8

# Set specific locale variable
localectl set-locale LC_TIME=en_US.UTF-8
```

### User Locale
```bash
# Set user locale in ~/.config/locale.conf
# Or in ~/.bashrc
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

## 📊 Keyboard Configuration

### /etc/vconsole.conf
```bash
# /etc/vconsole.conf
KEYMAP=us
FONT=lat9w-16
```

### Keyboard Layout
```bash
# Set keyboard layout
localectl set-keymap us

# Set keyboard layout and variant
localectl set-keymap us colemak

# List available keymaps
localectl list-keymaps
```

## 🔧 Timezone Configuration

### Set Timezone
```bash
# Set timezone
timedatectl set-timezone America/New_York

# List available timezones
timedatectl list-timezones

# Show current timezone
timedatectl
```

### Hardware Clock
```bash
# Set hardware clock to UTC
timedatectl set-local-rtc 0

# Set hardware clock to local time
timedatectl set-local-rtc 1

# Show hardware clock status
timedatectl status
```

## 🔄 Locale and Unicode

### UTF-8 Support
```bash
# UTF-8 is the default encoding
# All locales should use UTF-8
# UTF-8 supports all Unicode characters
# UTF-8 is the recommended encoding
```

### Character Encoding
```bash
# Check character encoding
echo $LANG

# Set character encoding
export LANG=en_US.UTF-8

# Check encoding support
locale charmap
```

## 🎯 Best Practices

### Locale Configuration
- Use UTF-8 encoding
- Set appropriate locale for region
- Generate only needed locales
- Document locale changes
- Test locale changes

### Locale Selection
- Use locale appropriate for region
- Use UTF-8 encoding
- Set LANG variable
- Set specific LC_* variables as needed
- Test after changes

## 🎓 Learning from Arch Linux

### Arch Linux Locale Configuration
- **Standard**: Follows locale standards
- **Simple**: Simple configuration
- **UTF-8**: UTF-8 by default
- **Documented**: Well documented
- **Flexible**: Flexible options

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Follow locale standards
- Use UTF-8 by default
- Keep configuration simple
- Document thoroughly

## ⚠️ Locale Troubleshooting

### Common Issues
- Characters not displaying correctly
- Time showing incorrectly
- Date format incorrect
- Language not working
- Keyboard layout wrong

### Troubleshooting Steps
1. Check locale configuration
2. Check locale generation
3. Check locale variables
4. Check character encoding
5. Regenerate locales if needed

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [Installation Guide](Installation-Guide.md) - Installation guide
- [Internationalization](Internationalization.md) - Internationalization guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
