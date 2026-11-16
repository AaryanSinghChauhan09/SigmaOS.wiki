# SigmaOS-drm-kms

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

DRM/KMS: kernel mode setting and atomic commits

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-drm-kms

## API surface

- struct `KmsObject`
- struct `Event`
- struct `DrmKms`
- enum `DrmKmsError`
- fn `add_event()`
- fn `add_kms_object()`
- fn `event_count()`
- fn `get_event()`
- fn `get_kms_object()`
- fn `kms_object_count()`
- fn `new()`
