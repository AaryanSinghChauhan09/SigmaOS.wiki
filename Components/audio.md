# SigmaOS-audio

**Engine:** `audio_tuner`  
**Category:** System Services  
**Language:** rust

An evolving Rust audio library exposing AudioManager and modules for audio graphs, codec and driver abstractions, ALSA/PipeWire related types, podcast data, editing effects, and audio routing.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-audio

## API surface

- struct `AlsaDevice`
- struct `AlsaPcm`
- struct `AlsaMixer`
- struct `MixerElement`
- struct `PcmStream`
- struct `MixerControl`
- struct `AlsaAudioStack`
- struct `UcmDeviceProfile`
- struct `UcmVerb`
- struct `AlsaUcmManager`
- struct `AudioMetadata`
- struct `DecodedAudio`
- struct `MediaBitrateController`
- struct `MediaClockSync`
- struct `AudioPacketLossConcealer`
- struct `VorbisCommentParser`
- struct `AudioCodec`
- struct `SimpleAudioDevice`
- struct `SimpleAudioManager`
- struct `SimpleAudioMixer`
- enum `AudioDirection`
- enum `AudioFormat`
- enum `SampleRate`
- enum `ChannelConfig`
- enum `UcmControlCommand`
- enum `AudioSampleRate`
- enum `AudioChannels`
- enum `AudioType`
- enum `AudioError`
- enum `StreamType`
- enum `GraphState`
- enum `NodeType`
- enum `AudioSampleFormat`
- enum `PwPortDirection`
- enum `AudioMasteringEffect`
- enum `AudioNodeType`
- enum `NodeState`
- enum `LinkState`
- enum `DeviceType`
- enum `SoundEventType`
- trait `AudioDevice`
- trait `AudioManager`
- trait `AudioMixer`
- trait `AudioStream`
- trait `AudioEffect`
- fn `activate()`
- fn `add_clip()`
- fn `add_device()`
- fn `add_episode()`
- fn `add_link()`
- fn `add_mastering_effect()`
- fn `add_node()`
- fn `add_profile()`
- fn `add_session()`
- fn `add_stream()`
- fn `add_track()`
- fn `adjust_bitrate()`
- fn `calculate_sync_action()`
- fn `close_pcm_stream()`
- fn `conceal_loss()`
- fn `create_mixer_control()`
- fn `create_node()`
- fn `create_pcm_stream()`
- fn `cut()`
- fn `deactivate()`
- fn `decode()`
- fn `demux_packet()`
- fn `detect_format()`
- fn `enable_device()`
- fn `encode_wav_pcm16()`
