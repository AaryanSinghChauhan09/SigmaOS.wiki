# SigmaOS-adler32

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides Adler-32 checksum calculation for data integrity verification, supporting incremental updates and various data formats.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adler32

## API surface

- struct `Adler32State`
- fn `new()`
- fn `update()`
- fn `checksum()`
- fn `checksum_hex()`
- fn `get_bytes_processed()`
- fn `reset()`
- struct `Adler32Calculator`
- fn `with_max_history()`
- fn `calculate()`
- fn `get_checksum()`
- fn `get_checksum_hex()`
- fn `verify()`
- fn `verify_hex()`
- fn `get_history()`
- fn `get_last_record()`
- fn `clear_history()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- struct `ChecksumRecord`
- struct `ChecksumStatistics`
- struct `Adler32Export`
- fn `adler32()`
- fn `adler32_hex()`
- fn `verify_adler32()`
- fn `verify_adler32_hex()`
- fn `adler32_str()`
- fn `adler32_str_hex()`
