# SigmaOS-app-framework

**Engine:** `app_framework`  
**Category:** Desktop/UI  
**Language:** rust

Shared library for SigmaOS desktop applications providing widgets, layout primitives, theming, accessibility, and IPC

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-app-framework

## API surface

- enum `UiError`
- struct `UiTree`
- fn `parse()`
- fn `a11y_tree()`
- struct `Entry`
- fn `new()`
- fn `set_value()`
- struct `ListBox`
- fn `add_item()`
- fn `select()`
- fn `selected_item()`
- struct `Dialog`
- fn `show()`
- fn `close()`
- struct `IpcMessage`
- struct `IpcChannel`
- fn `send()`
- fn `receive()`
- fn `pending()`
- fn `is_empty()`
- struct `IpcBus`
- fn `create_channel()`
- fn `channel()`
- fn `channel_mut()`
- fn `broadcast()`
- trait `Widget`
- struct `AccessibilityNode`
- struct `Button`
- struct `Label`
- struct `Container`
- fn `add_child()`
- fn `child_count()`
- fn `children_widgets()`
- fn `child_accessibility_nodes()`
- struct `AppContext`
- fn `alloc_id()`
- fn `init_app_framework()`
- enum `Orientation`
- struct `LayoutBox`
- fn `add()`
