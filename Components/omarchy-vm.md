# SigmaOS-omarchy-vm

**Engine:** `voice_manager`  
**Category:** Utilities  
**Language:** `rust`

Voice manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-voice-manager

## API surface

- struct `Voice`
- struct `Utterance`
- struct `VoiceSettings`
- struct `FakeSpeech`
- struct `OmarchyVm`
- enum `SpeechDir`
- enum `EngineKind`
- enum `VmError`
- trait `SpeechBackend`
- fn `label()`
- fn `parse()`
- fn `new()`
- fn `add_voice()`
- fn `remove_voice()`
- fn `voice()`
- fn `voices()`
- fn `voices_in()`
- fn `set_default()`
- fn `set_rate()`
- fn `set_volume()`
- fn `speak()`
- fn `listen()`
- fn `utterance()`
- fn `recent_utterances()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
