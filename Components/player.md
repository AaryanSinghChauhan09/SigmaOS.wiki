# SigmaOS-player

**Engine:** `media_player`  
**Category:** Creative  
**Language:** shell

Video player (mpv-backed)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-player

## API surface

- enum `PlayerError`
- enum `Codec`
- fn `parse()`
- fn `is_video()`
- struct `MediaFile`
- fn `builder()`
- fn `file_name()`
- fn `has_video()`
- fn `duration_display()`
- struct `MediaFileBuilder`
- fn `video_codec()`
- fn `audio_codec()`
- fn `duration_secs()`
- fn `bitrate_kbps()`
- fn `resolution()`
- fn `title()`
- fn `build()`
- struct `LanguageTag`
- fn `new()`
- fn `as_str()`
- struct `SubtitleTrack`
- enum `PlaybackState`
- struct `Keybinding`
- struct `KeybindingMap`
- fn `bind()`
- fn `action_for()`
- fn `unbind()`
- fn `iter()`
- fn `len()`
- fn `is_empty()`
- fn `default_bindings()`
- struct `Playlist`
- fn `push()`
- fn `current()`
- fn `advance()`
- fn `prev()`
- fn `jump()`
- fn `items()`
- fn `cursor()`
- struct `Player`
