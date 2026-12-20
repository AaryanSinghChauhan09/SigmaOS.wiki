# SigmaOS-renamer-file

**Engine:** `bulk_renamer`  
**Category:** Utilities  
**Language:** shell

Single & batch file renamer (pyRenamer-style)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-renamer-file

## API surface

- enum `RenamerError`
- enum `RenameRule`
- enum `CaseKind`
- fn `validate()`
- fn `apply_to_stem()`
- struct `RenameEntry`
- struct `RenamePlan`
- fn `len()`
- fn `is_empty()`
- fn `entries()`
- fn `preview()`
- fn `detect_conflicts()`
- struct `PlanBuilder`
- fn `new()`
- fn `add_rule()`
- fn `build()`
- struct `UndoHistory`
- fn `push()`
- fn `pop_undo()`
- fn `depth()`
- fn `preview_name()`
- struct `PlanStats`
- fn `from_plan()`
