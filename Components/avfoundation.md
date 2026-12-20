# SigmaOS-avfoundation

**Engine:** `component`  
**Category:** Components  
**Language:** rust

AVFoundation-style media model — assets, tracks, time ranges, capture devices

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-avfoundation

## API surface

- enum `MediaType`
- fn `identifier()`
- fn `parse()`
- struct `Track`
- struct `Transform`
- fn `rotate90()`
- struct `TimeRange`
- fn `end()`
- fn `contains()`
- fn `intersect()`
- struct `Asset`
- fn `tracks_of()`
- fn `preferred()`
- fn `is_playable()`
- struct `CaptureDevice`
- struct `DeviceRegistry`
- fn `video_devices()`
- fn `audio_devices()`
- fn `default_for()`
- fn `parse_afinfo()`
- fn `find_backend()`
- fn `run_backend()`
