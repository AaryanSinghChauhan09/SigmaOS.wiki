# SigmaOS-vulkan-loader

**Engine:** `system_library`  
**Category:** System Libraries  
**Language:** rust

Vulkan loader model — ICD/layer JSON manifests, minimal JSON parser

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-vulkan-loader

## API surface

- enum `Json`
- fn `get()`
- fn `as_str()`
- fn `as_bool()`
- fn `as_f64()`
- fn `as_array()`
- fn `as_object()`
- enum `JsonError`
- fn `parse()`
- struct `Icd`
- struct `Layer`
- fn `parse_icd()`
- fn `parse_layer()`
- fn `split_path_list()`
- fn `merge_search_paths()`
- fn `discover_icd()`
- fn `discover_layers()`
- fn `find_backend()`
- fn `run_backend()`
