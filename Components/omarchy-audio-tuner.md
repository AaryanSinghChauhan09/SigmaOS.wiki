# SigmaOS-omarchy-audio-tuner

**Engine:** `audio_tuner`  
**Category:** System Services  
**Language:** unknown

Omarchy audio tuner component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-audio-tuner

## API surface

- struct `EqBand`
- struct `TunerPreset`
- struct `TunerState`
- struct `OmarchyAudioTuner`
- enum `TunerError`
- fn `new()`
- fn `labeled()`
- fn `state()`
- fn `presets()`
- fn `preset()`
- fn `set_preamp()`
- fn `add_band()`
- fn `remove_band()`
- fn `set_band_gain()`
- fn `clear_bands()`
- fn `set_loudness()`
- fn `toggle_loudness()`
- fn `set_auto_eq()`
- fn `apply_preset()`
- fn `save_preset()`
- fn `save_device()`
- fn `load_device()`
- fn `device_count()`
- fn `loudness_delta_db()`
- fn `render_eq()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
