# SigmaOS-gobject

**Engine:** `Rust`  
**Category:** Library  
**Language:** 

GObject-style type system — GType hierarchy, signals, ParamSpec validation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-gobject

## API surface

- enum `Fundamental`
- fn `from_name()`
- struct `TypeInfo`
- struct `SignalInfo`
- struct `SignalFlags`
- enum `PropertyValue`
- struct `ParamSpec`
- enum `SpecKind`
- fn `validate()`
- fn `default_value()`
- enum `SpecError`
- struct `TypeRegistry`
- fn `new()`
- fn `register()`
- fn `add_interface()`
- fn `type_by_name()`
- fn `info()`
- fn `is_a()`
- fn `conforms_to()`
- fn `add_signal()`
- fn `add_property()`
- fn `instantiate()`
- fn `set_property()`
- fn `get_property()`
- fn `emit_signal()`
- enum `RegError`
- enum `SetError`
- fn `find_backend()`
- fn `run_backend()`
