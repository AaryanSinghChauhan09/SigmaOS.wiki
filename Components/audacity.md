# SigmaOS-audacity

**Engine:** `media_player`  
**Category:** Multimedia  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-audacity

## API surface

- struct `ClipInfo`
- struct `Clip`
- struct `EffectParams`
- struct `Effect`
- struct `EffectChain`
- struct `ExportConfig`
- struct `ExportResult`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AudioManager`
- struct `ManagerExport`
- struct `MixChannel`
- struct `Mixer`
- struct `Options`
- struct `ProjectInfo`
- struct `Project`
- struct `TrackInfo`
- struct `Track`
- struct `Model`
- enum `ClipType`
- enum `AudioFormat`
- enum `EffectType`
- enum `ExportFormat`
- enum `MixState`
- enum `MixLevel`
- enum `Mode`
- enum `ProjectState`
- enum `TrackType`
- enum `TrackState`
- fn `add_channel()`
- fn `add_clip()`
- fn `add_effect()`
- fn `add_mixer_channel()`
- fn `add_param()`
- fn `add_track()`
- fn `clear_export_results()`
- fn `create()`
- fn `create_effect_chain()`
- fn `create_mixer()`
- fn `create_project()`
- fn `delete_clip()`
- fn `delete_effect()`
- fn `delete_effect_chain()`
- fn `delete_mixer()`
- fn `delete_project()`
- fn `delete_track()`
- fn `export_data()`
- fn `export_project()`
- fn `failure()`
- fn `get_age_seconds()`
- fn `get_channel()`
- fn `get_channel_count()`
- fn `get_channel_mut()`
- fn `get_clip()`
