# SigmaOS-herdr

**Engine:** `herdr`  
**Category:** Developer Tools  
**Language:** unknown

Herdr component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-herdr

## API surface

- struct `PaneRuntime`
- enum `WheelRouting`
- fn `shutdown()`
- fn `duplicate_handoff_fd()`
- fn `preserve_for_handoff()`
- fn `assume_handoff_ownership()`
- fn `set_handoff_reader_paused()`
- fn `pause_handoff_reader()`
- fn `handoff_runtime_state()`
- fn `handoff_history_ansi()`
- fn `apply_host_terminal_theme()`
- fn `apply_host_terminal_appearance()`
- fn `spawn()`
- fn `spawn_shell_command()`
- fn `spawn_argv_command()`
- fn `from_handoff_fd()`
- fn `begin_graceful_release()`
- fn `reset_agent_detection()`
- fn `set_full_lifecycle_authority_active()`
- fn `resize()`
- fn `nudge_child_redraw_after_handoff()`
- fn `scroll_up()`
- fn `scroll_down()`
- fn `scroll_reset()`
- fn `set_scroll_offset_from_bottom()`
- fn `scroll_metrics()`
- fn `input_state()`
- fn `alternate_screen_active()`
- fn `cursor_state()`
- fn `synchronized_output_active()`
- fn `visible_text()`
- fn `visible_ansi()`
- fn `detection_text()`
- fn `terminal_title()`
- fn `agent_osc_title()`
- fn `agent_osc_progress()`
- fn `recent_text()`
- fn `recent_unwrapped_ansi()`
- fn `snapshot_history()`
- fn `extract_selection()`
