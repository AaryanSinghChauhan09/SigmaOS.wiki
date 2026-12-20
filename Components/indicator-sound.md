# SigmaOS-indicator-sound

**Engine:** `indicator_sound`  
**Category:** Desktop/UI  
**Language:** shell

Sound indicator (volume, output switch)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-indicator-sound

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- struct `AudioSink`
- enum `SinkKind`
- fn `icon_hint()`
- struct `SoundIndicatorEngine`
- fn `new()`
- fn `add_sink()`
- fn `add_sink_typed()`
- fn `set_volume()`
- fn `scroll_volume()`
- fn `toggle_mute()`
- fn `set_all_muted()`
- fn `switch_sink()`
- fn `active_sink_index()`
- fn `sink_count()`
- fn `sink_names()`
- fn `current_sink()`
- fn `feed_peak()`
- fn `decay_peak()`
- fn `peak()`
