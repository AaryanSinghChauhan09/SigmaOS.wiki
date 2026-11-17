# SigmaOS-omarchy-player

**Engine:** ` media_player`  
**Category:** Utilities  
**Language:** `rust`

Media player for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-player

## API surface

- struct `Track`
- struct `Player`
- struct `OmarchyPlayer`
- enum `PlaybackState`
- enum `RepeatMode`
- enum `PlayerError`
- fn `label()`
- fn `next()`
- fn `empty()`
- fn `fmt_length()`
- fn `new()`
- fn `position()`
- fn `add_player()`
- fn `get()`
- fn `get_mut()`
- fn `players()`
- fn `count()`
- fn `resolve()`
- fn `set_active()`
- fn `active()`
- fn `play_pause()`
- fn `play()`
- fn `pause()`
- fn `stop()`
- fn `previous()`
- fn `seek()`
- fn `set_track()`
- fn `set_volume()`
- fn `volume()`
- fn `set_shuffle()`
- fn `toggle_shuffle()`
- fn `cycle_repeat()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
- fn `players_line()`
