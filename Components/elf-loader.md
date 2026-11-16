# SigmaOS-elf-loader

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

ELF binary loader: segment mapping and entry setup

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-elf-loader

## API surface

- struct `ElfImage`
- struct `Event`
- struct `ElfLoader`
- enum `ElfLoaderError`
- fn `add_elf_image()`
- fn `add_event()`
- fn `elf_image_count()`
- fn `event_count()`
- fn `get_elf_image()`
- fn `get_event()`
- fn `new()`
