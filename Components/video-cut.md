# SigmaOS-video-cut

**Engine:** `video_cut`  
**Category:** Creative  
**Language:** shell

Lossless-ish video trimmer

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-video-cut

## API surface

- struct `MediaFrame`
- fn `new()`
- fn `size()`
- struct `MediaMetadata`
- struct `MediaPlayer`
- fn `load()`
- fn `play()`
- fn `pause()`
- fn `stop()`
- fn `is_playing()`
- enum `CodecType`
- struct `Codec`
- fn `add_extension()`
- struct `CodecRegistry`
- fn `register()`
- fn `codecs()`
- fn `find_by_extension()`
- fn `save_to()`
- fn `load_from()`
- struct `VideoClip`
- enum `VideoCutError`
- struct `VideoCutProject`
- fn `add_clip()`
- fn `clip_count()`
- fn `get_clip()`
- fn `clips()`
- fn `remove_clip()`
- fn `export_timeline()`
