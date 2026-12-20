# SigmaOS-rollback

**Engine:** `meta_concept`  
**Category:** Documentation  
**Language:** unknown

System rollback: BTRFS snapshot management, pre-update snapshots, restore on failure

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rollback

## API surface

- enum `ComponentError`
- enum `Action`
- struct `Step`
- struct `InverseStep`
- struct `Transaction`
- struct `RollbackManager`
- fn `new()`
- fn `record()`
- fn `next_id()`
- fn `rollback_last()`
- fn `rollback_to_generation()`
- fn `mark_rolled_back()`
- fn `history()`
- fn `len()`
- fn `is_empty()`
- struct `Component`
- fn `init()`
- fn `is_ready()`
- fn `run()`
- fn `reset()`
