# SigmaOS-sigma-kernel

**Engine:** `kernel_core`  
**Category:** Kernel  
**Language:** makefile

SigmaOS sigma-kernel - modular Rust crate for the SigmaOS system

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-kernel

## API surface

- trait `ScreenBuf`
- struct `VecScreen`
- fn `new()`
- fn `cell()`
- struct `TextConsole`
- fn `set_attr()`
- fn `put_byte()`
- fn `write_str()`
- fn `println()`
- fn `clear()`
- fn `cursor()`
- fn `buf()`
- fn `buf_mut()`
- fn `newline_pub()`
- fn `backspace_pub()`
- struct `ElfHeader`
- struct `LoadSegment`
- fn `is_exec()`
- fn `is_write()`
- fn `is_read()`
- fn `parse_header()`
- fn `load_segments()`
- fn `image_span()`
- fn `highest_addr()`
- struct `Fat32BootSector`
- fn `parse()`
- fn `total_sectors()`
- fn `bytes_per_cluster()`
- struct `Fat32Fs`
- fn `cluster_to_sector()`
- fn `read_fat_entry()`
- fn `is_eof_cluster()`
- struct `DirEntry`
- fn `is_directory()`
- fn `short_name()`
- enum `KernelError`
- fn `code()`
- struct `BlkConfig`
- fn `parse_capacity()`
- fn `capacity_bytes()`
