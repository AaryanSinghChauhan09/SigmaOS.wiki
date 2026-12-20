# SigmaOS-data-completeness

**Engine:** `data_engineering`  
**Category:** Data Engineering  
**Language:** rust

Data completeness checker with coverage requirements and field validation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-data-completeness

## API surface

- struct `CompletenessRequirement`
- enum `CompletenessError`
- struct `DataCompleteness`
- fn `new()`
- fn `add_requirement()`
- fn `requirement_count()`
- fn `get_requirement()`
- fn `items()`
- fn `remove()`
- fn `save_to()`
- fn `load_from()`
