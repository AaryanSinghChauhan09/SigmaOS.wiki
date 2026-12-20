# SigmaOS-media-codecs

**Engine:** `text_editor`  
**Category:** Text Editors  
**Language:** unknown

Media codec support: GStreamer plugins, FFmpeg, hardware decode, codec licensing

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-media-codecs

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `CodecType`
- enum `CodecFormat`
- enum `CodecState`
- struct `Codec`
- fn `new()`
- fn `set_state()`
- fn `enable()`
- fn `disable()`
- fn `set_priority()`
- fn `is_enabled()`
- fn `is_active()`
- struct `SigmaCodec`
- fn `is_running()`
- fn `register_codec()`
- fn `unregister_codec()`
- fn `get_codec()`
- fn `list_codecs()`
- fn `list_codecs_by_type()`
- fn `list_codecs_by_format()`
- fn `list_enabled_codecs()`
- fn `enable_codec()`
- fn `disable_codec()`
- fn `start_decoding()`
- fn `start_encoding()`
- fn `stop_codec()`
- fn `codec_count()`
- fn `init_sigmacodec()`
- fn `get_sigmacodec()`
- enum `ComponentError`
- struct `Component`
- fn `init()`
- fn `is_ready()`
- fn `run()`
- fn `reset()`
