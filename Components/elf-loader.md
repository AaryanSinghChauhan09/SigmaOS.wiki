# SigmaOS-elf-loader

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

ELF binary loader: segment mapping and entry setup

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-elf-loader

## API surface

- struct `Loader`
- struct `Event`
- struct `ElfLoader`
- enum `ElfLoaderError`
- fn `add_event()`
- fn `add_loader()`
- fn `event_count()`
- fn `get_event()`
- fn `get_loader()`
- fn `loader_count()`
- fn `new()`
