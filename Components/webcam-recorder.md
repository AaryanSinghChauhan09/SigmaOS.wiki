# SigmaOS-webcam-recorder

**Engine:** `webcam`  
**Category:** Creative  
**Language:** shell

Webcam photo / video recorder

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-webcam-recorder

## API surface

- enum `PixelFormat`
- fn `fourcc()`
- struct `VideoFormat`
- struct `CameraDevice`
- fn `new()`
- fn `best_format()`
- enum `RecordState`
- fn `output_filename()`
- struct `WebcamRecorder`
- fn `attach_camera()`
- fn `select_format()`
- fn `start()`
- fn `pause()`
- fn `resume()`
- fn `stop()`
- fn `elapsed()`
- fn `segment_due()`
- fn `set_segment_secs()`
- fn `state()`
- fn `is_valid_camera()`
- fn `snapshot()`
- fn `restore()`
