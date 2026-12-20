# SigmaOS-arc-browser

**Engine:** `Rust`  
**Category:** Browser  
**Language:** 

Browser argv[0] compat layer — family detection, arg translation, UA strings

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-arc-browser

## API surface

- enum `BrowserFamily`
- fn `engine_token()`
- fn `uses_chromium_flags()`
- struct `BrowserSpec`
- fn `detect_argv0()`
- fn `detect_cmd()`
- struct `BrowserInvocation`
- fn `translate_args()`
- fn `build_invocation()`
- fn `user_agent()`
- fn `find_backend()`
- fn `run_backend()`
