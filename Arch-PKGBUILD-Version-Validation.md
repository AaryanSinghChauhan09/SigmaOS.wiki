# Arch compatible PKGBUILD version validation

SigmaOS's `NamecapLinter` now accepts the broad `pkgver` formats used by PKGBUILDs while rejecting characters Arch reserves in `pkgver`: colon, slash, hyphen, and whitespace. This allows versions such as `2.4.0rc1`, `1.0+git20261107`, and VCS-derived identifiers that the previous numeric dotted-version rule rejected.

The linter also validates `pkgrel` as a positive integer, with an optional positive subrelease (`x.y`). It rejects zero, signs, empty fields, and additional release components.

These rules follow Arch's [PKGBUILD manual](https://man.archlinux.org/man/PKGBUILD.5.en.html), which defines the reserved `pkgver` characters and the positive `pkgrel`/optional subrelease format. The implementation is in `src/sigpkg/makepkg.rs` under `NamecapLinter`.
