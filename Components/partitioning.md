# SigmaOS-partitioning

**Engine:** `filesystem`  
**Category:** Filesystems  
**Language:** rust

Computes aligned partition layouts for a disk of a given size — the planning half of partitioning; SigmaOS-gpart performs the actual table edits.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-partitioning

## API surface

- enum `SizeSpec`
- struct `PartSpec`
- struct `PlannedPart`
- fn `size_human()`
- enum `PlanError`
- fn `plan_layout()`
- fn `standard_specs()`
- fn `render_plan()`
