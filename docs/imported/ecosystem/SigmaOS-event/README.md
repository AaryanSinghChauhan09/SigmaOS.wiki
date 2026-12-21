# SigmaOS event

This crate is currently a `no_std` identity scaffold. Its library constructs a
`Component` named `SigmaOS-event`; it does not define an event queue, dispatch
events, or connect to an operating system event source. The inline unit test
checks only the fixed name.

## Build

```sh
cargo check --lib
```

## License

Apache-2.0. See [`Cargo.toml`](https://github.com/AaryanSinghChauhan09/SigmaOS-event/blob/main/Cargo.toml).

