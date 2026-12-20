# SigmaOS-apt-get

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

apt-get command parser (update/install/remove/upgrade) with dry-run + error model.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-get

## API surface

- enum `AptError`
- enum `AptCommand`
- fn `parse()`
- fn `takes_packages()`
- struct `AptOptions`
- struct `AptInvocation`
- fn `flag_argv()`
