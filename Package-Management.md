# Package Management in SigmaOS

SigmaOS uses a package management system inspired by Arch Linux's pacman and AUR. This guide explains how to manage packages effectively.

## Overview

SigmaOS package management consists of two main components:

- **pacman**: The core package manager for binary packages
- **yay**: An AUR helper for building packages from source

## Basic Package Operations

### Installing Packages

```bash
# Install a package from official repositories
sigmaos-install vim

# Install multiple packages
sigmaos-install vim git curl

# Install with dependencies (automatic)
sigmaos-install firefox

# Install without dependencies
sigmaos-install --nodeps package-name
```

### Removing Packages

```bash
# Remove a package
sigmaos-remove vim

# Remove package and its dependencies
sigmaos-remove --autoremove vim

# Remove package but keep configuration files
sigmaos-remove --nosave vim
```

### Updating Packages

```bash
# Update package databases
sigmaos-sync

# Update all packages
sigmaos-upgrade

# Update specific package
sigmaos-upgrade vim

# Check for updates without installing
sigmaos-checkupdates
```

### Searching Packages

```bash
# Search for packages
sigmaos-search firefox

# Search in package descriptions
sigmaos-search --desc "web browser"

# Search in files
sigmaos-search --files vim
```

## Package Information

### Getting Package Details

```bash
# Show package information
sigmaos-query vim

# Show package files
sigmaos-query --files vim

# Show package dependencies
sigmaos-query --deps vim

# Show package size
sigmaos-query --size vim
```

### Listing Packages

```bash
# List all installed packages
sigmaos-query --list

# List explicitly installed packages
sigmaos-query --explicit

# List packages by group
sigmaos-query --group base-devel
```

## Advanced Operations

### Package Groups

```bash
# Install a package group
sigmaos-install --group base-devel

# List available groups
sigmaos-group --list
```

### File Conflicts

```bash
# Check for file conflicts
sigmaos-checkconflicts vim

# Overwrite conflicting files
sigmaos-install --overwrite vim
```

### Downgrading Packages

```bash
# Downgrade a package
sigmaos-install package-name-1.0.0-1

# Downgrade with dependencies
sigmaos-install --nodeps package-name-1.0.0-1
```

## AUR (Arch User Repository)

The AUR is a community-driven repository for packages that aren't in official repositories.

### Installing AUR Packages

```bash
# Search AUR
yay -Ss package-name

# Install AUR package
yay -S package-name

# Install with dependencies
yay -S --needed package-name
```

### Building from Source

```bash
# Clone AUR repository
git clone https://aur.sigmaos.org/package-name.git
cd package-name

# Build package
makepkg -s

# Install package
sudo pacman -U package-name-*.pkg.tar.zst
```

## Configuration

### pacman.conf

The main configuration file is `/etc/pacman.conf`. See [pacman.conf](pacman-conf.md) for details.

### Mirror Selection

```bash
# Update mirror list
sigmaos-mirrorlist --geoip

# Select fastest mirrors
sigmaos-mirrorlist --fastest 10
```

## Troubleshooting

### Common Issues

1. **Package not found**: Run `sigmaos-sync` to update databases
2. **Dependency conflicts**: Use `sigmaos-remove` to remove conflicting packages
3. **File conflicts**: Use `sigmaos-install --overwrite` carefully
4. **Corrupted database**: Run `sigmaos-db --repair`

### Recovery

```bash
# Repair package database
sigmaos-db --repair

# Reinstall all packages
sigmaos-reinstall --all

# Clean package cache
sigmaos-clean --all
```

## Best Practices

1. **Always update first**: Run `sigmaos-upgrade` before installing packages
2. **Use official repos**: Prefer official packages over AUR when possible
3. **Check dependencies**: Review package dependencies before installing
4. **Keep backups**: Backup important configuration files
5. **Regular maintenance**: Run `sigmaos-clean` periodically

## Resources

- [pacman Manual](pacman.md)
- [yay Manual](yay.md)
- [PKGBUILD Guide](PKGBUILD.md)
- [Repository Information](Repositories.md)
- [AUR Guide](AUR.md)

## See Also

- [Configuration](Configuration.md)
- [System Administration](System-Administration.md)
- [Troubleshooting](Troubleshooting.md)
