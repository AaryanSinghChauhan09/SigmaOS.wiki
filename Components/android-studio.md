# SigmaOS-android-studio

**Engine:** `ide`  
**Category:** Development Tools  
**Language:** rust

Android Studio IDE model.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-android-studio

## API surface

- struct `Project`
- struct `Module`
- enum `AndroidStudioError`
- struct `AndroidStudio`
- fn `new()`
- fn `add_project()`
- fn `project_count()`
- fn `get_project()`
- fn `add_module()`
- fn `get_module()`
- fn `project_items()`
- fn `module_items()`
- fn `save_to()`
- fn `load_from()`
