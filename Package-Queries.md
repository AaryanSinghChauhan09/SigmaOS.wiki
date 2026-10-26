# SigmaOS Package Queries

This document describes SigmaOS's package query procedures, inspired by Arch Linux.

## 🎯 Package Query Philosophy

SigmaOS follows a package query philosophy, inspired by Arch Linux:
- **Informative**: Rich query results
- **Flexible**: Flexible query options
- **Fast**: Fast query execution
- **User-controlled**: User controls queries
- **Documented**: Well-documented procedures

## 📐 Basic Queries

### Query Package Information
```bash
# Query package information
sigpkg query package-name

# Query package details
sigpkg query --info package-name

# Query package metadata
sigpkg query --metadata package-name
```

### Query Multiple Packages
```bash
# Query multiple packages
sigpkg query package1 package2 package3

# Query with wildcard
sigpkg query package*

# Query all packages
sigpkg query --all
```

## 🔧 Advanced Queries

### Query by Properties
```bash
# Query by description
sigpkg query --desc "description text"

# Query by repository
sigpkg query --repo sig-core

# Query by architecture
sigpkg query --arch x86_64
```

### Query by State
```bash
# Query installed packages
sigpkg query --installed

# Query uninstalled packages
sigpkg query --uninstalled

# Query outdated packages
sigpkg query --outdated
```

## 🎨 Query Filters

### Filter by Category
```bash
# Filter by category
sigpkg query --category development

# Filter by group
sigpkg query --group base

# Filter by license
sigpkg query --license GPL
```

### Filter by Size
```bash
# Filter by size
sigpkg query --size >10M

# Filter by download size
sigpkg query --download-size <5M

# Filter by installation date
sigpkg query --installed-date 2026-10-20
```

## 📊 Query Output

### Formatted Output
```bash
# JSON output
sigpkg query --json package-name

# XML output
sigpkg query --xml package-name

# Custom format
sigpkg query --format "%n %v %d" package-name
```

### Detailed Output
```bash
# Show dependencies
sigpkg query --deps package-name

# Show reverse dependencies
sigpkg query --requiredby package-name

# Show files
sigpkg query --files package-name
```

## 🔧 Query Statistics

### Query Statistics
```bash
# Count packages
sigpkg query --all | wc -l

# Calculate total size
sigpkg query --all --size

# Calculate total download size
sigpkg query --all --download-size
```

### Query Analytics
```bash
# Popular packages
sigpkg query --popular

# Recently updated packages
sigpkg query --recent

# Query trends
sigpkg query --trends
```

## 🔄 Query Automation

### Query Script
```bash
#!/bin/bash
# Query script
sigpkg query package-name
sigpkg query --info package-name
sigpkg query --deps package-name
sigpkg query --files package-name
```

### Automated Query
```bash
# Enable automated query monitoring
systemctl enable sigpkg-query-monitor.timer

# Configure query schedule
/etc/systemd/system/sigpkg-query-monitor.timer
```

## 🎯 Best Practices

### Query Practices
- Use specific query terms
- Use filters for relevance
- Review query results
- Document query patterns
- Monitor query performance

### Query Efficiency
- Use query filters
- Use wildcards carefully
- Cache query results
- Use advanced query options
- Optimize query performance

## 🎓 Learning from Arch Linux

### Arch Linux Package Queries
- **Informative**: Rich query results
- **Flexible**: Flexible query options
- **Fast**: Fast query execution
- **Documented**: Well documented
- **Community**: Community knowledge

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Provide comprehensive queries
- Maintain flexibility
- Document thoroughly
- Leverage community knowledge
- Ensure speed

## ⚠️ Query Risks

### Query Risks
- Query may return irrelevant results
- Query may be slow
- Query may have false positives
- Query may be incomplete
- Query may be resource-intensive

### Risk Mitigation
- Use specific query terms
- Use filters effectively
- Optimize query performance
- Cache query results
- Use multiple query methods

## 🔗 Resources

- [Package Searching](Package-Searching.md) - Package searching guide
- [Package Metadata](Package-Metadata.md) - Package metadata guide
- [Package Databases](Package-Databases.md) - Package databases guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
