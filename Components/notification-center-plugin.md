# SigmaOS-notification-center-plugin

**Engine:** `notify`  
**Category:** Desktop/UI  
**Language:** shell

Notification centre plugin (history, do-not-disturb)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-notification-center-plugin

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `Urgency`
- struct `Notification`
- enum `NotificationError`
- struct `NotificationCenter`
- fn `new()`
- fn `set_dnd()`
- fn `is_dnd_active()`
- fn `post()`
- fn `mark_read()`
- fn `dismiss()`
- fn `clear_all()`
- fn `len()`
- fn `is_empty()`
- fn `unread_count()`
- fn `history()`
- enum `PluginError`
- trait `Plugin`
- struct `NotificationCenterPlugin`
- struct `PluginRegistry`
- fn `register()`
- fn `run()`
- fn `names()`
- struct `Component`
- fn `name()`
