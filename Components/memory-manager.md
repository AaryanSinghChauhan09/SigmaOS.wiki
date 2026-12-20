# SigmaOS-memory-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Memory manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-memory-manager

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- struct `PageFlags`
- enum `VmemError`
- struct `Mapping`
- struct `AddressSpace`
- fn `new()`
- fn `vpn_to_va()`
- fn `vpn_of()`
- fn `map_anon()`
- fn `map_at()`
- fn `map_frame()`
- fn `unmap()`
- fn `translate()`
- fn `flags_at()`
- fn `mapped_pages()`
- fn `mappings()`
- fn `fork()`
- enum `MemError`
- struct `FreeRange`
- struct `Region`
- struct `FrameAllocator`
- fn `reserve()`
- fn `alloc()`
- fn `free_frames_at()`
- fn `free_frames()`
- fn `total_frames()`
- fn `free_bytes()`
- fn `free_range_count()`
- fn `free_ranges()`
- fn `region()`
- fn `regions()`
