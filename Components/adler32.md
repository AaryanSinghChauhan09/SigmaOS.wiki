# SigmaOS-adler32

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-adler32.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adler32

## API surface

- struct `Adler32State`
- struct `Adler32Calculator`
- struct `ChecksumRecord`
- struct `ChecksumStatistics`
- struct `Adler32Export`
- fn `adler32()`
- fn `adler32_hex()`
- fn `adler32_str()`
- fn `adler32_str_hex()`
- fn `calculate()`
- fn `checksum()`
- fn `checksum_hex()`
- fn `clear_history()`
- fn `export_data()`
- fn `get_bytes_processed()`
- fn `get_checksum()`
- fn `get_checksum_hex()`
- fn `get_history()`
- fn `get_last_record()`
- fn `get_statistics()`
- fn `import_data()`
- fn `new()`
- fn `reset()`
- fn `update()`
- fn `verify()`
- fn `verify_adler32()`
- fn `verify_adler32_hex()`
- fn `verify_hex()`
- fn `with_max_history()`
