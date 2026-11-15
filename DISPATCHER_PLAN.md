# IPC Dispatcher Plan

## Architecture
The SigmaOS IPC dispatcher is a Rust async runtime that routes messages between kernel components, the shell, and the desktop compositor.

## Message Types
| Type | Priority | Handler |
|------|----------|---------|
| SIGTERM | Critical | signal_handler::term |
| IPC_SOCKET | High | ipc::dispatch_socket |
| DBUS_MSG | Normal | dbus::route |
| WAYLAND_EVENT | Normal | wayland::handle |
| TIMER_TICK | Low | scheduler::tick |

## Implementation
Uses `tokio` mpsc channels for async dispatch. Each subsystem registers a handler at boot. Dispatcher maintains a priority queue ordered by urgency + arrival time.
