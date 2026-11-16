# SigmaOS-iommu

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

IOMMU: device DMA isolation domains

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-iommu

## API surface

- struct `IommuItem`
- struct `Event`
- struct `Iommu`
- enum `IommuError`
- fn `add_event()`
- fn `add_iommu_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_iommu_item()`
- fn `iommu_item_count()`
- fn `new()`
