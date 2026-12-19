# Package Manager Component

## Overview

The SigmaOS Package Manager provides comprehensive package management inspired by Arch Linux's pacman and yay. It supports binary packages, source packages, and the Arch User Repository (AUR) while maintaining simplicity and transparency.

## Architecture

### Design Principles

- **KISS Principle**: Keep It Simple, Stupid
- **User Control**: Users have full control over package installation
- **Transparency**: All operations are visible and understandable
- **Modularity**: Components can be extended independently
- **Security**: Package signatures and verification
- **Efficiency**: Optimized for fast package operations

### Package Manager Architecture

```
┌─────────────────────────────────────┐
│         Package Manager UI          │
├─────────────────────────────────────┤
│         Command Interface           │
├─────────────────────────────────────┤
│         Package Manager Core        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Database │ │Resolver │ │Downloader│ │
│  │Manager  │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Repository Management       │
├─────────────────────────────────────┤
│         Package Sources             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Official │ │   AUR   │ │   Local │ │
│  │Repos    │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
```

## API Reference

### Package Manager Core

```rust
/// Package manager
pub struct PackageManager {
    pub database: PackageDatabase,
    pub resolver: DependencyResolver,
    pub downloader: PackageDownloader,
    pub installer: PackageInstaller,
    pub config: PackageConfig,
}

/// Create package manager
pub fn new(config: PackageConfig) -> Result<PackageManager, Error>

/// Install package
pub fn install(&mut self, package: &str, options: InstallOptions) -> Result<InstallResult, Error>

/// Remove package
pub fn remove(&mut self, package: &str, options: RemoveOptions) -> Result<RemoveResult, Error>

/// Update package
pub fn update(&mut self, package: &str, options: UpdateOptions) -> Result<UpdateResult, Error>

/// Search packages
pub fn search(&self, query: &str) -> Result<Vec<PackageInfo>, Error>

/// Get package info
pub fn get_package_info(&self, package: &str) -> Result<PackageInfo, Error>

/// List installed packages
pub fn list_installed(&self) -> Result<Vec<PackageInfo>, Error>

/// List available packages
pub fn list_available(&self) -> Result<Vec<PackageInfo>, Error>
```

### Package Database

```rust
/// Package database
pub struct PackageDatabase {
    pub local_db: LocalDatabase,
    pub sync_dbs: Vec<SyncDatabase>,
    pub aur_db: AurDatabase,
}

/// Local database operations
pub fn add_package(&mut self, package: PackageInfo) -> Result<(), Error>
pub fn remove_package(&mut self, package_name: &str) -> Result<(), Error>
pub fn get_package(&self, package_name: &str) -> Option<&PackageInfo>
pub fn list_packages(&self) -> Vec<&PackageInfo>

/// Sync database operations
pub fn sync_database(&mut self, db_name: &str) -> Result<(), Error>
pub fn get_sync_packages(&self, db_name: &str) -> Result<Vec<PackageInfo>, Error>

/// AUR database operations
pub fn search_aur(&self, query: &str) -> Result<Vec<AurPackage>, Error>
pub fn get_aur_package(&self, package_name: &str) -> Option<&AurPackage>
```

### Dependency Resolver

```rust
/// Dependency resolver
pub struct DependencyResolver {
    pub resolved_packages: Vec<PackageInfo>,
    pub conflicts: Vec<PackageConflict>,
    pub missing_deps: Vec<String>,
}

/// Resolve dependencies
pub fn resolve(&self, package: &str) -> Result<ResolutionResult, Error>

/// Check conflicts
pub fn check_conflicts(&self, packages: &[String]) -> Result<Vec<PackageConflict>, Error>

/// Get installation order
pub fn get_install_order(&self, packages: &[String]) -> Result<Vec<String>, Error>
```

### Package Downloader

```rust
/// Package downloader
pub struct PackageDownloader {
    pub mirrors: Vec<Mirror>,
    pub cache_dir: PathBuf,
    pub max_connections: usize,
}

/// Download package
pub fn download(&self, package: &PackageInfo) -> Result<PathBuf, Error>

/// Download with mirror selection
pub fn download_with_mirror(&self, package: &PackageInfo) -> Result<PathBuf, Error>

/// Get download progress
pub fn get_progress(&self) -> DownloadProgress
```

### Package Installer

```rust
/// Package installer
pub struct PackageInstaller {
    pub install_dir: PathBuf,
    pub temp_dir: PathBuf,
    pub backup_dir: PathBuf,
}

/// Install package
pub fn install(&self, package_path: &Path, options: InstallOptions) -> Result<(), Error>

/// Remove package
pub fn remove(&self, package_name: &str, options: RemoveOptions) -> Result<(), Error>

/// Verify package
pub fn verify(&self, package_path: &Path) -> Result<VerifyResult, Error>
```

## Configuration

### Package Manager Configuration

```rust
/// Package manager configuration
pub struct PackageConfig {
    pub databases: Vec<String>,
    pub mirrors: Vec<Mirror>,
    pub cache_dir: PathBuf,
    pub install_dir: PathBuf,
    pub log_level: LogLevel,
    pub parallel_downloads: usize,
    pub verify_signatures: bool,
    pub use_color: bool,
    pub progress_bar: bool,
}

/// Mirror configuration
pub struct Mirror {
    pub url: String,
    pub priority: i32,
    pub protocols: Vec<String>,
    pub countries: Vec<String>,
}

/// Install options
pub struct InstallOptions {
    pub force: bool,
    pub overwrite: bool,
    pub nodeps: bool,
    pub needed: bool,
    pub nocheck: bool,
    pub dbonly: bool,
    pub root: Option<PathBuf>,
}

/// Remove options
pub struct RemoveOptions {
    pub recursive: bool,
    pub nodeps: bool,
    pub nosave: bool,
    pub noscriptlets: bool,
}
```

## Usage Examples

### Installing a Package

```rust
use sigmaos_package::PackageManager;
use sigmaos_package::config::PackageConfig;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create package manager
    let config = PackageConfig::default();
    let mut pm = PackageManager::new(config)?;
    
    // Install package
    let result = pm.install("firefox", InstallOptions::default())?;
    
    println!("Installed: {}", result.package_name);
    println!("Size: {} MB", result.size / (1024 * 1024));
    
    Ok(())
}
```

### Searching Packages

```rust
use sigmaos_package::PackageManager;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pm = PackageManager::new(PackageConfig::default())?;
    
    // Search for packages
    let results = pm.search("web browser")?;
    
    for package in results {
        println!("{} - {}", package.name, package.description);
        println!("  Version: {}", package.version);
        println!("  Size: {} MB", package.size / (1024 * 1024));
    }
    
    Ok(())
}
```

### Updating System

```rust
use sigmaos_package::PackageManager;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut pm = PackageManager::new(PackageConfig::default())?;
    
    // Sync databases
    pm.sync_databases()?;
    
    // Get available updates
    let updates = pm.get_updates()?;
    
    println!("Available updates: {}", updates.len());
    
    for update in &updates {
        println!("{}: {} -> {}", update.name, update.old_version, update.new_version);
    }
    
    // Perform system upgrade
    let result = pm.update_system()?;
    println!("Updated {} packages", result.updated_count);
    
    Ok(())
}
```

### AUR Package Installation

```rust
use sigmaos_package::PackageManager;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut pm = PackageManager::new(PackageConfig::default())?;
    
    // Search AUR
    let aur_results = pm.search_aur("google-chrome")?;
    
    if let Some(package) = aur_results.first() {
        println!("Found AUR package: {}", package.name);
        println!("Description: {}", package.description);
        println!("Votes: {}", package.votes);
        
        // Install AUR package
        let result = pm.install_aur(&package.name, InstallOptions::default())?;
        println!("Installed: {}", result.package_name);
    }
    
    Ok(())
}
```

## Best Practices

### Package Installation

1. **Always verify signatures**: Enable signature verification
2. **Use mirrors**: Configure multiple mirrors for reliability
3. **Keep database updated**: Sync databases regularly
4. **Review dependencies**: Check what will be installed
5. **Use version control**: Track package versions

### Package Management

1. **Regular updates**: Keep system updated for security
2. **Backup configuration**: Backup package manager config
3. **Monitor disk space**: Package cache can grow large
4. **Use selective installation**: Only install needed packages
5. **Clean up**: Remove unused packages and cache

### Security

1. **Verify signatures**: Always verify package signatures
2. **Use official repos**: Prefer official repositories
3. **Review AUR packages**: Check AUR package quality
4. **Keep keyring updated**: Update package signing keys
5. **Monitor for vulnerabilities**: Check for security updates

## Troubleshooting

### Common Issues

1. **Package not found**: Check database sync and package name
2. **Dependency conflicts**: Resolve conflicting packages
3. **Download failures**: Check mirror availability and network
4. **Signature verification failed**: Update keyring or check signatures
5. **Disk space issues**: Clean package cache and temp files

### Debugging Tools

- **Package logs**: Check package manager logs
- **Database verification**: Verify package database integrity
- **Mirror testing**: Test mirror connectivity
- **Dependency resolution**: Debug dependency issues
- **Signature verification**: Check signature status

## See Also

- [AUR Repository](aur-repository.md) - Arch User Repository
- [Package Database](package-database.md) - Database management
- [Dependency Resolution](dependency-resolution.md) - Dependency handling
- [Package Signing](Components/package-signing.md) - Security features
- [Mirror Management](mirror-management.md) - Mirror configuration

---

*Last updated: $(date)*
*Version: 1.0.0*
