# SigmaOS-mangohud

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-mangohud component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mangohud

## API surface

- struct `Metric`
- fn `new()`
- fn `update()`
- fn `average()`
- fn `range()`
- fn `display()`
- struct `GpuMetrics`
- fn `memory_percent()`
- struct `CpuMetrics`
- struct `RamMetrics`
- fn `usage_percent()`
- struct `FrameMetrics`
- fn `fps_from_frametime()`
- enum `DisplayMetric`
- fn `label()`
- enum `OverlayPosition`
- struct `OverlayConfig`
- struct `MangoHud`
- fn `register_metric()`
- fn `update_metric()`
- fn `get_metric()`
- fn `update_gpu()`
- fn `update_cpu()`
- fn `update_ram()`
- fn `update_frame()`
- fn `toggle()`
- fn `show()`
- fn `hide()`
- fn `is_visible()`
- fn `config()`
- fn `set_config()`
- fn `current_values()`
- fn `render_text()`
- fn `toggle_count()`
- fn `reset()`
- struct `Sample`
- fn `collect()`
- fn `watch()`
- fn `render()`
