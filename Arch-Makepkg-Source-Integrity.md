# Arch Inspired makepkg Source Integrity

SigmaOS's `sigpkg::makepkg::MakepkgRunner` now verifies the bytes supplied for
each declared package source against its PKGBUILD `sha256sums` entry. It no
longer treats the URL length as a checksum or reports preparation success when
source bytes are missing.

## Current behavior

- The caller supplies source bytes with `provide_source_data`, keyed by the
  exact source entry in the recipe.
- `prepare` requires data for every declared source.
- Non-`SKIP` checksums must be 64 hexadecimal digits and are compared against
  SHA-256 computed from the supplied bytes.
- `SKIP` is accepted as an explicit request to skip integrity checking for
  that source, following makepkg's convention.
- Missing source data and mismatched checksums return explicit errors.

The source fetcher remains outside this runner. The build, check, and package
phases are still modeled and do not execute PKGBUILD shell functions. This
change adds byte integrity checking; it does not claim that untrusted build
scripts are sandboxed or that package builds are complete.

## Arch Linux references

- [makepkg(8)](https://man.archlinux.org/man/makepkg.8) describes source
  download and integrity validation as part of the makepkg workflow.
- [PKGBUILD(5)](https://man.archlinux.org/man/PKGBUILD.5.en.html) documents
  `sha256sums` and the `SKIP` checksum value.

## Next integration step

Connect the runner to a source fetcher that stores the exact downloaded bytes,
then isolate PKGBUILD execution in a disposable build environment with limited
network and filesystem access.
