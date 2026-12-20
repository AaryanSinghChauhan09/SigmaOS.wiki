# SigmaOS-mintnanny

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Parental-controls model — content filtering, time limits, usage tracking

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mintnanny

## API surface

- enum `FilterCategory`
- enum `FilterAction`
- enum `TimeLimitType`
- struct `UsageRecord`
- fn `new()`
- struct `FilterRule`
- fn `enable()`
- fn `disable()`
- fn `is_enabled()`
- struct `TimeLimit`
- fn `add_usage()`
- fn `reset_usage()`
- fn `is_exceeded()`
- fn `remaining_seconds()`
- struct `SigmaNanny`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_filter_rule()`
- fn `remove_filter_rule()`
- fn `get_filter_rule()`
- fn `list_filter_rules()`
- fn `list_filter_rules_by_category()`
- fn `list_enabled_filter_rules()`
- fn `enable_filter_rule()`
- fn `disable_filter_rule()`
- fn `check_content()`
- fn `add_time_limit()`
- fn `remove_time_limit()`
- fn `get_time_limit()`
- fn `list_time_limits()`
- fn `list_time_limits_by_user()`
- fn `list_time_limits_by_application()`
- fn `reset_time_limit()`
- fn `check_time_limit()`
- fn `record_usage()`
- fn `get_usage_by_user()`
- fn `get_usage_by_application()`
- fn `get_total_usage_time()`
- fn `filter_rule_count()`
