# SigmaOS-hardware

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Hardware component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-hardware

## API surface

- struct `Device`
- struct `HardwareInventory`
- enum `DeviceClass`
- enum `HwError`
- trait `DeviceProbe`
- fn `add()`
- fn `attr_u64()`
- fn `by_class()`
- fn `cpu_count()`
- fn `cpu_path()`
- fn `get()`
- fn `has_driver()`
- fn `matches_modalias()`
- fn `net_dev_path()`
- fn `new()`
- fn `parse()`
- fn `pci_class()`
- fn `pci_dev_path()`
- fn `refresh()`
- fn `total_memory_bytes()`
- fn `unbound()`
