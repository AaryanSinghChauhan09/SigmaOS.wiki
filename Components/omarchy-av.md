# SigmaOS-omarchy-av

**Engine:** `antivirus`  
**Category:** Utilities  
**Language:** `rust`

Antivirus for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-antivirus

## API surface

- struct `Signature`
- struct `ScanHit`
- struct `ScanReport`
- struct `HostFs`
- struct `MemFsMut`
- struct `OmarchyAv`
- enum `SigKind`
- enum `AvError`
- trait `AvFs`
- fn `label()`
- fn `parse()`
- fn `infected()`
- fn `max_severity()`
- fn `new()`
- fn `add()`
- fn `add_signature()`
- fn `remove_signature()`
- fn `set_signature_enabled()`
- fn `signatures()`
- fn `scan()`
- fn `quarantine_hits()`
- fn `status_line()`
- fn `save()`
- fn `load()`
