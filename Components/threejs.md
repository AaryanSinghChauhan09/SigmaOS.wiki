# SigmaOS-threejs

**Engine:** `Rust`  
**Category:** Runtime  
**Language:** 

three.js scene-graph model — nodes, transforms, materials, geometries

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-threejs

## API surface

- struct `Vec3`
- fn `new()`
- struct `Quat`
- fn `from_euler_xyz()`
- fn `rotate()`
- struct `Transform`
- enum `NodeKind`
- enum `LightType`
- enum `CameraSpec`
- struct `Node`
- struct `Scene`
- struct `Material`
- enum `Geometry`
- fn `add_node()`
- fn `roots()`
- fn `world_transform()`
- fn `subtree()`
- fn `find()`
- fn `stats()`
- struct `SceneStats`
- fn `compose()`
- fn `find_backend()`
- fn `run_backend()`
