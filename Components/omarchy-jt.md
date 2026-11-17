# SigmaOS-omarchy-jt

**Engine:** `job_tracker`  
**Category:** Utilities  
**Language:** `rust`

Job tracker for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-job-tracker

## API surface

- struct `Job`
- struct `OmarchyJt`
- enum `JobState`
- enum `Priority`
- enum `JtError`
- enum `JobFilter`
- fn `label()`
- fn `parse()`
- fn `transitions()`
- fn `is_terminal()`
- fn `rank()`
- fn `is_overdue()`
- fn `can_transition()`
- fn `new()`
- fn `add_job()`
- fn `get()`
- fn `get_mut()`
- fn `describe()`
- fn `set_due()`
- fn `set_priority()`
- fn `add_tag()`
- fn `remove_tag()`
- fn `add_dependency()`
- fn `deps_satisfied()`
- fn `transition()`
- fn `fail()`
- fn `retry()`
- fn `list()`
- fn `next_runnable()`
- fn `stats()`
- fn `render_list()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
