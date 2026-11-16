# SigmaOS-docker

**Engine:** `virtualization`  
**Category:** Virtualization  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-docker

## API surface

- struct `BuildStep`
- struct `BuildContext`
- struct `BuildResult`
- struct `ComposeService`
- struct `ComposeFile`
- struct `ContainerConfig`
- struct `ContainerStats`
- struct `Container`
- struct `ImageLayer`
- struct `ImageConfig`
- struct `Image`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `DockerManager`
- struct `ManagerExport`
- struct `NetworkConfig`
- struct `Network`
- struct `Options`
- struct `SwarmNode`
- struct `SwarmService`
- enum `BuildState`
- enum `StepStatus`
- enum `ComposeState`
- enum `ContainerState`
- enum `ImageState`
- enum `NetworkDriver`
- enum `NetworkState`
- enum `Mode`
- enum `SwarmState`
- enum `NodeRole`
- enum `NodeStatus`
- enum `ServiceState`
- enum `VolumeState`
- fn `activate()`
- fn `add_build_arg()`
- fn `add_container()`
- fn `add_dependency()`
- fn `add_env()`
- fn `add_label()`
- fn `add_layer()`
- fn `add_node()`
- fn `add_port()`
- fn `add_service()`
- fn `add_step()`
- fn `add_swarm_node()`
- fn `add_swarm_service()`
- fn `add_volume()`
- fn `cancel_build()`
- fn `complete()`
- fn `complete_build()`
- fn `connect_container_to_network()`
- fn `create_build()`
- fn `create_compose_file()`
- fn `create_container()`
- fn `create_container_with_config()`
- fn `create_network()`
- fn `create_volume()`
- fn `deactivate()`
