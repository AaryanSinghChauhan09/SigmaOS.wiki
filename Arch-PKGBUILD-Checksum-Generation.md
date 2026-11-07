# Arch inspired PKGBUILD checksum generation

SigmaOS's `UpdPkgSumsGenerator` computes lowercase SHA-256 digests for supplied source payloads and writes them into a `sha256sums` array. It now uses SigmaOS's SHA-256 implementation, so each result is a real 64-character SHA-256 digest rather than a checksum-shaped non-cryptographic value.

This follows the purpose of Arch's [`updpkgsums`](https://man.archlinux.org/man/updpkgsums.8.en), which refreshes checksums in a PKGBUILD, and its documented [`sha256sum`](https://man.archlinux.org/man/sha256sum.1.en) support. The existing API still takes already-fetched bytes from its caller; source fetching and editing a file on disk remain the caller's responsibility.

The implementation is in `src/sigpkg/pacman_contrib.rs`, in `UpdPkgSumsGenerator::compute_sha256` and `update_pkgbuild_sums`.
