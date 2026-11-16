# SigmaOS-browser_handoff

**Engine:** `configurator`  
**Category:** System Services  
**Language:** rust

A Rust state model for browser choice and URL handoff. It represents default/custom browser selection, reports handoff outcomes, stores URLs deferred when no browser is configured, and provides host extraction helpers.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-browser_handoff

## API surface

- struct `BrowserHandoff`
- enum `DefaultBrowser`
- enum `HandoffOutcome`
- enum `HandoffError`
- fn `as_str()`
- fn `clear_deferred()`
- fn `copy_url_host()`
- fn `custom_name()`
- fn `default_browser()`
- fn `deferred_count()`
- fn `deferred_urls()`
- fn `effective_browser()`
- fn `handoff_url()`
- fn `handoffs()`
- fn `has_default_browser()`
- fn `new()`
- fn `retry_deferred()`
- fn `set_custom_browser()`
- fn `set_default_browser()`
- fn `ytdlp_host()`
