# SigmaOS-apt-cdrom

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

APT CD-ROM source manager: probe .disk/info discs, emit sources.list lines, list suites (apt-cdrom-inspired). + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-cdrom

## API surface

- enum `ComponentError`
- struct `CdromSource`
- fn `probe()`
- fn `sources_line()`
- fn `available_suites()`
- struct `CdromEntry`
- fn `parse_cdrom_line()`
- struct `SourcesFile`
- fn `load()`
- fn `cdrom_entries()`
- fn `active_entries()`
- fn `add()`
- fn `remove()`
- fn `write()`
- fn `contents()`
