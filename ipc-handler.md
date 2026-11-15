# IPC Handler

## Architecture
SigmaOS IPC uses Unix domain sockets at `/run/sigmaos/ipc.sock`.

## Protocol
Messages are length-prefixed JSON: `[u32 length][JSON payload]`.

## Handler Registration
```rust
ipc::register_handler("shutdown", |msg| { /* ... */ });
ipc::register_handler("reload-config", |msg| { /* ... */ });
```

## Security
Socket owned by `root:sigmaos` with permissions `0660`.
Access controlled by supplementary group membership.
