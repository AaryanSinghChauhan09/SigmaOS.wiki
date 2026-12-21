# SigmaOS-arch-release-promotion

Release promotion and signing pipeline

Part of the [SigmaOS](https://github.com/AaryanSinghChauhan09) modular operating-system
ecosystem, inspired by the Arch Linux project layout (`archlinux/arch-release-promotion`).

## Principles

- Single Responsibility — one component, one repository
- Secure by default, fail-fast, defensive programming
- Memory-safe Rust implementation
- Deterministic, self-validating tests (arrange-act-assert)
- Stable API surface, loose coupling, high cohesion

## Build & Test

```sh
cargo build
cargo test
```

## License

MIT — see [LICENSE](https://github.com/AaryanSinghChauhan09/SigmaOS-arch-release-promotion/tree/main/LICENSE).
