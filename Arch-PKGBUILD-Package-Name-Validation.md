# Arch compatible PKGBUILD package-name validation

SigmaOS's `NamecapLinter` now rejects package names containing characters outside Arch's PKGBUILD set: ASCII letters and digits plus `@`, `.`, `_`, `+`, and `-`. It also rejects names beginning with `-` or `.`. Uppercase names remain a warning, since they are valid characters but lowercase names are preferred by SigmaOS's lint policy.

This follows the `pkgname` rules in Arch's [PKGBUILD manual](https://man.archlinux.org/man/PKGBUILD.5.en.html). The implementation is in `src/sigpkg/makepkg.rs` under `NamecapLinter`.
