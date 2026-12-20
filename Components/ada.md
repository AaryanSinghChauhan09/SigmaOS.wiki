# SigmaOS-ada

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides Ada language support including compiler integration, package management, and runtime support.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ada

## API surface

- struct `AdaPackage`
- struct `CompilationUnit`
- enum `UnitType`
- enum `CompilationStatus`
- struct `CompilationError`
- enum `ErrorSeverity`
- struct `CompilationWarning`
- enum `WarningType`
- struct `AdaCompiler`
- fn `new()`
- fn `with_name()`
- fn `add_compilation_unit()`
- fn `remove_compilation_unit()`
- fn `get_compilation_unit()`
- fn `get_compilation_unit_mut()`
- fn `get_all_compilation_units()`
- fn `compile_unit()`
- fn `compile_all()`
- fn `add_package()`
- fn `get_package()`
- fn `get_all_packages()`
- fn `set_option()`
- fn `remove_option()`
- fn `add_include_path()`
- fn `add_library_path()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- fn `save_to()`
- fn `load_from()`
- struct `CompilerStatistics`
- struct `CompilerExport`
