# SigmaOS-audio-tuner

**Engine:** `audio_tuner`  
**Category:** System Services  
**Language:** shell

audio tuner component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-audio-tuner

## API surface

- enum `TunerError`
- struct `AudioPreset`
- fn `new()`
- fn `with_bass()`
- fn `with_mid()`
- fn `with_treble()`
- fn `with_volume()`
- fn `with_description()`
- struct `TunerConfig`
- fn `add_preset()`
- fn `remove_preset()`
- fn `get_preset()`
- fn `set_current_preset()`
- fn `current_preset()`
- fn `list_presets()`
- fn `set_global_volume()`
- fn `toggle_mute()`
- fn `state_path()`
- fn `save_to()`
- fn `load_from()`
- fn `to_json()`
- fn `from_json()`
