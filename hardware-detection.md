# Hardware Detection Component

## Overview

The SigmaOS Hardware Detection system provides comprehensive hardware probing and detection inspired by Arch Linux's `hwdetect` and `lshw` tools. It automatically detects and configures hardware components, loads appropriate kernel modules, and provides detailed hardware information.

## Architecture

### Design Principles

- **Automatic Detection**: Automatically detect all hardware components
- **Comprehensive Coverage**: Support for all major hardware types
- **Kernel Module Loading**: Automatically load required kernel modules
- **Detailed Information**: Provide comprehensive hardware details
- **Performance**: Fast and efficient hardware detection
- **Reliability**: Robust error handling and fallback mechanisms

### Hardware Detection Architecture

```
┌─────────────────────────────────────┐
│         Hardware Detection UI       │
├─────────────────────────────────────┤
│         Detection Interface         │
├─────────────────────────────────────┤
│         Hardware Detector Core      │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   CPU   │ │ Memory  │ │ Storage │ │
│  │Detector │ │Detector │ │Detector │ │
│  └─────────┘ └─────────┘ └─────────┘ │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │ Network │ │Graphics │ │  Audio  │ │
│  │Detector │ │Detector │ │Detector │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Kernel Module Loader        │
├─────────────────────────────────────┤
│         Hardware Information        │
└─────────────────────────────────────┘
```

## API Reference

### Hardware Detector

```rust
/// Hardware detector
pub struct HardwareDetector {
    pub cpus: Vec<CpuInfo>,
    pub memory: MemoryInfo,
    pub storage_devices: Vec<StorageInfo>,
    pub network_interfaces: Vec<NetworkInfo>,
    pub graphics_cards: Vec<GraphicsInfo>,
    pub audio_devices: Vec<AudioInfo>,
    pub input_devices: Vec<InputInfo>,
    pub usb_devices: Vec<UsbInfo>,
    pub pci_devices: Vec<PciInfo>,
    pub acpi_info: Option<AcpiInfo>,
    pub dmi_info: Option<DmiInfo>,
}

/// Create hardware detector
pub fn new() -> Result<HardwareDetector, Error>

/// Detect all hardware
pub fn detect_all(&mut self) -> Result<(), Error>

/// Detect CPU information
pub fn detect_cpu(&mut self) -> Result<(), Error>

/// Detect memory information
pub fn detect_memory(&mut self) -> Result<(), Error>

/// Detect storage devices
pub fn detect_storage(&mut self) -> Result<(), Error>

/// Detect network interfaces
pub fn detect_network(&mut self) -> Result<(), Error>

/// Detect graphics cards
pub fn detect_graphics(&mut self) -> Result<(), Error>

/// Detect audio devices
pub fn detect_audio(&mut self) -> Result<(), Error>

/// Detect input devices
pub fn detect_input(&mut self) -> Result<(), Error>

/// Detect USB devices
pub fn detect_usb(&mut self) -> Result<(), Error>

/// Detect PCI devices
pub fn detect_pci(&mut self) -> Result<(), Error>

/// Detect ACPI information
pub fn detect_acpi(&mut self) -> Result<(), Error>

/// Detect DMI information
pub fn detect_dmi(&mut self) -> Result<(), Error>
```

### CPU Information

```rust
/// CPU information
pub struct CpuInfo {
    pub vendor: String,
    pub model: String,
    pub family: String,
    pub model_name: String,
    pub stepping: String,
    pub microcode: String,
    pub flags: Vec<String>,
    pub bogomips: f64,
    pub cpu_mhz: f64,
    pub cache_size: u64,
    pub physical_id: u32,
    pub core_id: u32,
    pub cpu_cores: u32,
    pub siblings: u32,
    pub num_processors: u32,
    pub num_cpus: u32,
}

/// Get CPU information
pub fn get_cpu_info(cpu_index: usize) -> Option<&CpuInfo>

/// Get all CPUs
pub fn get_all_cpus(&self) -> Vec<&CpuInfo>

/// Get CPU count
pub fn get_cpu_count(&self) -> usize

/// Get total CPU cores
pub fn get_total_cores(&self) -> u32

/// Get CPU capabilities
pub fn get_cpu_capabilities(&self, cpu_index: usize) -> Vec<String>
```

### Memory Information

```rust
/// Memory information
pub struct MemoryInfo {
    pub total_memory: u64,
    pub free_memory: u64,
    pub used_memory: u64,
    pub cached_memory: u64,
    pub buffered_memory: u64,
    pub swap_total: u64,
    pub swap_free: u64,
    pub swap_used: u64,
    pub memory_type: String,
    pub memory_speed: u32,
    pub memory_channels: u32,
    pub memory_size: u64,
    pub ecc_enabled: bool,
    pub ecc_type: String,
}

/// Get memory information
pub fn get_memory_info(&self) -> &MemoryInfo

/// Get memory usage percentage
pub fn get_memory_usage_percent(&self) -> f64

/// Get swap usage percentage
pub fn get_swap_usage_percent(&self) -> f64

/// Get memory statistics
pub fn get_memory_statistics(&self) -> MemoryStatistics
```

### Storage Information

```rust
/// Storage device information
pub struct StorageInfo {
    pub device: String,
    pub model: String,
    pub serial: String,
    pub size: u64,
    pub interface: StorageInterface,
    pub partitions: Vec<PartitionInfo>,
    pub filesystem: Option<String>,
    pub mount_point: Option<String>,
    pub is_removable: bool,
    pub is_ssd: bool,
    pub rotational: bool,
    pub sectors: u64,
    pub sector_size: u32,
    pub read_speed: u64,
    pub write_speed: u64,
}

/// Storage interface types
pub enum StorageInterface {
    Sata,
    Nvme,
    Usb,
    Scsi,
    Ide,
    Mmc,
    Sd,
    Virtual,
}

/// Partition information
pub struct PartitionInfo {
    pub device: String,
    pub number: u32,
    pub size: u64,
    pub start_sector: u64,
    pub end_sector: u64,
    pub filesystem: Option<String>,
    pub mount_point: Option<String>,
    pub uuid: Option<String>,
    pub label: Option<String>,
    pub flags: Vec<String>,
}

/// Get storage devices
pub fn get_storage_devices(&self) -> Vec<&StorageInfo>

/// Get storage device by name
pub fn get_storage_device(&self, name: &str) -> Option<&StorageInfo>

/// Get total storage capacity
pub fn get_total_storage_capacity(&self) -> u64

/// Get used storage capacity
pub fn get_used_storage_capacity(&self) -> u64
```

### Network Information

```rust
/// Network interface information
pub struct NetworkInfo {
    pub name: String,
    pub mac_address: String,
    pub driver: String,
    pub firmware_version: String,
    pub bus_info: String,
    pub interface_type: InterfaceType,
    pub speed: u32,
    pub duplex: DuplexMode,
    pub operstate: OperState,
    pub ip_addresses: Vec<IpAddress>,
    pub ipv6_addresses: Vec<Ipv6Address>,
    pub gateway: Option<IpAddress>,
    pub dns_servers: Vec<IpAddress>,
    pub mtu: u32,
    pub wireless: bool,
    pub ssid: Option<String>,
    pub signal_strength: Option<i32>,
    pub frequency: Option<u32>,
    pub channel: Option<u32>,
    pub statistics: InterfaceStatistics,
}

/// Interface types
pub enum InterfaceType {
    Ethernet,
    Wifi,
    Bluetooth,
    Cellular,
    Loopback,
    Tunnel,
    Bridge,
    Bond,
    Vlan,
}

/// Duplex modes
pub enum DuplexMode {
    Full,
    Half,
    Unknown,
}

/// Operating states
pub enum OperState {
    Up,
    Down,
    Testing,
    Unknown,
    Dormant,
    LowerLayerDown,
}

/// Get network interfaces
pub fn get_network_interfaces(&self) -> Vec<&NetworkInfo>

/// Get network interface by name
pub fn get_network_interface(&self, name: &str) -> Option<&NetworkInfo>

/// Get wireless interfaces
pub fn get_wireless_interfaces(&self) -> Vec<&NetworkInfo>

/// Get active interfaces
pub fn get_active_interfaces(&self) -> Vec<&NetworkInfo>
```

### Graphics Information

```rust
/// Graphics card information
pub struct GraphicsInfo {
    pub vendor: String,
    pub model: String,
    pub device_id: String,
    pub vram_size: u64,
    pub driver: String,
    pub driver_version: String,
    pub bus_info: String,
    pub pci_id: String,
    pub capabilities: Vec<String>,
    pub resolutions: Vec<(u32, u32)>,
    pub refresh_rates: Vec<u32>,
    pub color_depth: u32,
    pub is_integrated: bool,
    pub is_discrete: bool,
    pub power_consumption: u32,
}

/// Get graphics cards
pub fn get_graphics_cards(&self) -> Vec<&GraphicsInfo>

/// Get primary graphics card
pub fn get_primary_graphics_card(&self) -> Option<&GraphicsInfo>

/// Get graphics capabilities
pub fn get_graphics_capabilities(&self) -> Vec<String>
```

### Audio Information

```rust
/// Audio device information
pub struct AudioInfo {
    pub name: String,
    pub driver: String,
    pub card_id: String,
    pub codec: String,
    pub channels: u32,
    pub sample_rate: u32,
    pub bit_depth: u32,
    pub capabilities: Vec<String>,
    pub is_primary: bool,
    pub is_hdmi: bool,
    pub is_usb: bool,
}

/// Get audio devices
pub fn get_audio_devices(&self) -> Vec<&AudioInfo>

/// Get primary audio device
pub fn get_primary_audio_device(&self) -> Option<&AudioInfo>

/// Get audio capabilities
pub fn get_audio_capabilities(&self) -> Vec<String>
```

### Input Information

```rust
/// Input device information
pub struct InputInfo {
    pub name: String,
    pub driver: String,
    pub device_path: PathBuf,
    pub input_type: InputType,
    pub capabilities: Vec<String>,
    pub is_keyboard: bool,
    pub is_mouse: bool,
    pub is_touchpad: bool,
    pub is_touchscreen: bool,
    pub is_tablet: bool,
    pub is_joystick: bool,
    pub is_gamepad: bool,
}

/// Input device types
pub enum InputType {
    Keyboard,
    Mouse,
    Touchpad,
    Touchscreen,
    Tablet,
    Joystick,
    Gamepad,
    Other,
}

/// Get input devices
pub fn get_input_devices(&self) -> Vec<&InputInfo>

/// Get keyboards
pub fn get_keyboards(&self) -> Vec<&InputInfo>

/// Get mice
pub fn get_mice(&self) -> Vec<&InputInfo>
```

### USB Information

```rust
/// USB device information
pub struct UsbInfo {
    pub device_id: String,
    pub vendor: String,
    pub product: String,
    pub serial: String,
    pub device_class: String,
    pub device_subclass: String,
    pub device_protocol: String,
    pub speed: UsbSpeed,
    pub max_power: u32,
    pub is_hub: bool,
    pub is_root_hub: bool,
    pub port_count: u32,
    pub connected_devices: Vec<String>,
}

/// USB speed types
pub enum UsbSpeed {
    Low,
    Full,
    High,
    SuperSpeed,
    SuperSpeedPlus,
}

/// Get USB devices
pub fn get_usb_devices(&self) -> Vec<&UsbInfo>

/// Get USB hubs
pub fn get_usb_hubs(&self) -> Vec<&UsbInfo>

/// Get USB devices by class
pub fn get_usb_devices_by_class(&self, class: &str) -> Vec<&UsbInfo>
```

### PCI Information

```rust
/// PCI device information
pub struct PciInfo {
    pub vendor_id: String,
    pub device_id: String,
    pub subsystem_vendor_id: String,
    pub subsystem_device_id: String,
    pub class_code: String,
    pub revision: String,
    pub irq: u32,
    pub base_addresses: Vec<u64>,
    pub size: u64,
    pub device_path: PathBuf,
    pub driver: Option<String>,
    pub driver_module: Option<String>,
    pub is_bridge: bool,
    pub is_vga: bool,
    pub is_audio: bool,
    pub is_network: bool,
    pub is_storage: bool,
}

/// Get PCI devices
pub fn get_pci_devices(&self) -> Vec<&PciInfo>

/// Get PCI devices by class
pub fn get_pci_devices_by_class(&self, class_code: &str) -> Vec<&PciInfo>

/// Get PCI devices by driver
pub fn get_pci_devices_by_driver(&self, driver: &str) -> Vec<&PciInfo>
```

### ACPI Information

```rust
/// ACPI information
pub struct AcpiInfo {
    pub acpi_version: String,
    pub tables: Vec<AcpiTable>,
    pub thermal_zones: Vec<ThermalZone>,
    pub batteries: Vec<Battery>,
    pub power_supply: Vec<PowerSupply>,
}

/// ACPI table information
pub struct AcpiTable {
    pub signature: String,
    pub oem_id: String,
    pub oem_table_id: String,
    pub oem_revision: u32,
    pub creator_id: String,
    pub creator_revision: u32,
}

/// Thermal zone information
pub struct ThermalZone {
    pub name: String,
    pub temperature: i32,
    pub trip_points: Vec<TripPoint>,
}

/// Battery information
pub struct Battery {
    pub name: String,
    pub status: BatteryStatus,
    pub capacity: u32,
    pub voltage: u32,
    pub current: u32,
    pub power: u32,
    pub time_remaining: Option<u32>,
    pub technology: String,
    pub manufacturer: String,
    pub model: String,
    pub serial: String,
}

/// Get ACPI information
pub fn get_acpi_info(&self) -> Option<&AcpiInfo>
```

### DMI Information

```rust
/// DMI/SMBIOS information
pub struct DmiInfo {
    pub bios_vendor: String,
    pub bios_version: String,
    pub bios_date: String,
    pub system_manufacturer: String,
    pub system_product_name: String,
    pub system_version: String,
    pub system_serial: String,
    pub system_uuid: String,
    pub board_manufacturer: String,
    pub board_product_name: String,
    pub board_version: String,
    pub board_serial: String,
    pub chassis_manufacturer: String,
    pub chassis_type: String,
    pub chassis_version: String,
    pub chassis_serial: String,
    pub processors: Vec<ProcessorInfo>,
    pub memory_devices: Vec<MemoryDevice>,
}

/// Get DMI information
pub fn get_dmi_info(&self) -> Option<&DmiInfo>
```

### Kernel Module Loading

```rust
/// Module loader
pub struct ModuleLoader {
    pub loaded_modules: Vec<String>,
    pub module_dependencies: HashMap<String, Vec<String>>,
    pub blacklist: Vec<String>,
}

/// Load kernel module
pub fn load_module(&mut self, module_name: &str) -> Result<(), Error>

/// Unload kernel module
pub fn unload_module(&mut self, module_name: &str) -> Result<(), Error>

/// Get module information
pub fn get_module_info(&self, module_name: &str) -> Option<ModuleInfo>

/// Check if module is loaded
pub fn is_module_loaded(&self, module_name: &str) -> bool

/// Get module dependencies
pub fn get_module_dependencies(&self, module_name: &str) -> Vec<String>

/// Load modules for hardware
pub fn load_modules_for_hardware(&mut self) -> Result<(), Error>
```

## Configuration

### Hardware Detection Configuration

```rust
/// Hardware detection configuration
pub struct HardwareConfig {
    pub detect_all: bool,
    pub detect_cpu: bool,
    pub detect_memory: bool,
    pub detect_storage: bool,
    pub detect_network: bool,
    pub detect_graphics: bool,
    pub detect_audio: bool,
    pub detect_input: bool,
    pub detect_usb: bool,
    pub detect_pci: bool,
    pub detect_acpi: bool,
    pub detect_dmi: bool,
    pub load_modules: bool,
    pub verbose: bool,
    pub timeout: u32,
}
```

## Usage Examples

### Basic Hardware Detection

```rust
use sigmaos_hw::HardwareDetector;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create hardware detector
    let mut detector = HardwareDetector::new()?;
    
    // Detect all hardware
    detector.detect_all()?;
    
    // Get CPU information
    for cpu in detector.cpus {
        println!("CPU: {} {}", cpu.vendor, cpu.model_name);
        println!("  Cores: {}", cpu.cpu_cores);
        println!("  Frequency: {:.2} MHz", cpu.cpu_mhz);
    }
    
    // Get memory information
    let memory = detector.memory;
    println!("Memory: {} GB total, {} GB free", memory.total_memory / (1024*1024*1024), memory.free_memory / (1024*1024*1024));
    
    // Get storage devices
    for device in detector.storage_devices {
        println!("Storage: {} ({} GB)", device.model, device.size / (1024*1024*1024));
        println!("  Interface: {:?}", device.interface);
    }
    
    Ok(())
}
```

### Network Interface Detection

```rust
use sigmaos_hw::HardwareDetector;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut detector = HardwareDetector::new()?;
    detector.detect_network()?;
    
    // Get network interfaces
    for interface in detector.network_interfaces {
        println!("Interface: {}", interface.name);
        println!("  MAC: {}", interface.mac_address);
        println!("  Driver: {}", interface.driver);
        println!("  Type: {:?}", interface.interface_type);
        println!("  Status: {:?}", interface.operstate);
        println!("  Speed: {} Mbps", interface.speed);
        
        if interface.wireless {
            println!("  Wireless: SSID={:?}, Signal={}dBm", interface.ssid, interface.signal_strength.unwrap_or(0));
        }
    }
    
    Ok(())
}
```

### Graphics Card Detection

```rust
use sigmaos_hw::HardwareDetector;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut detector = HardwareDetector::new()?;
    detector.detect_graphics()?;
    
    // Get graphics cards
    for gpu in detector.graphics_cards {
        println!("GPU: {} {}", gpu.vendor, gpu.model);
        println!("  VRAM: {} MB", gpu.vram_size / (1024*1024));
        println!("  Driver: {}", gpu.driver);
        println!("  Driver Version: {}", gpu.driver_version);
        println!("  Integrated: {}", gpu.is_integrated);
        println!("  Discrete: {}", gpu.is_discrete);
        println!("  Capabilities: {:?}", gpu.capabilities);
    }
    
    Ok(())
}
```

### Kernel Module Loading

```rust
use sigmaos_hw::HardwareDetector;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut detector = HardwareDetector::new()?;
    
    // Detect hardware and load modules
    detector.detect_all()?;
    
    // Load modules for detected hardware
    detector.module_loader.load_modules_for_hardware()?;
    
    // Check loaded modules
    for module in detector.module_loader.loaded_modules {
        println!("Loaded module: {}", module);
    }
    
    Ok(())
}
```

### System Information

```rust
use sigmaos_hw::HardwareDetector;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut detector = HardwareDetector::new()?;
    detector.detect_all()?;
    
    // Get system summary
    println!("System Information:");
    println!("  CPUs: {}", detector.cpus.len());
    println!("  Total Memory: {} GB", detector.memory.total_memory / (1024*1024*1024));
    println!("  Storage Devices: {}", detector.storage_devices.len());
    println!("  Network Interfaces: {}", detector.network_interfaces.len());
    println!("  Graphics Cards: {}", detector.graphics_cards.len());
    println!("  Audio Devices: {}", detector.audio_devices.len());
    println!("  Input Devices: {}", detector.input_devices.len());
    println!("  USB Devices: {}", detector.usb_devices.len());
    println!("  PCI Devices: {}", detector.pci_devices.len());
    
    if let Some(dmi) = &detector.dmi_info {
        println!("\nSystem Details:");
        println!("  Manufacturer: {}", dmi.system_manufacturer);
        println!("  Product: {}", dmi.system_product_name);
        println!("  Serial: {}", dmi.system_serial);
        println!("  UUID: {}", dmi.system_uuid);
    }
    
    Ok(())
}
```

## Best Practices

### Hardware Detection

1. **Detect Early**: Detect hardware early in the boot process
2. **Load Modules**: Automatically load required kernel modules
3. **Handle Failures**: Gracefully handle detection failures
4. **Cache Results**: Cache detection results for performance
5. **Update Regularly**: Re-detect hardware when needed

### Module Loading

1. **Minimal Modules**: Load only necessary modules
2. **Dependency Order**: Load modules in correct order
3. **Error Handling**: Handle module loading failures
4. **Blacklist**: Maintain module blacklist
5. **Monitor**: Monitor module loading for issues

### Information Gathering

1. **Comprehensive**: Gather all relevant hardware information
2. **Accurate**: Ensure information is accurate and up-to-date
3. **Secure**: Protect sensitive hardware information
4. **Efficient**: Optimize detection for performance
5. **Documented**: Document all detected information

## Troubleshooting

### Common Issues

1. **Hardware not detected**: Check drivers and kernel modules
2. **Module loading fails**: Check module dependencies and signatures
3. **Incomplete information**: Check permissions and access rights
4. **Performance issues**: Optimize detection algorithms
5. **Detection errors**: Check hardware compatibility

### Debugging Tools

- **lspci**: List PCI devices
- **lsusb**: List USB devices
- **lshw**: List hardware information
- **dmesg**: Check kernel messages
- **lsmod**: List loaded modules

## See Also

- [Kernel Modules](Components/kernel-modules.md) - Module management
- [Device Drivers](device-drivers.md) - Driver development
- [Hardware Configuration](hardware-configuration.md) - Hardware setup
- [System Information](system-information.md) - System details
- [Performance Monitoring](performance-monitoring.md) - System performance

---

*Last updated: $(date)*
*Version: 1.0.0*
