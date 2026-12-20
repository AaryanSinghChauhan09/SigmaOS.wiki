# SigmaOS-absvolume

**Engine:** `component`  
**Category:** Components  
**Language:** rust

Audio volume manager with channels, levels, and mixer control

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-absvolume

## API surface

- struct `VolumeChannel`
- enum `VolumeError`
- struct `AudioVolume`
- fn `new()`
- fn `add_channel()`
- fn `channel_count()`
- fn `channels()`
- fn `get_channel()`
- fn `set_level()`
- fn `remove_channel()`
- fn `save_to()`
- fn `load_from()`
