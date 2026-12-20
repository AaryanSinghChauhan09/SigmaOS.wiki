# SigmaOS-asdcontrol-git

**Engine:** `asdcontrol`  
**Category:** Developer Tools  
**Language:** shell

ASD control via git-tracked config

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-asdcontrol-git

## API surface

- enum `AsdError`
- struct `DisplaySettings`
- fn `new()`
- fn `set_brightness()`
- fn `set_contrast()`
- struct `ConfigSnapshot`
- fn `add_device()`
- fn `diff()`
- struct `AsdController`
- fn `register_device()`
- fn `get_device()`
- fn `get_device_mut()`
- fn `commit_snapshot()`
- fn `rollback_to()`
- fn `history_len()`
- fn `devices()`
- fn `history()`
- fn `device_count()`
- fn `save_to()`
- fn `load_from()`
