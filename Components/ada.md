# SigmaOS-ada

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-ada.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ada

## API surface

- struct `AdaPackage`
- struct `CompilationUnit`
- struct `CompilationError`
- struct `CompilationWarning`
- struct `AdaCompiler`
- struct `CompilerStatistics`
- struct `CompilerExport`
- enum `UnitType`
- enum `CompilationStatus`
- enum `ErrorSeverity`
- enum `WarningType`
- fn `add_compilation_unit()`
- fn `add_include_path()`
- fn `add_library_path()`
- fn `add_package()`
- fn `compile_all()`
- fn `compile_unit()`
- fn `export_data()`
- fn `get_all_compilation_units()`
- fn `get_all_packages()`
- fn `get_compilation_unit()`
- fn `get_compilation_unit_mut()`
- fn `get_package()`
- fn `get_statistics()`
- fn `import_data()`
- fn `new()`
- fn `remove_compilation_unit()`
- fn `remove_option()`
- fn `set_option()`
- fn `with_name()`
