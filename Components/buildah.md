# SigmaOS-buildah

**Engine:** `build_ci`  
**Category:** DevOps  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-buildah

## API surface

- struct `BuildInfo`
- struct `BuildResult`
- struct `Builder`
- struct `ContainerConfig`
- struct `Container`
- struct `ImageInfo`
- struct `Image`
- struct `Layer`
- struct `ManagerStatistics`
- struct `BuildahManager`
- struct `ManagerExport`
- struct `Mount`
- struct `Options`
- struct `Model`
- enum `BuilderState`
- enum `BuildStep`
- enum `ContainerState`
- enum `ImageKind`
- enum `ImageState`
- enum `LayerKind`
- enum `MountKind`
- enum `MountState`
- enum `Mode`
- fn `add_build_step()`
- fn `add_builder()`
- fn `add_container()`
- fn `add_image()`
- fn `add_mount()`
- fn `add_step()`
- fn `available()`
- fn `build()`
- fn `commit()`
- fn `exit()`
- fn `export_data()`
- fn `fail()`
- fn `from()`
- fn `get_age_seconds()`
- fn `get_available_images()`
- fn `get_builder()`
- fn `get_builder_mut()`
- fn `get_container()`
- fn `get_container_mut()`
- fn `get_containers_by_state()`
- fn `get_full_name()`
- fn `get_image()`
- fn `get_image_mut()`
- fn `get_images_by_state()`
- fn `get_mount()`
