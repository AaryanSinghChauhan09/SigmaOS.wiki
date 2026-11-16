# SigmaOS-podman

**Engine:** `virtualization`  
**Category:** Virtualization  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-podman

## API surface

- struct `BuildStep`
- struct `BuildContext`
- struct `BuildResult`
- struct `ContainerConfig`
- struct `ContainerStats`
- struct `Container`
- struct `ImageLayer`
- struct `ImageConfig`
- struct `Image`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `PodmanManager`
- struct `ManagerExport`
- struct `NetworkConfig`
- struct `Network`
- struct `Options`
- struct `PodConfig`
- struct `PodInfraContainer`
- struct `Pod`
- struct `VolumeConfig`
- enum `BuildState`
- enum `StepStatus`
- enum `ContainerState`
- enum `ImageState`
- enum `NetworkDriver`
- enum `NetworkState`
- enum `Mode`
- enum `PodState`
- enum `VolumeState`
- fn `activate()`
- fn `add_build_arg()`
- fn `add_container()`
- fn `add_container_to_pod()`
- fn `add_layer()`
- fn `add_step()`
- fn `cancel_build()`
- fn `complete()`
- fn `complete_build()`
- fn `connect_container_to_network()`
- fn `create_build()`
- fn `create_container()`
- fn `create_container_with_config()`
- fn `create_network()`
- fn `create_pod()`
- fn `create_volume()`
- fn `deactivate()`
- fn `disconnect_container_from_network()`
- fn `export_data()`
- fn `fail()`
- fn `fail_build()`
- fn `finish_pull()`
- fn `get_active_networks()`
- fn `get_age_seconds()`
- fn `get_build()`
