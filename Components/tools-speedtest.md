# SigmaOS-tools-speedtest

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Tools speedtest - Network speed test client (omacom/omarchy-speedtest parity) (upstream: omacom/omarchy-speedtest)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-speedtest

## API surface

- enum `SpeedtestError`
- struct `PingSample`
- struct `LatencyStats`
- fn `ping_stats()`
- fn `download_bytes()`
- fn `upload_bytes()`
- fn `format_throughput()`
- enum `ThroughputUnit`
- struct `SpeedResult`
- fn `report()`
- fn `sparkline()`
- fn `bar_chart()`
- fn `report_with_spark()`
