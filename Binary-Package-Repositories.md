# SigmaOS Binary Package Repositories

This document describes SigmaOS's binary package repository structure, inspired by Arch Linux.

## 🎯 Binary Package Repositories

SigmaOS follows a binary package repository model, inspired by Arch Linux:
- **Official repositories**: Core, Extra, Community, Testing
- **Signed packages**: All packages are signed
- **Multiple mirrors**: Multiple mirrors for redundancy
- **Repository metadata**: Repository metadata for package management
- **Repository synchronization**: Repositories sync with package manager

## 📐 Repository Structure

### Official Repositories

#### Core Repository
- Essential packages
- Base system packages
- Critical system components
- Minimal dependencies
- High stability

#### Extra Repository
- Additional packages
- Desktop environments
- Common applications
- Well-tested packages
- Stable packages

#### Community Repository
- Community-maintained packages
- Popular applications
- Lesser-known packages
- Community-reviewed
- Community-supported

#### Testing Repository
- New packages
- Package updates
- Testing before promotion
- Experimental features
- Potential bugs

## 🔧 Repository Management

### Repository Configuration
```bash
# /etc/sigmaos/sigpkg.conf
[core]
Server = https://repo.sigmaos.org/core/$arch

[extra]
Server = https://repo.sigmaos.org/extra/$arch

[community]
Server = https://repo.sigmaos.org/community/$arch

[testing]
Server = https://repo.sigmaos.org/testing/$arch
```

### Repository Synchronization
```bash
# Sync repositories
sigpkg sync

# Sync specific repository
sigpkg sync core

# Sync with specific mirror
sigpkg sync --mirror https://mirror.sigmaos.org
```

## 🎨 Package Promotion

### Promotion Process
1. Package added to Testing
2. Package tested in Testing
3. Package reviewed
4. Package promoted to appropriate repository
5. Testing repository cleaned

### Promotion Criteria
- **Core**: Essential packages, critical system components
- **Extra**: Well-tested packages, popular applications
- **Community**: Community-maintained, community-reviewed
- **Testing**: New packages, updates, experimental

## 📊 Package Signing

### Package Signing
- All packages are signed
- GPG keys used for signing
- Key verification on install
- Key trust chain maintained
- Key rotation handled

### Signature Verification
```bash
# Verify package signature
sigpkg verify package-name

# Install with signature verification
sigpkg install --verify package-name

# Disable signature verification (not recommended)
sigpkg install --no-verify package-name
```

## 🔧 Mirrors

### Mirror List
- Official mirrors
- Community mirrors
- Geographic distribution
- Load balancing
- Health monitoring

### Mirror Selection
```bash
# List available mirrors
sigpkg mirror list

# Select mirror
sigpkg mirror set https://mirror.sigmaos.org

# Auto-select fastest mirror
sigpkg mirror auto
```

## 📚 Repository Metadata

### Metadata Files
- **Packages**: Package list
- **Desc**: Package descriptions
- **Depends**: Dependency information
- **Files**: File lists
- **Signatures**: Signature files

### Metadata Updates
```bash
# Update metadata
sigpkg update

# Force metadata update
sigpkg update --force

# Update specific repository metadata
sigpkg update core
```

## 🔄 Repository Operations

### Search Operations
```bash
# Search repositories
sigpkg search package-name

# Search in specific repository
sigpkg search --repo core package-name

# Search by description
sigpkg search --desc description
```

### Information Operations
```bash
# Get package information
sigpkg info package-name

# Get package files
sigpkg files package-name

# Get package dependencies
sigpkg depends package-name
```

## 🎯 Best Practices

### Repository Usage
- Use Core for essential packages
- Use Extra for common applications
- Use Community for additional packages
- Use Testing for testing new packages
- Report bugs in Testing

### Mirror Usage
- Use nearest mirror
- Use multiple mirrors
- Check mirror health
- Update mirror list regularly
- Use official mirrors when possible

## 🎓 Learning from Arch Linux

### Arch Linux Repositories
- **Core**: Essential packages
- **Extra**: Additional packages
- **Community**: Community packages
- **Testing**: Testing repository
- **Multilib**: 32-bit libraries

### SigmaOS Adaptation
- Adapt Arch Linux repository structure
- Apply to SigmaOS
- Maintain repository structure
- Build package ecosystem

## ⚠️ Repository Security

### Security Measures
- Package signing
- Signature verification
- Mirror verification
- HTTPS encryption
- Key management

### Security Best Practices
- Always verify signatures
- Use HTTPS mirrors
- Keep keys updated
- Report security issues
- Use official mirrors

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [SigmaUR](SigmaUR.md) - SigmaOS User Repository guide
- [System Configuration](System-Configuration.md) - System configuration guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
