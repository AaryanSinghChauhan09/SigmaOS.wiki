# SigmaOS-android-gradle

**Engine:** `compiler_toolchain`  
**Category:** Compilers  
**Language:** rust

Android Gradle build model.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-android-gradle

## API surface

- struct `Task`
- struct `Dependency`
- enum `AndroidGradleError`
- struct `AndroidGradle`
- fn `new()`
- fn `add_task()`
- fn `task_count()`
- fn `get_task()`
- fn `add_dependency()`
- fn `get_dependency()`
- fn `task_items()`
- fn `dependency_items()`
- fn `save_to()`
- fn `load_from()`
