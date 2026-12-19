# Boot Loader Component

## Overview

The SigmaOS Boot Loader provides comprehensive boot management inspired by Arch Linux's systemd-boot, GRUB, and syslinux. It supports multiple boot loaders, boot entry management, and kernel configuration while maintaining reliability and simplicity.

## Architecture

### Design Principles

- **Reliability**: Reliable boot process
- **Flexibility**: Support for multiple boot loaders
- **Security**: Secure boot support
- **Simplicity**: Simple configuration
- **Transparency**: All boot operations are visible
- **User Control**: Users have control over boot settings

### Boot Loader Architecture

```
┌─────────────────────────────────────┐
│         Boot Loader UI              │
├─────────────────────────────────────┤
│         Boot Loader Interface       │
├─────────────────────────────────────┤
│         Boot Loader Manager         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Config   │ │Entry    │ │Kernel   │ │
│  │Manager  │ │Manager  │ │Manager  │ │
│  └─────────┘ └─────────┘ └─────────┘ │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Boot     │ │Security │ │Monitor  │ │
│  │Process  │ │Manager  │ │Manager  │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Boot Loader Types           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Systemd  │ │  GRUB   │ │Syslinux │ │
│  │Boot     │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Boot Files                  │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Kernels  │ │Initrds  │ │Configs  │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
```

## API Reference

### Boot Loader Manager

```rust
/// Boot loader manager
pub struct BootLoaderManager {
    pub configs: HashMap<BootLoaderType, BootLoaderConfig>,
    pub active_boot_loader: Option<BootLoaderType>,
    pub boot_dir: PathBuf,
    pub esp_dir: Option<PathBuf>,
    pub last_update: Option<u64>,
}

/// Create boot loader manager
pub fn new() -> Result<BootLoaderManager, Error>

/// Initialize boot loader manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Detect active boot loader
pub fn detect_active_boot_loader(&mut self) -> Result<(), Error>

/// Add configuration
pub fn add_config(&mut self, config: BootLoaderConfig) -> Result<(), Error>

/// Remove configuration
pub fn remove_config(&mut self, boot_loader_type: BootLoaderType) -> Result<(), Error>

/// Get configuration
pub fn get_config(&self, boot_loader_type: BootLoaderType) -> Option<&BootLoaderConfig>

/// Get configuration mutably
pub fn get_config_mut(&mut self, boot_loader_type: BootLoaderType) -> Option<&mut BootLoaderConfig>

/// Set active boot loader
pub fn set_active_boot_loader(&mut self, boot_loader_type: BootLoaderType) -> Result<(), Error>

/// Get active boot loader
pub fn get_active_boot_loader(&self) -> Option<BootLoaderType>

/// Get active configuration
pub fn get_active_config(&self) -> Option<&BootLoaderConfig>

/// Update active boot loader
pub fn update_active(&self) -> Result<(), Error>

/// Install active boot loader
pub fn install_active(&self) -> Result<(), Error>

/// Scan for kernels
pub fn scan_kernels(&self) -> Result<Vec<KernelEntry>, Error>

/// Find initrd for kernel
pub fn find_initrd(&self, kernel_name: &str) -> Option<PathBuf>

/// Add kernel entry
pub fn add_kernel_entry(&mut self, entry: BootEntry) -> Result<(), Error>

/// Remove kernel entry
pub fn remove_kernel_entry(&mut self, title: &str) -> Result<(), Error>

/// Set default kernel entry
pub fn set_default_entry(&mut self, title: &str) -> Result<(), Error>

/// Get all kernel entries
pub fn get_all_entries(&self) -> Vec<&BootEntry>

/// Get active kernel entries
pub fn get_active_entries(&self) -> Vec<&BootEntry>

/// Export all configurations
pub fn export_all(&self) -> Result<String, Error>

/// Import configurations
pub fn import_all(&mut self, content: &str) -> Result<(), Error>

/// Get boot loader statistics
pub fn get_statistics(&self) -> BootLoaderStatistics
```

### Boot Loader Configuration

```rust
/// Boot loader configuration
pub struct BootLoaderConfig {
    pub boot_loader_type: BootLoaderType,
    pub entries: Vec<BootEntry>,
    pub default_entry: Option<String>,
    pub timeout: u32,
    pub theme: Option<String>,
    pub resolution: Option<String>,
    pub kernel_params: Vec<String>,
    pub secure_boot: bool,
    pub quiet_boot: bool,
    pub serial_console: Option<String>,
    pub custom_config: HashMap<String, String>,
}

/// Boot loader types
pub enum BootLoaderType {
    SystemdBoot,
    Grub,
    Syslinux,
    Lilo,
    Refind,
    Direct,
}

/// Boot entry
pub struct BootEntry {
    pub title: String,
    pub description: Option<String>,
    pub kernel: KernelEntry,
    pub icon: Option<String>,
    pub sort_order: i32,
    pub is_active: bool,
    pub is_default: bool,
}

/// Kernel entry
pub struct KernelEntry {
    pub title: String,
    pub kernel_path: PathBuf,
    pub initrd_path: Option<PathBuf>,
    pub cmdline: String,
    pub description: Option<String>,
    pub icon: Option<String>,
    pub is_default: bool,
    pub is_fallback: bool,
    pub os_type: String,
    pub version: Option<String>,
    pub sort_order: i32,
}

/// Boot loader status
pub struct BootLoaderStatus {
    pub boot_loader_type: BootLoaderType,
    pub config_exists: bool,
    pub config_path: PathBuf,
    pub entries_count: usize,
    pub default_entry: Option<String>,
    pub is_installed: bool,
}

/// Boot loader statistics
pub struct BootLoaderStatistics {
    pub total_configs: usize,
    pub total_entries: usize,
    pub active_boot_loader: Option<BootLoaderType>,
    pub last_update: Option<u64>,
}

/// Create boot loader config
pub fn new(boot_loader_type: BootLoaderType) -> BootLoaderConfig

/// Add boot entry
pub fn add_entry(&mut self, entry: BootEntry) -> Result<(), Error>

/// Remove boot entry
pub fn remove_entry(&mut self, title: &str) -> Result<(), Error>

/// Set default entry
pub fn set_default_entry(&mut self, title: &str) -> Result<(), Error>

/// Set timeout
pub fn set_timeout(&mut self, timeout: u32) -> Result<(), Error>

/// Set theme
pub fn set_theme(&mut self, theme: &str) -> Result<(), Error>

/// Set resolution
pub fn set_resolution(&mut self, resolution: &str) -> Result<(), Error>

/// Add kernel parameter
pub fn add_kernel_param(&mut self, param: &str) -> Result<(), Error>

/// Remove kernel parameter
pub fn remove_kernel_param(&mut self, param: &str) -> Result<(), Error>

/// Enable/disable secure boot
pub fn set_secure_boot(&mut self, enabled: bool) -> Result<(), Error>

/// Enable/disable quiet boot
pub fn set_quiet_boot(&mut self, enabled: bool) -> Result<(), Error>

/// Set serial console
pub fn set_serial_console(&mut self, console: &str) -> Result<(), Error>

/// Set custom config option
pub fn set_custom_config(&mut self, key: &str, value: &str) -> Result<(), Error>

/// Get kernel command line
pub fn get_kernel_cmdline(&self) -> String

/// Generate systemd-boot configuration
pub fn to_systemd_boot_config(&self) -> Result<String, Error>

/// Generate GRUB configuration
pub fn to_grub_config(&self) -> Result<String, Error>

/// Generate syslinux configuration
pub fn to_syslinux_config(&self) -> Result<String, Error>

/// Generate LILO configuration
pub fn to_lilo_config(&self) -> Result<String, Error>

/// Generate rEFInd configuration
pub fn to_refind_config(&self) -> Result<String, Error>

/// Generate direct boot configuration
pub fn to_direct_config(&self) -> Result<String, Error>

/// Generate configuration for current boot loader type
pub fn to_config(&self) -> Result<String, Error>

/// Save configuration to file
pub fn save_config(&self, path: &Path) -> Result<(), Error>

/// Load configuration from file
pub fn load_config(&mut self, path: &Path) -> Result<(), Error>

/// Install boot loader
pub fn install(&self) -> Result<(), Error>

/// Update boot loader configuration
pub fn update(&self) -> Result<(), Error>

/// Get boot loader status
pub fn get_status(&self) -> BootLoaderStatus

/// Export configuration
pub fn export_config(&self) -> Result<String, Error>

/// Import configuration
pub fn import_config(&mut self, content: &str) -> Result<(), Error>
```

### Boot Process Manager

```rust
/// Boot process manager
pub struct BootProcessManager {
    pub boot_entries: Vec<BootEntry>,
    pub boot_order: Vec<String>,
    pub boot_timeout: u32,
    pub default_entry: Option<String>,
    pub config: BootProcessConfig,
}

/// Boot process configuration
pub struct BootProcessConfig {
    pub boot_dir: PathBuf,
    pub esp_dir: Option<PathBuf>,
    pub initramfs_dir: PathBuf,
    pub kernel_params: Vec<String>,
    pub default_kernel: Option<String>,
    pub fallback_kernel: Option<String>,
    pub secure_boot: bool,
    pub debug_boot: bool,
    pub verbose_boot: bool,
}

/// Create boot process manager
pub fn new(config: BootProcessConfig) -> Result<BootProcessManager, Error>

/// Initialize boot process manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Add boot entry
pub fn add_boot_entry(&mut self, entry: BootEntry) -> Result<(), Error>

/// Remove boot entry
pub fn remove_boot_entry(&mut self, title: &str) -> Result<(), Error>

/// Set boot order
pub fn set_boot_order(&mut self, order: Vec<String>) -> Result<(), Error>

/// Get boot order
pub fn get_boot_order(&self) -> Vec<String>

/// Set default entry
pub fn set_default_entry(&mut self, title: &str) -> Result<(), Error>

/// Get default entry
pub fn get_default_entry(&self) -> Option<&BootEntry>

/// Set boot timeout
pub fn set_boot_timeout(&mut self, timeout: u32) -> Result<(), Error>

/// Get boot timeout
pub fn get_boot_timeout(&self) -> u32

/// Scan for boot entries
pub fn scan_boot_entries(&mut self) -> Result<Vec<BootEntry>, Error>

/// Generate boot configuration
pub fn generate_boot_config(&self) -> Result<String, Error>

/// Install boot loader
pub fn install_boot_loader(&self) -> Result<(), Error>

/// Update boot loader
pub fn update_boot_loader(&self) -> Result<(), Error>

/// Get boot status
pub fn get_boot_status(&self) -> BootStatus

/// Export boot configuration
pub fn export_boot_config(&self) -> Result<String, Error>

/// Import boot configuration
pub fn import_boot_config(&mut self, content: &str) -> Result<(), Error>
```

### Kernel Manager

```rust
/// Kernel manager
pub struct KernelManager {
    pub kernels: HashMap<String, Kernel>,
    pub modules: HashMap<String, KernelModule>,
    pub config: KernelConfig,
}

/// Kernel information
pub struct Kernel {
    pub name: String,
    pub version: String,
    pub path: PathBuf,
    pub modules: Vec<String>,
    pub parameters: Vec<String>,
    pub dependencies: Vec<String>,
    pub is_current: bool,
    pub is_fallback: bool,
}

/// Kernel module
pub struct KernelModule {
    pub name: String,
    pub version: String,
    pub path: PathBuf,
    pub dependencies: Vec<String>,
    pub parameters: Vec<String>,
    pub is_loaded: bool,
    pub is_blacklisted: bool,
}

/// Kernel configuration
pub struct KernelConfig {
    pub kernel_dir: PathBuf,
    pub module_dir: PathBuf,
    pub default_kernel: Option<String>,
    pub fallback_kernel: Option<String>,
    pub kernel_params: Vec<String>,
    pub module_blacklist: Vec<String>,
}

/// Create kernel manager
pub fn new(config: KernelConfig) -> Result<KernelManager, Error>

/// Initialize kernel manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Add kernel
pub fn add_kernel(&mut self, kernel: Kernel) -> Result<(), Error>

/// Remove kernel
pub fn remove_kernel(&mut self, name: &str) -> Result<(), Error>

/// Get kernel
pub fn get_kernel(&self, name: &str) -> Option<&Kernel>

/// List kernels
pub fn list_kernels(&self) -> Vec<&Kernel>

/// Add module
pub fn add_module(&mut self, module: KernelModule) -> Result<(), Error>

/// Remove module
pub fn remove_module(&mut self, name: &str) -> Result<(), Error>

/// Get module
pub fn get_module(&self, name: &str) -> Option<&KernelModule>

/// List modules
pub fn list_modules(&self) -> Vec<&KernelModule>

/// Load module
pub fn load_module(&mut self, name: &str) -> Result<(), Error>

/// Unload module
pub fn unload_module(&mut self, name: &str) -> Result<(), Error>

/// Blacklist module
pub fn blacklist_module(&mut self, name: &str) -> Result<(), Error>

/// Unblacklist module
pub fn unblacklist_module(&mut self, name: &str) -> Result<(), Error>

/// Set default kernel
pub fn set_default_kernel(&mut self, name: &str) -> Result<(), Error>

/// Set fallback kernel
pub fn set_fallback_kernel(&mut self, name: &str) -> Result<(), Error>

/// Add kernel parameter
pub fn add_kernel_param(&mut self, param: &str) -> Result<(), Error>

/// Remove kernel parameter
pub fn remove_kernel_param(&mut self, param: &str) -> Result<(), Error>

/// Scan for kernels
pub fn scan_kernels(&mut self) -> Result<Vec<Kernel>, Error>

/// Scan for modules
pub fn scan_modules(&mut self) -> Result<Vec<KernelModule>, Error>

/// Get kernel statistics
pub fn get_statistics(&self) -> KernelStatistics
```

## Configuration

### Boot Loader Configuration

```rust
/// Boot loader configuration
pub struct BootLoaderConfig {
    pub boot_dir: PathBuf,
    pub esp_dir: Option<PathBuf>,
    pub initramfs_dir: PathBuf,
    pub kernel_dir: PathBuf,
    pub module_dir: PathBuf,
    pub default_kernel: Option<String>,
    pub fallback_kernel: Option<String>,
    pub kernel_params: Vec<String>,
    pub module_blacklist: Vec<String>,
    pub boot_timeout: u32,
    pub default_entry: Option<String>,
    pub theme: Option<String>,
    pub resolution: Option<String>,
    pub secure_boot: bool,
    pub debug_boot: bool,
    pub verbose_boot: bool,
    pub serial_console: Option<String>,
}

/// Boot process configuration
pub struct BootProcessConfig {
    pub boot_dir: PathBuf,
    pub esp_dir: Option<PathBuf>,
    pub initramfs_dir: PathBuf,
    pub kernel_dir: PathBuf,
    pub module_dir: PathBuf,
    pub kernel_params: Vec<String>,
    pub default_kernel: Option<String>,
    pub fallback_kernel: Option<String>,
    pub secure_boot: bool,
    pub debug_boot: bool,
    pub verbose_boot: bool,
}

/// Kernel configuration
pub struct KernelConfig {
    pub kernel_dir: PathBuf,
    pub module_dir: PathBuf,
    pub default_kernel: Option<String>,
    pub fallback_kernel: Option<String>,
    pub kernel_params: Vec<String>,
    pub module_blacklist: Vec<String>,
    pub kernel_version: String,
    pub kernel_architecture: String,
    pub kernel_modules: Vec<String>,
}
```

## Usage Examples

### Basic Boot Loader Setup

```rust
use sigmaos_boot::BootLoaderManager;
use sigmaos_boot::config::{BootLoaderConfig, BootLoaderType};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create boot loader manager
    let mut manager = BootLoaderManager::new()?;
    manager.initialize()?;
    
    // Add systemd-boot configuration
    let config = BootLoaderConfig::new(BootLoaderType::SystemdBoot)
        .default_entry("sigmaos")
        .timeout(5)
        .theme("sigmaos-theme")
        .kernel_param("quiet")
        .kernel_param("loglevel=3");
    
    manager.add_config(config)?;
    
    // Set as active boot loader
    manager.set_active_boot_loader(BootLoaderType::SystemdBoot)?;
    
    // Update boot loader
    manager.update_active()?;
    
    println!("Boot loader configured successfully");
    
    Ok(())
}
```

### Kernel Entry Management

```rust
use sigmaos_boot::BootLoaderManager;
use sigmaos_boot::config::{BootEntry, KernelEntry};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut manager = BootLoaderManager::new()?;
    manager.initialize()?;
    
    // Create kernel entry
    let kernel = KernelEntry::new("Linux 6.1", "/boot/vmlinuz-linux")
        .initrd("/boot/initramfs-linux.img")
        .cmdline("root=/dev/sda1 quiet")
        .description("Linux kernel 6.1")
        .icon("linux.png")
        .default();
    
    let entry = BootEntry::new("Linux 6.1", kernel)
        .sort_order(10)
        .active(true);
    
    // Add kernel entry
    manager.add_kernel_entry(entry)?;
    
    // Set as default
    manager.set_default_entry("Linux 6.1")?;
    
    // Update boot loader
    manager.update_active()?;
    
    println!("Kernel entry added successfully");
    
    Ok(())
}
```

### Kernel Management

```rust
use sigmaos_boot::KernelManager;
use sigmaos_boot::config::{Kernel, KernelModule, KernelConfig};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create kernel manager
    let config = KernelConfig::default();
    let mut km = KernelManager::new(config)?;
    km.initialize()?;
    
    // Add kernel
    let kernel = Kernel::new("linux", "6.1.0")
        .path(PathBuf::from("/boot/vmlinuz-linux"))
        .modules(vec!["ext4".to_string(), "wifi".to_string()])
        .parameters(vec!["root=/dev/sda1".to_string()])
        .current(true);
    
    km.add_kernel(kernel)?;
    
    // Add kernel module
    let module = KernelModule::new("ext4", "6.1.0")
        .path(PathBuf::from("/lib/modules/6.1.0/kernel/fs/ext4.ko"))
        .dependencies(vec!["jbd2".to_string()])
        .parameters(vec!["commit=60".to_string()])
        .loaded(true);
    
    km.add_module(module)?;
    
    // Load module
    km.load_module("wifi")?;
    
    // Blacklist module
    km.blacklist_module("bad_module")?;
    
    println!("Kernel management completed");
    
    Ok(())
}
```

### Boot Process Management

```rust
use sigmaos_boot::BootProcessManager;
use sigmaos_boot::config::{BootProcessConfig, BootEntry, KernelEntry};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create boot process manager
    let config = BootProcessConfig::default();
    let mut bpm = BootProcessManager::new(config)?;
    bpm.initialize()?;
    
    // Scan for boot entries
    let entries = bpm.scan_boot_entries()?;
    
    for entry in entries {
        println!("Found boot entry: {}", entry.title);
    }
    
    // Set boot order
    bpm.set_boot_order(vec!["sigmaos".to_string(), "linux".to_string()])?;
    
    // Set default entry
    bpm.set_default_entry("sigmaos")?;
    
    // Generate boot configuration
    let config = bpm.generate_boot_config()?;
    println!("{}", config);
    
    println!("Boot process configured successfully");
    
    Ok(())
}
```

### Multi-Boot Setup

```rust
use sigmaos_boot::BootLoaderManager;
use sigmaos_boot::config::{BootLoaderType, BootEntry, KernelEntry};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut manager = BootLoaderManager::new()?;
    manager.initialize()?;
    
    // Add SigmaOS entry
    let sigmaos_kernel = KernelEntry::new("SigmaOS", "/boot/vmlinuz-sigmaos")
        .initrd("/boot/initramfs-sigmaos.img")
        .cmdline("root=/dev/sda1")
        .default();
    
    let sigmaos_entry = BootEntry::new("SigmaOS 1.0", sigmaos_kernel)
        .icon("sigmaos.png")
        .sort_order(10);
    
    manager.add_kernel_entry(sigmaos_entry)?;
    
    // Add Linux entry
    let linux_kernel = KernelEntry::new("Linux", "/boot/vmlinuz-linux")
        .initrd("/boot/initramfs-linux.img")
        .cmdline("root=/dev/sda2");
    
    let linux_entry = BootEntry::new("Linux 6.1", linux_kernel)
        .icon("linux.png")
        .sort_order(20);
    
    manager.add_kernel_entry(linux_entry)?;
    
    // Set default to SigmaOS
    manager.set_default_entry("SigmaOS 1.0")?;
    
    // Update boot loader
    manager.update_active()?;
    
    println!("Multi-boot configured successfully");
    
    Ok(())
}
```

## Best Practices

### Boot Loader Configuration

1. **Default Kernel**: Set a reliable default kernel
2. **Fallback Kernel**: Configure fallback kernel
3. **Boot Timeout**: Set appropriate boot timeout
4. **Kernel Parameters**: Use appropriate kernel parameters
5. **Secure Boot**: Enable secure boot when possible

### Kernel Management

1. **Module Loading**: Load only necessary modules
2. **Module Blacklisting**: Blacklist problematic modules
3. **Kernel Updates**: Update kernels regularly
4. **Backup Kernels**: Keep backup kernels available
5. **Testing**: Test kernel configurations

### Boot Process

1. **Boot Order**: Configure proper boot order
2. **Default Entry**: Set appropriate default entry
3. **Timeout**: Set reasonable boot timeout
4. **Debugging**: Enable debugging when needed
5. **Monitoring**: Monitor boot process

## Troubleshooting

### Common Issues

1. **Boot failures**: Check kernel and initramfs
2. **Boot loader not found**: Check boot loader installation
3. **Kernel panics**: Check kernel parameters and modules
4. **Module loading issues**: Check module dependencies
5. **Configuration errors**: Validate configuration files

### Debugging Tools

- **Boot logs**: Analyze boot logs
- **Kernel logs**: Check kernel messages
- **Boot loader menus**: Access boot loader menus
- **Rescue mode**: Use rescue mode for recovery
- **Live USB**: Use live USB for troubleshooting

## See Also

- [Kernel Management](kernel-management.md) - Kernel operations
- [Module Management](module-management.md) - Kernel modules
- [Boot Process](boot-process.md) - Boot process details
- [Secure Boot](Components/secure-boot.md) - Secure boot configuration
- [Boot Loader Types](boot-loader-types.md) - Boot loader comparison

---

*Last updated: $(date)*
*Version: 1.0.0*
