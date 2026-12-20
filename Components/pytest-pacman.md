# SigmaOS-pytest-pacman

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

SigmaOS pytest-pacman component (Arch Linux inspired) (upstream: archlinux/pytest-pacman)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pytest-pacman

## API surface

- enum `PytestPacmanError`
- struct `SyncDbSpec`
- struct `PacmanFixture`
- fn `new()`
- fn `in_tempdir()`
- fn `add_local_package()`
- fn `add_sync_db()`
- fn `pkginfo_text()`
- struct `TestPackage`
- fn `from_json()`
- fn `validate()`
- fn `full_version()`
- fn `db_dir_name()`
- fn `render_desc()`
- fn `render_files()`
- fn `render_pkginfo()`
