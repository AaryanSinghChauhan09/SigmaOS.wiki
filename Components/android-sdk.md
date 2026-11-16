# SigmaOS-android-sdk

**Engine:** `language_runtime`  
**Category:** Languages  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-android-sdk

## API surface

- struct `AdbCommand`
- struct `AdbResult`
- struct `AdbConnection`
- struct `BuildResult`
- struct `BuildStats`
- struct `BuildConfig`
- struct `DeviceInfo`
- struct `AndroidDevice`
- struct `EmulatorConfig`
- struct `Emulator`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AndroidManager`
- struct `ManagerExport`
- struct `Options`
- struct `PackageInfo`
- struct `AndroidPackage`
- struct `PackageManager`
- enum `AdbError`
- enum `BuildTarget`
- enum `BuildTool`
- enum `DeviceState`
- enum `DeviceType`
- enum `EmulatorState`
- enum `EmulatorType`
- enum `Mode`
- enum `InstallLocation`
- fn `add_device()`
- fn `add_package()`
- fn `add_warning()`
- fn `clear()`
- fn `clear_build_results()`
- fn `connect()`
- fn `connect_device()`
- fn `create_emulator()`
- fn `disable_clean()`
- fn `disable_incremental()`
- fn `disable_package()`
- fn `disconnect()`
- fn `disconnect_device()`
- fn `enable_clean()`
- fn `enable_incremental()`
- fn `enable_package()`
- fn `execute()`
- fn `execute_adb_command()`
- fn `export_data()`
- fn `failure()`
- fn `get_adb_connection()`
- fn `get_adb_connection_mut()`
- fn `get_age_seconds()`
- fn `get_build_results()`
- fn `get_connection_duration()`
