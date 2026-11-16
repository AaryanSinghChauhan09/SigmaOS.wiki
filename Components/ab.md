# SigmaOS-ab

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-ab.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ab

## API surface

- struct `BenchmarkConfig`
- struct `BenchmarkResult`
- struct `Benchmark`
- struct `BenchConfig`
- struct `TargetConfig`
- struct `SslConfig`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `BenchManager`
- struct `ManagerExport`
- struct `Options`
- struct `HttpHeader`
- struct `HttpResponse`
- struct `HttpRequest`
- struct `BenchStats`
- struct `LatencyStats`
- struct `ThroughputStats`
- enum `BenchmarkState`
- enum `Mode`
- enum `HttpMethod`
- fn `add_header()`
- fn `add_request()`
- fn `add_response()`
- fn `avg_response_time()`
- fn `bytes_per_second()`
- fn `clear_requests_responses()`
- fn `create_bench_config()`
- fn `create_benchmark()`
- fn `create_ssl_config()`
- fn `create_target_config()`
- fn `delete_benchmark()`
- fn `disable_keep_alive()`
- fn `disable_ssl()`
- fn `disable_verify()`
- fn `enable_keep_alive()`
- fn `enable_ssl()`
- fn `enable_verify()`
- fn `error_rate()`
- fn `export_data()`
- fn `fail()`
- fn `fail_benchmark()`
- fn `get_age_seconds()`
- fn `get_benchmark()`
- fn `get_benchmark_mut()`
- fn `get_benchmarks_by_state()`
