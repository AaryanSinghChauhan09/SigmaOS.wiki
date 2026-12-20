# SigmaOS-antivirus

**Engine:** `security`  
**Category:** Security  
**Language:** c

Antivirus component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-antivirus

## API surface

- enum `SigKind`
- fn `label()`
- fn `parse()`
- struct `Signature`
- struct `ScanHit`
- struct `ScanReport`
- fn `infected()`
- fn `max_severity()`
- enum `AvError`
- trait `AvFs`
- struct `HostFs`
- struct `MemFsMut`
- fn `new()`
- fn `add()`
- struct `SigmaOSAv`
- fn `add_signature()`
- fn `remove_signature()`
- fn `set_signature_enabled()`
- fn `signatures()`
- fn `scan()`
- fn `quarantine_hits()`
- fn `status_line()`
- fn `save()`
- fn `load()`
