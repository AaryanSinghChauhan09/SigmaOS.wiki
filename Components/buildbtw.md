# SigmaOS-buildbtw

**Engine:** `build_ci`  
**Category:** DevOps  
**Language:** rust

SigmaOS buildbtw component (Arch Linux inspired) (upstream: archlinux/buildbtw)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-buildbtw

## API surface

- enum `BuildbtwError`
- struct `State`
- fn `start()`
- fn `stop()`
- struct `ScheduleReport`
- struct `JobQueue`
- fn `new()`
- fn `enqueue()`
- fn `get()`
- fn `get_mut()`
- fn `by_state()`
- fn `pending()`
- fn `schedule_pending()`
- fn `needs_attention()`
- struct `RepoArch`
- enum `JobState`
- fn `next_states()`
- fn `can_transition()`
- struct `BuildJob`
- fn `transition()`
- fn `build_commands()`
