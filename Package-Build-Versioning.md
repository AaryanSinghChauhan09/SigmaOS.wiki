# SigmaOS Package Build Versioning

This document describes SigmaOS's package build versioning procedures, inspired by Arch Linux.

## 🎯 Build Versioning Philosophy

SigmaOS follows a build versioning philosophy, inspired by Arch Linux:
- **Versioned**: Versioned build artifacts
- **User-controlled**: User controls versioning
- **Semantic**: Semantic versioning
- **Documented**: Well-documented procedures
- **Transparent**: Transparent versioning

## 📐 Build Versioning Setup

### Enable Build Versioning
```bash
# Enable build versioning
sigpkg build --version

# Configure versioning scheme
sigpkg build --version-scheme semver

# Configure version format
sigpkg build --version-format standard
```

### Versioning Configuration
```bash
# Configure versioning
/etc/sigpkg/versioning.conf

[versioning]
enabled = true
scheme = semver
format = standard
```

## 🔧 Versioning Operations

### Version Build
```bash
# Version build
sigpkg build --version

# Version package build
sigpkg build --version-build package-name

# Version all builds
sigpkg build --version-all
```

### Bump Version
```bash
# Bump version
sigpkg build --bump-version

# Bump major version
sigpkg build --bump-major

# Bump minor version
sigpkg build --bump-minor

# Bump patch version
sigpkg build --bump-patch
```

## 🎨 Versioning Schemes

### Semantic Versioning
```bash
# Configure semantic versioning
sigpkg build --semver

# Use semantic versioning
sigpkg build --use-semver

# Configure semver rules
sigpkg build --semver-rules all
```

### Calendar Versioning
```bash
# Configure calendar versioning
sigpkg build --calver

# Use calendar versioning
sigpkg build --use-calver

# Configure calver format
sigpkg build --calver-format YYYY.MM.DD
```

## 📊 Versioning Statistics

### Versioning Stats
```bash
# Show versioning statistics
sigpkg build --version-stats

# Show version count
sigpkg build --version-count

# Show version summary
sigpkg build --version-summary
```

### Version History
```bash
# Show version history
sigpkg build --version-history

# Show last versioned
sigpkg build --last-versioned

# Show version audit
sigpkg build --version-audit
```

## 🔧 Versioning Automation

### Versioning Script
```bash
#!/bin/bash
# Versioning script
sigpkg build --version-all
sigpkg build --version-stats
sigpkg build --version-audit
```

### Automated Versioning
```bash
# Enable automated versioning
systemctl enable sigpkg-version.timer

# Configure versioning schedule
/etc/systemd/system/sigpkg-version.timer
```

## 🔄 Versioning Integration

### Integration with Build
```bash
# Configure build integration
sigpkg build --version-integration enabled

# Enable versioning
sigpkg build --version-integration enabled

# Disable versioning
sigpkg build --version-integration disabled
```

### Integration with Git
```bash
# Configure Git integration
sigpkg build --git-version enabled

# Enable Git versioning
sigpkg build --git-version enabled

# Disable Git versioning
sigpkg build --git-version disabled
```

## 🎯 Best Practices

### Versioning Practices
- Use semantic versioning
- Document version changes
- Monitor version history
- Follow versioning rules
- Use appropriate version bumps

### Versioning Safety
- Use appropriate versioning scheme
- Monitor version conflicts
- Document versioning reasons
- Verify version compatibility
- Document versioning procedures

## 🎓 Learning from Arch Linux

### Arch Linux Build Versioning
- **Versioned**: Versioned build artifacts
- **User-controlled**: User controls versioning
- **Documented**: Well documented
- **Community**: Community knowledge
- **Transparent**: Transparent versioning

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide comprehensive versioning
- Maintain user control
- Document thoroughly
- Leverage community knowledge
- Ensure transparency

## ⚠️ Versioning Risks

### Versioning Risks
- May have version conflicts
- May break compatibility
- May be confusing
- May be inconsistent
- May have errors

### Risk Mitigation
- Use appropriate versioning scheme
- Monitor version conflicts
- Document versioning procedures
- Analyze version history
- Document versioning reasons

## 🔗 Resources

- [Package Building](Package-Building.md) - Package building guide
- [Package Metadata](Package-Metadata.md) - Package metadata guide
- [Release Engineering](Release-Engineering.md) - Release engineering guide

---

**Last Updated:** 2026-10-27
**Generated with [Devin](https://devin.ai)**
