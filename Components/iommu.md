# SigmaOS-iommu

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

IOMMU: device DMA isolation domains

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-iommu

## API surface

- struct `IoMmuDomain`
- struct `Event`
- struct `Iommu`
- enum `IommuError`
- fn `add_event()`
- fn `add_io_mmu_domain()`
- fn `event_count()`
- fn `get_event()`
- fn `get_io_mmu_domain()`
- fn `io_mmu_domain_count()`
- fn `new()`
