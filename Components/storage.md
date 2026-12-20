# SigmaOS-storage

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Storage component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-storage

## API surface

- enum `DiskType`
- enum `DiskState`
- struct `Disk`
- fn `new()`
- fn `with_model()`
- fn `with_serial()`
- fn `set_offline()`
- fn `set_online()`
- struct `SigmaDiskManager`
- fn `add_disk()`
- fn `get_disk()`
- fn `get_disk_mut()`
- fn `list_disks()`
- fn `list_disks_by_type()`
- fn `remove_disk()`
- fn `disk_count()`
- fn `total_capacity()`
- fn `init_sigmadiskmanager()`
- fn `get_sigmadiskmanager()`
- fn `get_sigmadiskmanager_mut()`
- struct `Volume`
- struct `VolumeManager`
- fn `add_volume()`
- struct `Snapshot`
- struct `SnapshotManager`
- fn `create_snapshot()`
- enum `VolumeState`
- struct `StorageVolume`
- fn `with_state()`
- struct `SigmaStorage`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `remove_volume()`
- fn `mount_volume()`
- fn `unmount_volume()`
- fn `get_volume()`
- fn `list_volumes()`
- fn `list_by_state()`
- fn `volume_count()`
