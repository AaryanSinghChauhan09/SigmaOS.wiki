# SigmaOS embedded

This crate is currently a `no_std` identity scaffold. Its library constructs a
`Component` named `SigmaOS-embedded`; it does not provide an embedded runtime,
board support package, or device drivers. The inline unit test checks only the
fixed name.

## Build

```sh
cargo check --lib
```

## License

Apache-2.0. See [`Cargo.toml`](https://github.com/AaryanSinghChauhan09/SigmaOS-embedded/blob/main/Cargo.toml).

