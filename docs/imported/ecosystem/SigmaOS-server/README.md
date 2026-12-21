# SigmaOS server

This crate is currently a `no_std` identity scaffold. Its library constructs a
`Component` named `SigmaOS-server`; it does not open a network listener, serve
requests, or manage a server process. The inline unit test checks only the
fixed name.

## Build

```sh
cargo check --lib
```

## License

Apache-2.0. See [`Cargo.toml`](https://github.com/AaryanSinghChauhan09/SigmaOS-server/blob/main/Cargo.toml).

