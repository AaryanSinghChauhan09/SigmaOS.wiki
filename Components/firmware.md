# SigmaOS-firmware

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Firmware component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-firmware

## API surface

- struct `Sysfs`
- struct `BiosInfo`
- fn `new()`
- fn `with_root()`
- fn `is_uefi()`
- fn `bios_info()`
- fn `microcode_version()`
- fn `efivars()`
- fn `secureboot_state()`
- fn `secureboot_raw()`
- fn `fwupd_present()`
- enum `BiosRegion`
- struct `BiosChecksum`
- struct `State`
- fn `start()`
- fn `stop()`
- struct `UefiTable`
- struct `UefiProtocol`
- enum `SecureBootState`
- struct `DbEntry`
- struct `FvBlock`
- struct `FirmwareVolume`
- fn `digest()`
- enum `TpmVersion`
- fn `pcr_size()`
- fn `pcr_count()`
- struct `TpmPcr`
- struct `NvAttributes`
- struct `TpmState`
- enum `TpmError`
- fn `read_pcr()`
- fn `pcr_extend()`
- fn `pcr_extend_data()`
- fn `nv_define()`
- fn `nv_write()`
- fn `nv_read()`
- fn `quote_pcrs()`
