# SigmaOS-kernel-object

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel object model — ELF symbol tables, modinfo, modalias matching

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-object

## API surface

- struct `ElfHeader`
- struct `ElfSection`
- struct `ElfSymbol`
- fn `parse_elf()`
- struct `ElfImage`
- fn `symbols_of_type()`
- fn `defined()`
- fn `nm_lines()`
- enum `ElfError`
- struct `ModInfo`
- fn `parse_modinfo()`
- fn `modalias_match()`
- fn `resolve_modalias()`
- fn `find_backend()`
- fn `run_backend()`
