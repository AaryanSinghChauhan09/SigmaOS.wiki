# SigmaOS-indicator-sound

**Engine:** `indicator_sound`  
**Category:** Desktop/UI  
**Language:** shell

Sound indicator (volume, output switch)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-indicator-sound

## API surface

- struct `AudioSink`
- struct `SoundIndicatorEngine`
- enum `SinkKind`
- fn `active_sink_index()`
- fn `add_sink()`
- fn `add_sink_typed()`
- fn `current_sink()`
- fn `decay_peak()`
- fn `feed_peak()`
- fn `icon_hint()`
- fn `new()`
- fn `peak()`
- fn `scroll_volume()`
- fn `set_all_muted()`
- fn `set_volume()`
- fn `sink_count()`
- fn `sink_names()`
- fn `switch_sink()`
- fn `toggle_mute()`
