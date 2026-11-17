# SigmaOS-omarchy-dev-tools

**Engine:** `dev_tools`  
**Category:** Developer Tools  
**Language:** `rust`

Development tools for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-dev-tools

## API surface

- struct `Tool`
- struct `Toolchain`
- struct `ProjectEnv`
- struct `OmarchyDevTools`
- enum `ToolKind`
- enum `DevError`
- fn `label()`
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
