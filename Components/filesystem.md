# SigmaOS-filesystem

**Engine:** `vfs_core`  
**Category:** System Services  
**Language:** rust

Filesystem metadata journal — append-only WAL, CRC-32 records, commit/abort transactions, crash-recovery replay; complements SigmaOS-vfs

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-filesystem

## API surface

- enum `OpPayload`
- fn `kind_tag()`
- struct `FsOp`
- enum `StoreError`
- struct `JournalStore`
- fn `open()`
- fn `path()`
- fn `append()`
- fn `read_all()`
- fn `records()`
- fn `reset()`
- struct `StoreState`
- struct `ReplayReport`
- fn `replay()`
- enum `OpKind`
- struct `JournalRecord`
- enum `JournalError`
- fn `encode_record()`
- fn `decode_record()`
- struct `Journal`
- fn `new()`
- fn `is_empty()`
- fn `begin_txn()`
- fn `take_pending()`
- fn `pending_len()`
- fn `crc32()`
