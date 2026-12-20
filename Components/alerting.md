# SigmaOS-alerting

**Engine:** `observability`  
**Category:** Debugging  
**Language:** rust

Comprehensive monitoring and alerting with rules, channels, incidents, escalation, and monitors

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alerting

## API surface

- enum `ChannelType`
- enum `ChannelStatus`
- struct `NotificationChannel`
- fn `new()`
- fn `set_config()`
- fn `get_config()`
- fn `remove_config()`
- fn `enable()`
- fn `disable()`
- fn `set_error()`
- fn `mark_used()`
- fn `is_enabled()`
- fn `is_disabled()`
- fn `has_error()`
- fn `get_age_seconds()`
- fn `get_time_since_update()`
- fn `get_time_since_last_use()`
- fn `get_config_count()`
- fn `has_config()`
- fn `get_error_rate()`
- enum `AlertStatus`
- enum `AlertSeverity`
- enum `AlertSource`
- struct `Alert`
- fn `set_description()`
- fn `set_source()`
- fn `set_rule_id()`
- fn `add_label()`
- fn `remove_label()`
- fn `get_label()`
- fn `add_annotation()`
- fn `remove_annotation()`
- fn `set_ends_at()`
- fn `set_silenced_until()`
- fn `resolve()`
- fn `silence()`
- fn `unsilence()`
- fn `is_firing()`
- fn `is_resolved()`
- fn `is_silenced()`
