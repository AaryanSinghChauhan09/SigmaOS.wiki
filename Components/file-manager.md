# SigmaOS-file-manager

**Engine:** `file_manager`  
**Category:** Utilities  
**Language:** unknown

File manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-file-manager

## API surface

- enum `FileType`
- struct `FilePermissions`
- fn `new()`
- fn `mode()`
- struct `FileEntry`
- fn `with_size()`
- fn `with_permissions()`
- fn `with_owner()`
- fn `with_group()`
- struct `SigmaFileManager`
- fn `add_file()`
- fn `get_file()`
- fn `get_file_mut()`
- fn `list_files()`
- fn `list_files_by_type()`
- fn `remove_file()`
- fn `file_count()`
- fn `total_size()`
- fn `entry_from_path()`
- fn `scan_dir()`
- fn `save_to()`
- fn `load_from()`
- fn `init_sigmafilemanager()`
- fn `get_sigmafilemanager()`
- fn `get_sigmafilemanager_mut()`
- struct `Config`
- trait `Component`
- enum `ComponentStatus`
- struct `FileManager`
- fn `from_config_file()`
