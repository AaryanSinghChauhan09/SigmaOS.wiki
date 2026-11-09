# File System Component

## Overview

The SigmaOS File System provides comprehensive storage management inspired by Arch Linux's filesystem tools. It supports multiple filesystem types, mount management, and storage operations while maintaining simplicity and reliability.

## Architecture

### Design Principles

- **Reliability**: Data integrity and fault tolerance
- **Performance**: Optimized for speed and efficiency
- **Flexibility**: Support for multiple filesystem types
- **Transparency**: All operations are visible and understandable
- **User Control**: Users have full control over storage
- **Security**: File permissions and access control

### File System Architecture

```
┌─────────────────────────────────────┐
│         File System Applications    │
├─────────────────────────────────────┤
│         File System Services        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   VFS   │ │  Mount  │ │   I/O   │ │
│  │         │ │ Manager │ │ Scheduler│ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Filesystem Drivers          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   ext4  │ │   xfs   │ │  btrfs  │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Block Device Layer          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   SATA  │ │   NVMe  │ │   USB   │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
```

## API Reference

### File System Manager

```rust
/// File system manager
pub struct FilesystemManager {
    pub mounts: HashMap<String, MountEntry>,
    pub filesystems: HashMap<String, FilesystemType>,
    pub fstab: Fstab,
    pub mount_options: MountOptions,
}

/// Create file system manager
pub fn new() -> Result<FilesystemManager, Error>

/// Initialize file system manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Get mount points
pub fn get_mounts(&self) -> Vec<&MountEntry>

/// Get mount point by path
pub fn get_mount_by_path(&self, path: &Path) -> Option<&MountEntry>

/// Mount filesystem
pub fn mount(&mut self, device: &str, mount_point: &Path, fstype: FilesystemType, options: MountOptions) -> Result<(), Error>

/// Unmount filesystem
pub fn unmount(&mut self, mount_point: &Path, force: bool) -> Result<(), Error>

/// Mount all filesystems
pub fn mount_all(&mut self) -> Result<Vec<String>, Error>

/// Unmount all filesystems
pub fn unmount_all(&mut self) -> Result<Vec<String>, Error>
```

### Mount Entry

```rust
/// Mount entry
pub struct MountEntry {
    pub device: String,
    pub mount_point: PathBuf,
    pub filesystem: FilesystemType,
    pub options: MountOptions,
    pub uuid: Option<String>,
    pub label: Option<String>,
    pub is_readonly: bool,
    pub is_system: bool,
    pub dump: u32,
    pub pass_number: u32,
}

/// Filesystem types
pub enum FilesystemType {
    Ext2,
    Ext3,
    Ext4,
    Xfs,
    Btrfs,
    F2fs,
    Ntfs,
    Vfat,
    Exfat,
    Swap,
    Tmpfs,
    Proc,
    Sysfs,
    Devtmpfs,
    Cgroup,
    Cgroup2,
    Overlayfs,
    Zfs,
    Nfs,
    Cifs,
}

/// Mount options
pub struct MountOptions {
    pub read_only: bool,
    pub noexec: bool,
    pub nosuid: bool,
    pub nodev: bool,
    pub noatime: bool,
    pub relatime: bool,
    pub strictatime: bool,
    pub sync: bool,
    pub async: bool,
    pub dirsync: bool,
    pub discard: bool,
    pub compress: Option<String>,
    pub subvol: Option<String>,
    pub custom_options: HashMap<String, String>,
}
```

### Fstab Management

```rust
/// Fstab entry
pub struct FstabEntry {
    pub device: String,
    pub mount_point: PathBuf,
    pub filesystem: FilesystemType,
    pub options: MountOptions,
    pub dump: u32,
    pub pass_number: u32,
}

/// Fstab manager
pub struct Fstab {
    pub path: PathBuf,
    pub entries: Vec<FstabEntry>,
}

/// Load fstab
pub fn load(&mut self) -> Result<(), Error>

/// Save fstab
pub fn save(&self) -> Result<(), Error>

/// Add fstab entry
pub fn add_entry(&mut self, entry: FstabEntry) -> Result<(), Error>

/// Remove fstab entry
pub fn remove_entry(&mut self, mount_point: &Path) -> Result<(), Error>

/// Get fstab entry
pub fn get_entry(&self, mount_point: &Path) -> Option<&FstabEntry>
```

### Filesystem Operations

```rust
/// Create filesystem
pub fn mkfs(device: &str, fstype: FilesystemType, options: MkfsOptions) -> Result<(), Error>

/// Check filesystem
pub fn fsck(device: &str, fstype: FilesystemType, options: FsckOptions) -> Result<(), Error>

/// Resize filesystem
pub fn resize(device: &str, fstype: FilesystemType, new_size: u64, options: ResizeOptions) -> Result<(), Error>

/// Get filesystem usage
pub fn get_usage(mount_point: &Path) -> Result<FilesystemUsage, Error>

/// Format filesystem
pub fn format(device: &str, fstype: FilesystemType, options: FormatOptions) -> Result<(), Error>
```

### Block Device Management

```rust
/// Block device
pub struct BlockDevice {
    pub name: String,
    pub size: u64,
    pub model: String,
    pub serial: String,
    pub interface: BlockInterface,
    pub partitions: Vec<Partition>,
}

/// Block interface types
pub enum BlockInterface {
    Sata,
    Nvme,
    Usb,
    Scsi,
    Ide,
    Virtual,
}

/// Partition information
pub struct Partition {
    pub device: String,
    pub number: u32,
    pub size: u64,
    pub start_sector: u64,
    pub end_sector: u64,
    pub filesystem: Option<FilesystemType>,
    pub uuid: Option<String>,
    pub label: Option<String>,
}

/// List block devices
pub fn list_devices() -> Result<Vec<BlockDevice>, Error>

/// Get device information
pub fn get_device_info(device: &str) -> Result<BlockDevice, Error>

/// List partitions
pub fn list_partitions(device: &str) -> Result<Vec<Partition>, Error>
```

## Configuration

### Filesystem Configuration

```rust
/// Filesystem configuration
pub struct FilesystemConfig {
    pub fstab_path: PathBuf,
    pub default_fstype: FilesystemType,
    pub mount_options: MountOptions,
    pub automount: bool,
    pub fsck_on_boot: bool,
    pub mount_timeout: u32,
}

/// Mount options configuration
pub struct MountOptionsConfig {
    pub default_options: Vec<String>,
    pub allowed_options: Vec<String>,
    pub security_options: Vec<String>,
    pub performance_options: Vec<String>,
}
```

## Usage Examples

### Basic Filesystem Operations

```rust
use sigmaos_fs::FilesystemManager;
use sigmaos_fs::config::{FilesystemType, MountOptions};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create filesystem manager
    let mut fs_manager = FilesystemManager::new()?;
    fs_manager.initialize()?;
    
    // Get mount points
    let mounts = fs_manager.get_mounts();
    for mount in mounts {
        println!("Mount: {} -> {}", mount.device, mount.mount_point.display());
        println!("  Type: {:?}", mount.filesystem);
        println!("  Options: {:?}", mount.options);
    }
    
    // Mount a filesystem
    let options = MountOptions::new()
        .rw()
        .relatime()
        .noexec()
        .nosuid();
    
    fs_manager.mount("/dev/sda1", Path::new("/mnt/data"), FilesystemType::Ext4, options)?;
    
    println!("Filesystem mounted successfully");
    
    Ok(())
}
```

### Filesystem Creation

```rust
use sigmaos_fs::{mkfs, MkfsOptions};
use sigmaos_fs::config::FilesystemType;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create ext4 filesystem
    let options = MkfsOptions::new()
        .label("data")
        .block_size(4096)
        .inode_size(256);
    
    mkfs("/dev/sda1", FilesystemType::Ext4, options)?;
    
    println!("Filesystem created successfully");
    
    Ok(())
}
```

### Filesystem Checking

```rust
use sigmaos_fs::{fsck, FsckOptions};
use sigmaos_fs::config::FilesystemType;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Check filesystem
    let options = FsckOptions::new()
        .auto_repair(true)
        .verbose(true);
    
    fsck("/dev/sda1", FilesystemType::Ext4, options)?;
    
    println!("Filesystem check completed");
    
    Ok(())
}
```

### Mount Management

```rust
use sigmaos_fs::FilesystemManager;
use sigmaos_fs::config::{MountOptions, FilesystemType};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut fs_manager = FilesystemManager::new()?;
    fs_manager.initialize()?;
    
    // Mount all filesystems from fstab
    let mounted = fs_manager.mount_all()?;
    println!("Mounted filesystems: {:?}", mounted);
    
    // Get filesystem usage
    for mount_point in ["/", "/home", "/var", "/tmp"] {
        if let Ok(usage) = fs_manager.get_usage(Path::new(mount_point)) {
            println!("{}: {} used, {} total", mount_point, usage.used, usage.total);
        }
    }
    
    Ok(())
}
```

### Block Device Management

```rust
use sigmaos_fs::{list_devices, get_device_info};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // List all block devices
    let devices = list_devices()?;
    
    for device in devices {
        println!("Device: {}", device.name);
        println!("  Model: {}", device.model);
        println!("  Size: {} GB", device.size / (1024 * 1024 * 1024));
        println!("  Interface: {:?}", device.interface);
        
        // List partitions
        let partitions = device.partitions;
        for partition in partitions {
            println!("  Partition {}: {} ({} GB)", partition.number, partition.device, partition.size / (1024 * 1024 * 1024));
        }
    }
    
    Ok(())
}
```

## Best Practices

### Filesystem Selection

1. **ext4**: Good general-purpose filesystem
2. **xfs**: Good for large files and high performance
3. **btrfs**: Good for snapshots and data integrity
4. **ntfs**: Windows compatibility
5. **vfat**: USB drives and EFI system partition

### Mount Options

1. **relatime**: Good balance of performance and correctness
2. **noexec**: Prevents execution from mount point
3. **nosuid**: Prevents setuid/setgid bits
4. **nodev**: Prevents device file creation
5. **discard**: Enable TRIM for SSDs

### Security

1. **File permissions**: Use proper permissions
2. **Mount options**: Use security-focused options
3. **Encryption**: Use encrypted filesystems for sensitive data
4. **Backups**: Regular backups of important data
5. **Monitoring**: Monitor filesystem health

## Troubleshooting

### Common Issues

1. **Filesystem not mounting**: Check device, filesystem type, and permissions
2. **Disk full**: Check usage and clean up files
3. **Filesystem corruption**: Run filesystem check
4. **Permission denied**: Check file permissions and ownership
5. **Slow performance**: Check mount options and disk health

### Debugging Tools

- **df**: Show filesystem usage
- **du**: Show directory usage
- **mount**: Show mount points
- **fsck**: Check filesystem integrity
- **smartctl**: Check disk health

## See Also

- [Mount Management](mount-management.md) - Mount operations
- [Filesystem Types](filesystem-types.md) - Filesystem comparison
- [Storage Management](storage-management.md) - Storage configuration
- [File Permissions](file-permissions.md) - Permission management
- [Backup Systems](backup-systems.md) - Data backup

---

*Last updated: $(date)*
*Version: 1.0.0*
