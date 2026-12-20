# SigmaOS-releng

**Engine:** `release_engineering`  
**Category:** DevOps  
**Language:** rust

SigmaOS releng component (Arch Linux inspired) (upstream: archlinux/releng)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-releng

## API surface

- enum `RelengError`
- struct `KeyPairPlan`
- struct `CertPlan`
- fn `plan_key_pair()`
- fn `plan_cert_enrollment()`
- struct `Release`
- struct `Mirror`
- struct `MirrorGroup`
- fn `fetch_releases()`
- fn `fetch_mirrors()`
- fn `group_mirrors()`
- fn `render_ipxe()`
- fn `generate_ipxe()`
