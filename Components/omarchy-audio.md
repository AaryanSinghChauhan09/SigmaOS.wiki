# SigmaOS-omarchy-audio

**Engine:** `audio_manager`  
**Category:** Utilities  
**Language:** `rust`

Audio manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-audio

## API surface

- struct `AudioDevice`
- struct `OmarchyAudio`
- enum `DeviceKind`
- enum `AudioError`
- fn `as_str()`
- fn `other()`
- fn `new()`
- fn `add_device()`
- fn `devices()`
- fn `default_device()`
- fn `set_volume()`
- fn `adjust_volume()`
- fn `get_volume()`
- fn `default_volume()`
- fn `set_mute()`
- fn `toggle_mute()`
- fn `default_muted()`
- fn `set_default()`
- fn `cycle_device()`
- fn `volume_step()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
