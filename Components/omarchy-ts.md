# SigmaOS-omarchy-ts

**Engine:** `task_scheduler`  
**Category:** Utilities  
**Language:** `rust`

Task scheduler for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-task-scheduler

## API surface

- struct `ScheduledJob`
- struct `CronField`
- struct `CronExpr`
- struct `OmarchyScheduler`
- enum `ScheduleKind`
- enum `SchedError`
- fn `label()`
- fn `parse_cron()`
- fn `named_interval()`
- fn `parse_interval()`
- fn `classify()`
- fn `cron_matches()`
- fn `next_run()`
- fn `new()`
- fn `job()`
- fn `jobs()`
- fn `enabled()`
- fn `add()`
- fn `remove()`
- fn `enable()`
- fn `mark_run()`
- fn `due()`
- fn `render_crontab()`
- fn `next()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `now()`
- fn `status_line()`
