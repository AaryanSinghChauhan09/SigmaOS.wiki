# pacman - Package Manager

pacman is the package manager for SigmaOS, inspired by Arch Linux's pacman.

## Overview

pacman handles the installation, removal, and updating of software packages. It uses the ALPM (Arch Linux Package Management) library backend.

## Basic Commands

### Installation

```bash
# Install a package
pacman -S package-name

# Install multiple packages
pacman -S package1 package2 package3

# Install without dependencies
pacman -S --nodeps package-name

# Install with overwrite (dangerous!)
pacman -S --overwrite package-name
```

### Removal

```bash
# Remove a package
pacman -R package-name

# Remove package and its dependencies
pacman -Rs package-name

# Remove package and unneeded dependencies
pacman -Rns package-name

# Remove without saving configuration
pacman -Rn package-name
```

### Updates

```bash
# Sync databases
pacman -Sy

# Full system update
pacman -Syu

# Update specific package
pacman -Su package-name

# Check for updates
pacman -Qu
```

### Queries

```bash
# Search for packages
pacman -Ss query

# Show package info
pacman -Si package-name

# List installed packages
pacman -Q

# List files in package
pacman -Ql package-name

# Find package owning file
pacman -Qo /path/to/file
```

## Configuration

### pacman.conf

Located at `/etc/pacman.conf`:

```ini
[options]
HoldPkg = pacman glibc
Architecture = auto
CheckSpace
ParallelDownloads = 5

[core]
Server = https://mirror.example.com/core

[extra]
Server = https://mirror.example.com/extra

[community]
Server = https://mirror.example.com/community
```

### Mirror Selection

```bash
# Update mirror list
reflector --latest 10 --sort rate --save /etc/pacman.d/mirrorlist

# Test mirrors
pacman-mirrors
```

## Package Databases

pacman uses several databases:

- `/var/lib/pacman/local/` - Local installed packages
- `/var/lib/pacman/sync/` - Sync databases
- `/var/cache/pacman/pkg/` - Package cache

## Troubleshooting

### Database Issues

```bash
# Repair database
pacman -Dk

# Rebuild database
pacman -S --refresh

# Check database integrity
pacman -Qkk
```

### Lock Issues

```bash
# Remove lock file
rm /var/lib/pacman/db.lck
```

### Dependency Issues

```bash
# Install with dependencies
pacman -S --needed package-name

# Remove dependencies
pacman -Rs package-name
```

## Advanced Usage

### Package Groups

```bash
# Install a group
pacman -S --group group-name

# List groups
pacman -Sg
```

### Downgrading

```bash
# Downgrade package
pacman -U package-name-1.0.0-1.pkg.tar.zst
```

### Local Packages

```bash
# Install from local file
pacman -U package-name.pkg.tar.zst

# Install multiple local packages
pacman -U package1.pkg.tar.zst package2.pkg.tar.zst
```

## Options

### Common Options

- `-S` - Sync/install package
- `-R` - Remove package
- `-U` - Upgrade/install local package
- `-Q` - Query package
- `-D` - Database operation
- `-F` - File operation

### Useful Flags

- `--noconfirm` - Skip confirmation prompts
- `--needed` - Skip if already installed
- `--overwrite` - Overwrite conflicting files
- `--nodeps` - Skip dependency resolution
- `--downloadonly` - Download only, don't install
- `--clean` - Clean package cache

## Examples

### Installing Development Tools

```bash
pacman -S base-devel git vim
```

### Updating System

```bash
pacman -Syu
```

### Searching and Installing

```bash
pacman -Ss firefox
pacman -S firefox
```

### Removing Unused Packages

```bash
pacman -Rns $(pacman -Qdtq)
```

## See Also

- [Package Management](Package-Management.md)
- [yay](yay.md)
- [PKGBUILD](PKGBUILD.md)
- [Configuration](Configuration.md)
