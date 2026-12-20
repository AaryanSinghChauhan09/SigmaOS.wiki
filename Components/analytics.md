# SigmaOS-analytics

**Engine:** `data_engineering`  
**Category:** Data Engineering  
**Language:** rust

Event aggregation and analytics with counters, histograms, and persistence

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-analytics

## API surface

- struct `Event`
- fn `new()`
- fn `with_value()`
- fn `with_tag()`
- enum `AnalyticsError`
- struct `Analytics`
- fn `record()`
- fn `event_count()`
- fn `get_counter()`
- fn `get_sum()`
- fn `count_by_category()`
- fn `histogram()`
- fn `save()`
- fn `load()`
