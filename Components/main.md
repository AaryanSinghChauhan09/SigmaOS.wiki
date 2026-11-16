# SigmaOS-main

**Engine:** `os_root`  
**Category:** System Services  
**Language:** rust

Top-level Rust workspace for SigmaOS runtime crates, boot, drivers, display, and feature-status tracking

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-main

## API surface

- struct `ConfigSchema`
- struct `SystemAdjuster`
- struct `BootloaderManager`
- struct `Application`
- struct `MainMenu`
- struct `LoginFlow`
- struct `DesktopLauncher`
- struct `HardwareDriver`
- struct `HardwareInventory`
- struct `HardwareInventoryResult`
- struct `GPUSpec`
- struct `NetworkSpec`
- struct `StorageSpec`
- struct `InputSpec`
- struct `DriverManager`
- struct `File`
- struct `FileManager`
- struct `KernelProvider`
- struct `PersonaSave`
- struct `PersonaManager`
- enum `GovernorMode`
- enum `BootloaderType`
- enum `BootPhase`
- enum `DisplayMode`
- enum `SystemPersona`
- enum `DriverStatus`
- enum `KernelMode`
- enum `PowerMode`
- enum `InstallOperation`
- enum `SigmaError`
- enum `HealthStatus`
- enum `RuntimeState`
- enum `InstallResult`
- enum `UpgradeResult`
- enum `PackageStatus`
- enum `DesktopStatus`
- enum `SettingsStatus`
- enum `HardwareStatus`
- enum `SecureDefaultsStatus`
- enum `TerminalMode`
- fn `activate()`
- fn `add_application()`
- fn `add_input()`
- fn `add_menu_application()`
- fn `add_optional_field()`
- fn `add_output()`
- fn `add_required_field()`
- fn `all_tests_pass()`
- fn `are_denial_tests_active()`
- fn `are_tables_valid()`
- fn `as_str()`
- fn `authenticate()`
- fn `auto_resume()`
- fn `auto_suspend()`
- fn `begin_install()`
- fn `begin_update()`
- fn `bootloader()`
- fn `category()`
- fn `check_conflicts()`
- fn `clear_input()`
- fn `clear_output()`
- fn `close_main_menu()`
- fn `close_menu()`
- fn `command()`
- fn `configure()`
