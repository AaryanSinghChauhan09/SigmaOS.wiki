# SigmaOS-alsa-subsystem

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

ALSA sound subsystem: PCM and control devices

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alsa-subsystem

## API surface

- struct `SoundCard`
- struct `PcmDevice`
- enum `StreamType`
- fn `parse_cards()`
- fn `parse_pcm()`
- fn `list_cards()`
- fn `list_pcm()`
- fn `mixer_get()`
- fn `mixer_set()`
- fn `find_backend()`
- fn `run_backend()`
