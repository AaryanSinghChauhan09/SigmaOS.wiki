# SigmaOS-omarchy-ar

**Engine:** `audio_recorder`  
**Category:** Utilities  
**Language:** `rust`

Audio recorder for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-audio-recorder

## API surface

- struct `Profile`
- struct `Session`
- struct `FakeBackend`
- struct `OmarchyAr`
- enum `SampleFormat`
- enum `SourceKind`
- enum `RecState`
- enum `ArError`
- trait `CaptureBackend`
- fn `label()`
- fn `parse()`
- fn `bytes_per_sample()`
- fn `new()`
- fn `add_profile()`
- fn `remove_profile()`
- fn `profile()`
- fn `active_session()`
- fn `start()`
- fn `stop()`
- fn `pause()`
- fn `resume()`
- fn `feed_levels()`
- fn `pcm_levels()`
- fn `session()`
- fn `sessions()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
