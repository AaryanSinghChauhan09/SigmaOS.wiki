# SigmaOS-linux-debian

This page records the live boundary, fleet dependencies, and verification status of `SigmaOS-linux-debian` (`https://github.com/AaryanSinghChauhan09/SigmaOS-linux-debian`).

## Repository

- [https://github.com/AaryanSinghChauhan09/SigmaOS-linux-debian](https://github.com/AaryanSinghChauhan09/SigmaOS-linux-debian)

## Registered Metadata

| Field | Value |
| --- | --- |
| `description` | Debian packaging, deb-control(5), dpkg compatibility, and APT release-pinning bridge for SigmaOS |
| `repo` | https://github.com/AaryanSinghChauhan09/SigmaOS-linux-debian |
| `engine` | distro_reference |
| `category` | Linux |
| `language` | rust (`#![forbid(unsafe_code)]`) |
| `provides` | `debian-dpkg-bridge`, `apt-release-pinning` |
| `maturity` | Production (8/8 unit tests passing, `cargo clippy -- -D warnings` & `cargo fmt --check` clean) |

## Dependencies (`[contract] depends_on`)

- `SigmaOS-apt`
- `SigmaOS-dpkg`
- `SigmaOS-debconf`
- `SigmaOS-debootstrap`
- `SigmaOS-mmdebstrap`
- `SigmaOS-lintian`
- `SigmaOS-debian-compat`
- `SigmaOS-debian-distro-info`

All 8 sibling dependencies resolve cleanly via `./tools-sigmaos.sh check`.

## Change and Integration Guidance

- Keep the component API narrow and document externally observable behavior in `STATUS.md` and `COMPONENT.toml`.
- Keep policy in `SigmaOS-linux-debian` and mechanism in lower-level `SigmaOS-apt*` / `SigmaOS-dpkg*` crates.
- Run `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, and `./tools-sigmaos.sh check` before pushing.
