# SigmaOS-traveling-ruby

**Engine:** `gui_toolkit`  
**Category:** Platform  
**Language:** rust

Ruby toolchain — Gemfile/lock parsing, version requirements, resolver

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-traveling-ruby

## API surface

- struct `Requirement`
- fn `parse()`
- fn `satisfied_by()`
- struct `Version`
- struct `Dependency`
- enum `Source`
- fn `parse_gemfile_line()`
- fn `parse_gemfile()`
- fn `parse_lock_specs()`
- fn `resolve()`
- fn `find_backend()`
- fn `run_backend()`
