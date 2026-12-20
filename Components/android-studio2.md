# SigmaOS-android-studio2

**Engine:** `Rust`  
**Category:** Dev Tools  
**Language:** 

Android Studio IDE compatibility layer for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-android-studio2

## API surface

- struct `ConsoleLine`
- enum `LogLevel`
- struct `ConsoleManager`
- fn `new()`
- fn `init()`
- fn `shutdown()`
- fn `push()`
- fn `info()`
- fn `warn()`
- fn `error()`
- fn `lines()`
- fn `filter()`
- fn `len()`
- fn `is_empty()`
- fn `error_count()`
- fn `clear()`
- struct `Buffer`
- struct `EditorManager`
- fn `open()`
- fn `set_content()`
- fn `save()`
- fn `close()`
- fn `active_path()`
- fn `content()`
- fn `is_dirty()`
- struct `PluginInfo`
- struct `PluginManager`
- fn `rescan()`
- fn `enable()`
- fn `disable()`
- fn `get()`
- fn `enabled()`
- fn `all()`
- enum `DebugState`
- struct `DebugSession`
- struct `DebuggerManager`
- fn `start()`
- fn `pause()`
- fn `resume()`
- fn `stop()`
