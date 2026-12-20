# SigmaOS-ffmpeg

**Engine:** `media_player`  
**Category:** Multimedia  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ffmpeg

## API surface

- struct `FFmpegConfig`
- fn `new()`
- fn `with_preset_path()`
- fn `with_default_codec()`
- fn `is_ffmpeg_installed()`
- fn `get_ffmpeg_version()`
- struct `Preset`
- fn `parse()`
- fn `load_dir()`
- struct `StreamInfo`
- struct `ProbeInfo`
- fn `probe()`
- fn `transcode_args()`
- fn `run_ffmpeg()`
