# SigmaOS-alsa-subsystem

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

ALSA sound subsystem: PCM and control devices

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alsa-subsystem

## API surface

- struct `SoundCard`
- struct `Event`
- struct `AlsaSubsystem`
- enum `AlsaSubsystemError`
- fn `add_event()`
- fn `add_sound_card()`
- fn `event_count()`
- fn `get_event()`
- fn `get_sound_card()`
- fn `new()`
- fn `sound_card_count()`
