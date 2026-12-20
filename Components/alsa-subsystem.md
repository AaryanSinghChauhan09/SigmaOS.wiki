# SigmaOS-alsa-subsystem

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

ALSA kernel-interface access layer (aplay/amixer-style control) plus backend dispatch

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
