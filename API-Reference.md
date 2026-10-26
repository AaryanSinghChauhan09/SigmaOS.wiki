# SigmaOS API Reference

This document provides API reference information for SigmaOS components.

## 📚 Overview

SigmaOS exposes APIs through various interfaces:
- Kernel system calls
- User-space libraries
- D-Bus interfaces
- Desktop portals
- Command-line tools

## 🔧 Kernel APIs

### System Calls

#### Process Management
```rust
// Create new process
fn sys_clone(flags: u64, child_stack: u64, ptid: u64, ctid: u64, tls: u64) -> Result<i32, Error>;

// Execute program
fn sys_execve(filename: *const u8, argv: *const *const u8, envp: *const *const u8) -> Result<(), Error>;

// Exit process
fn sys_exit(exit_code: i32) -> !;

// Wait for process
fn sys_wait4(pid: i32, wstatus: *mut i32, options: i32, rusage: *mut Rusage) -> Result<i32, Error>;
```

#### File Operations
```rust
// Open file
fn sys_open(filename: *const u8, flags: i32, mode: u32) -> Result<i32, Error>;

// Read from file
fn sys_read(fd: i32, buf: *mut u8, count: usize) -> Result<isize, Error>;

// Write to file
fn sys_write(fd: i32, buf: *const u8, count: usize) -> Result<isize, Error>;

// Close file
fn sys_close(fd: i32) -> Result<(), Error>;
```

#### Memory Management
```rust
// Map memory
fn sys_mmap(addr: u64, length: u64, prot: i32, flags: i32, fd: i32, offset: u64) -> Result<u64, Error>;

// Unmap memory
fn sys_munmap(addr: u64, length: u64) -> Result<(), Error>;

// Protect memory
fn sys_mprotect(addr: u64, length: u64, prot: i32) -> Result<(), Error>;
```

#### Network Operations
```rust
// Create socket
fn sys_socket(domain: i32, socket_type: i32, protocol: i32) -> Result<i32, Error>;

// Bind socket
fn sys_bind(fd: i32, addr: *const SockAddr, addrlen: u32) -> Result<(), Error>;

// Listen for connections
fn sys_listen(fd: i32, backlog: i32) -> Result<(), Error>;

// Accept connection
fn sys_accept(fd: i32, addr: *mut SockAddr, addrlen: *mut u32) -> Result<i32, Error>;
```

## 🖥️ Desktop APIs

### D-Bus Interfaces

#### Panel Interface
```xml
<interface name="org.sigmaos.Panel">
  <method name="AddWidget">
    <arg name="widget_id" type="s" direction="in"/>
    <arg name="position" type="i" direction="in"/>
  </method>
  <method name="RemoveWidget">
    <arg name="widget_id" type="s" direction="in"/>
  </method>
  <signal name="WidgetAdded">
    <arg name="widget_id" type="s"/>
  </signal>
</interface>
```

#### Launcher Interface
```xml
<interface name="org.sigmaos.Launcher">
  <method name="LaunchApplication">
    <arg name="app_id" type="s" direction="in"/>
  </method>
  <method name="SearchApplications">
    <arg name="query" type="s" direction="in"/>
    <arg name="results" type="as" direction="out"/>
  </method>
</interface>
```

### Desktop Portals

#### File Chooser Portal
```rust
// Open file dialog
fn open_file_dialog(parent_window: &str, title: &str, filters: &[FileFilter]) -> Result<Vec<String>, Error>;

// Save file dialog
fn save_file_dialog(parent_window: &str, title: &str, default_name: &str) -> Result<String, Error>;
```

#### Settings Portal
```rust
// Get setting
fn get_setting(schema: &str, key: &str) -> Result<Value, Error>;

// Set setting
fn set_setting(schema: &str, key: &str, value: Value) -> Result<(), Error>;
```

## 📦 Package Management APIs

### Package Manager API
```rust
// Install package
fn install_package(package_name: &str) -> Result<(), Error>;

// Remove package
fn remove_package(package_name: &str) -> Result<(), Error>;

// Update package
fn update_package(package_name: &str) -> Result<(), Error>;

// Search packages
fn search_packages(query: &str) -> Result<Vec<PackageInfo>, Error>;

// Get package info
fn get_package_info(package_name: &str) -> Result<PackageInfo, Error>;
```

### Repository API
```rust
// Add repository
fn add_repository(repo_url: &str, repo_name: &str) -> Result<(), Error>;

// Remove repository
fn remove_repository(repo_name: &str) -> Result<(), Error>;

// Update repositories
fn update_repositories() -> Result<(), Error>;

// List repositories
fn list_repositories() -> Result<Vec<RepositoryInfo>, Error>;
```

## 🔐 Security APIs

### Authentication API
```rust
// Authenticate user
fn authenticate(username: &str, password: &str) -> Result<bool, Error>;

// Check permission
fn check_permission(user_id: u32, permission: &str) -> Result<bool, Error>;

// Grant permission
fn grant_permission(user_id: u32, permission: &str) -> Result<(), Error>;

// Revoke permission
fn revoke_permission(user_id: u32, permission: &str) -> Result<(), Error>;
```

### Cryptography API
```rust
// Generate key pair
fn generate_key_pair(algorithm: &str) -> Result<(PublicKey, PrivateKey), Error>;

// Encrypt data
fn encrypt(data: &[u8], key: &PublicKey) -> Result<Vec<u8>, Error>;

// Decrypt data
fn decrypt(data: &[u8], key: &PrivateKey) -> Result<Vec<u8>, Error>;

// Sign data
fn sign(data: &[u8], key: &PrivateKey) -> Result<Signature, Error>;

// Verify signature
fn verify(data: &[u8], signature: &Signature, key: &PublicKey) -> Result<bool, Error>;
```

## 🎨 Graphics APIs

### Compositor API
```rust
// Create window
fn create_window(properties: WindowProperties) -> Result<WindowId, Error>;

// Destroy window
fn destroy_window(window_id: WindowId) -> Result<(), Error>;

// Configure window
fn configure_window(window_id: WindowId, config: WindowConfig) -> Result<(), Error>;

// Get window surface
fn get_window_surface(window_id: WindowId) -> Result<Surface, Error>;
```

### GPU API
```rust
// Initialize GPU
fn init_gpu(device_id: u32) -> Result<GpuContext, Error>;

// Create buffer
fn create_buffer(context: &GpuContext, size: usize) -> Result<BufferId, Error>;

// Upload data to GPU
fn upload_buffer(context: &GpuContext, buffer_id: BufferId, data: &[u8]) -> Result<(), Error>;

// Execute shader
fn execute_shader(context: &GpuContext, shader: &Shader, inputs: &[BufferId], outputs: &[BufferId]) -> Result<(), Error>;
```

## 🔊 Audio APIs

### Audio API
```rust
// Open audio device
fn open_audio_device(device_id: Option<u32>, config: AudioConfig) -> Result<AudioDevice, Error>;

// Close audio device
fn close_audio_device(device: &AudioDevice) -> Result<(), Error>;

// Write audio data
fn write_audio(device: &AudioDevice, data: &[f32]) -> Result<(), Error>;

// Read audio data
fn read_audio(device: &AudioDevice, buffer: &mut [f32]) -> Result<usize, Error>;
```

## 🌐 Network APIs

### Network Manager API
```rust
// Get network status
fn get_network_status() -> Result<NetworkStatus, Error>;

// Connect to network
fn connect_network(ssid: &str, password: Option<&str>) -> Result<(), Error>;

// Disconnect from network
fn disconnect_network() -> Result<(), Error>;

// Scan networks
fn scan_networks() -> Result<Vec<NetworkInfo>, Error>;
```

## 📊 System APIs

### System Monitor API
```rust
// Get CPU usage
fn get_cpu_usage() -> Result<CpuUsage, Error>;

// Get memory usage
fn get_memory_usage() -> Result<MemoryUsage, Error>;

// Get disk usage
fn get_disk_usage(path: &str) -> Result<DiskUsage, Error>;

// Get network statistics
fn get_network_stats() -> Result<NetworkStats, Error>;
```

### Power Management API
```rust
// Get battery status
fn get_battery_status() -> Result<BatteryStatus, Error>;

// Suspend system
fn suspend() -> Result<(), Error>;

// Hibernate system
fn hibernate() -> Result<(), Error>;

// Reboot system
fn reboot() -> Result<(), Error>;

// Shutdown system
fn shutdown() -> Result<(), Error>;
```

## 🔗 Command-Line Tools

### sigmaos-cli
```bash
# Package management
sigmaos-cli install <package>
sigmaos-cli remove <package>
sigmaos-cli update <package>
sigmaos-cli search <query>

# System management
sigmaos-cli service start <service>
sigmaos-cli service stop <service>
sigmaos-cli service status <service>

# Configuration
sigmaos-cli config get <key>
sigmaos-cli config set <key> <value>
```

### sigmaos-panel
```bash
# Panel management
sigmaos-panel add-widget <widget>
sigmaos-panel remove-widget <widget>
sigmaos-panel list-widgets
```

## 📝 Error Handling

All APIs use Rust's Result type for error handling:
```rust
pub enum Error {
    Io(std::io::Error),
    InvalidArgument(String),
    PermissionDenied,
    NotFound,
    AlreadyExists,
    // ... more error variants
}
```

## 🔗 Resources

- [Development](Development.md) - Development guide
- [Architecture](Architecture.md) - Architecture documentation
- [Contributing](Contributing.md) - Contribution guidelines

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
