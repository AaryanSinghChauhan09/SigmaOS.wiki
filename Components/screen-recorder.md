# SigmaOS-screen-recorder

**Engine:** `screen_recorder`  
**Category:** Creative  
**Language:** shell

Screencast recorder

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-screen-recorder

## API surface

- enum `RecordingState`
- struct `ScreenRegion`
- struct `RecordingSession`
- enum `RecorderError`
- struct `ScreenRecorderEngine`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `pause()`
- fn `get_state()`
- fn `add_session()`
- fn `session_count()`
- fn `get_session()`
- fn `sessions()`
- fn `remove_session()`
- fn `save()`
- fn `load()`
