# SigmaOS-ar

**Engine:** `compiler_toolchain`  
**Category:** Compilers  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ar

## API surface

- enum `SampleFormat`
- fn `label()`
- fn `parse()`
- fn `bytes_per_sample()`
- enum `SourceKind`
- struct `Profile`
- enum `RecState`
- struct `Session`
- enum `ArError`
- trait `CaptureBackend`
- struct `FakeBackend`
- fn `new()`
- struct `CommandBackend`
- struct `SigmaOSAr`
- fn `add_profile()`
- fn `remove_profile()`
- fn `profile()`
- fn `active_session()`
- fn `start()`
- fn `stop()`
- fn `stop_without_backend()`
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
