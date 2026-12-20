# SigmaOS-backup

**Engine:** `backup`  
**Category:** Utilities  
**Language:** unknown

Backup component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-backup

## API surface

- enum `BackupType`
- enum `BackupStatus`
- struct `BackupEntry`
- struct `SigmaBackupManager`
- fn `new()`
- fn `create_backup()`
- fn `get_backups()`
- fn `restore()`
- fn `to_json()`
- fn `from_json()`
- fn `get_backup()`
- fn `get_backup_mut()`
- fn `start_backup()`
- fn `complete_backup()`
- fn `fail_backup()`
- fn `delete_backup()`
- fn `get_backups_by_type()`
- fn `get_total_backup_size()`
- fn `snapshot_tree()`
- fn `snapshot_dir()`
