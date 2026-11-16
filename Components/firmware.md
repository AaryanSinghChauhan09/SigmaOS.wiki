# SigmaOS-firmware

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Firmware component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-firmware

## API surface

- struct `BiosChecksum`
- struct `DbEntry`
- struct `TpmPcr`
- struct `NvAttributes`
- struct `TpmState`
- struct `UefiTable`
- struct `UefiProtocol`
- struct `FvBlock`
- struct `FirmwareVolume`
- enum `BiosRegion`
- enum `SecureBootState`
- enum `TpmVersion`
- enum `TpmError`
- fn `digest()`
- fn `new()`
- fn `nv_define()`
- fn `nv_read()`
- fn `nv_write()`
- fn `pcr_count()`
- fn `pcr_extend()`
- fn `pcr_extend_data()`
- fn `pcr_size()`
- fn `quote_pcrs()`
- fn `read_pcr()`
