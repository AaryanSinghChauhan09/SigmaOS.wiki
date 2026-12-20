# SigmaOS-timeshift

**Engine:** `snapshot`  
**Category:** Utilities  
**Language:** rust

System snapshot and restore tool using rsync-style and Btrfs snapshot modes, inspired by Linux Mint Timeshift

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-timeshift

## API surface

- enum `SnapshotType`
- enum `SnapshotState`
- enum `SnapshotSchedule`
- struct `Snapshot`
- fn `new()`
- fn `set_parent()`
- fn `set_state()`
- fn `is_active()`
- fn `is_read_only()`
- struct `SnapshotPolicy`
- fn `set_enabled()`
- struct `SigmaSnapshot`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_snapshot()`
- fn `remove_snapshot()`
- fn `get_snapshot()`
- fn `get_snapshot_mut()`
- fn `list_snapshots()`
- fn `list_snapshots_by_source()`
- fn `list_snapshots_by_type()`
- fn `list_snapshots_by_state()`
- fn `add_policy()`
- fn `remove_policy()`
- fn `get_policy()`
- fn `list_policies()`
- fn `snapshot_count()`
- fn `policy_count()`
- fn `cleanup_old_snapshots()`
- fn `init_sigmasnapshot()`
- fn `get_sigmasnapshot()`
- struct `SigmaSnapshotManager`
- fn `create_snapshot()`
- fn `get_snapshots()`
- fn `complete_snapshot()`
- fn `delete_snapshot()`
- fn `get_snapshots_by_type()`
- fn `get_total_snapshot_size()`
- enum `SnapshotLevel`
