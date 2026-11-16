# SigmaOS-ISO

**Engine:** `iso_builder`  
**Category:** Utilities  
**Language:** shell

Build the SigmaOS live ISO from a manifest

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ISO

## API surface

- struct `MountEntry`
- struct `PacstrapConfig`
- struct `BootstrapResult`
- struct `SovereignArchInstallScripts`
- struct `NetworkConfig`
- struct `PartitionEntry`
- struct `DiskInfo`
- struct `DetectedOperatingSystem`
- struct `UserAccount`
- struct `SystemConfiguration`
- struct `PrivacySettings`
- struct `GuiInstallerWizard`
- struct `InstallationSummary`
- struct `PartitioningCalculator`
- struct `SystemRequirements`
- struct `InstallationConfig`
- struct `InstallationManager`
- struct `IsoBootConfig`
- struct `IsoFileEntry`
- struct `IsoBuilder`
- enum `FstabIdMode`
- enum `InstallerScreen`
- enum `PartitionStrategy`
- enum `PartitioningOperation`
- enum `FilesystemType`
- enum `InstallerError`
- enum `Architecture`
- enum `InstallationMethod`
- enum `VmType`
- enum `IsoFilesystem`
- enum `IsoValidationError`
- enum `PartitionScheme`
- enum `TargetFilesystemType`
- enum `BootloaderType`
- enum `DesktopEnvironment`
- enum `InstallStage`
- enum `MigrationInstallPath`
- enum `DetectedGpuVendor`
- enum `DesktopThemePreset`
- enum `PackageProfilePreset`
- fn `acquire_imdsv2_session_token()`
- fn `add_boot_catalog_entry()`
- fn `add_boot_parameter()`
- fn `add_conf_overlay()`
- fn `add_custom_partition()`
- fn `add_directory()`
- fn `add_file()`
- fn `add_installer_package()`
- fn `add_partition()`
- fn `add_resource()`
- fn `add_systemd_unit()`
- fn `add_task()`
- fn `add_user_account()`
- fn `advance_step()`
- fn `advance_step_with_checkpoint()`
- fn `as_str()`
- fn `autodetect()`
- fn `build_arch_chroot_script()`
- fn `build_hybrid_config()`
- fn `build_installer_iso()`
- fn `build_iso()`
- fn `build_mkinitcpio_image()`
- fn `build_zstd_dictionary_initramfs()`
- fn `calculate_alongside_layout()`
- fn `calculate_automatic_layout()`
