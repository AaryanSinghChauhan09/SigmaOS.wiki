# SigmaOS-dev-tools

**Engine:** `dev_tools`  
**Category:** Developer Tools  
**Language:** shell

Developer toolchain helpers

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-dev-tools

## API surface

- enum `ToolKind`
- fn `label()`
- struct `Tool`
- struct `Toolchain`
- enum `DevError`
- struct `ProjectEnv`
- struct `SigmaOSDevTools`
- fn `new()`
- fn `tool()`
- fn `tools()`
- fn `tools_of()`
- fn `installed()`
- fn `missing()`
- fn `add_toolchain()`
- fn `toolchain()`
- fn `toolchains()`
- fn `toolchains_of()`
- fn `default_toolchain()`
- fn `set_default()`
- fn `remove_toolchain()`
- fn `set_project()`
- fn `project()`
- fn `projects()`
- fn `path_additions()`
- fn `render_env()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
