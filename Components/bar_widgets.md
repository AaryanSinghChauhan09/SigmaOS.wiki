# SigmaOS-bar_widgets

**Engine:** `plugin_registry`  
**Category:** Utilities  
**Language:** rust

A Rust status-bar widget state model. The crate exposes widget positions and interaction metadata, widget configuration and visibility state, and a manager for organizing widgets in left, center, and right groups.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bar_widgets

## API surface

- struct `BarWidget`
- struct `BarWidgetsManager`
- struct `WidgetStatistics`
- enum `BarPosition`
- enum `WidgetInteraction`
- fn `disable()`
- fn `disable_widget()`
- fn `enable()`
- fn `enable_widget()`
- fn `get_config()`
- fn `get_enabled_widgets()`
- fn `get_statistics()`
- fn `get_visible_widgets()`
- fn `get_widget()`
- fn `get_widgets()`
- fn `get_widgets_by_position()`
- fn `hide()`
- fn `hide_widget()`
- fn `move_to()`
- fn `move_widget()`
- fn `new()`
- fn `register_widget()`
- fn `remove_widget()`
- fn `reorder_widgets()`
- fn `set_config()`
- fn `show()`
- fn `show_widget()`
- fn `with_config()`
- fn `with_icon()`
- fn `with_interactions()`
