# SigmaOS-omarchy-service-deployer

**Engine:** `service_deployer`  
**Category:** Utilities  
**Language:** `rust`

Service Deployer for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-service-deployer

## API surface

- struct `ServiceDef`
- struct `HostBackend`
- struct `FakeBackend`
- struct `OmarchyServiceDeployer`
- struct `DeployRecord`
- enum `RestartPolicy`
- enum `ServiceState`
- enum `DeployError`
- trait `DeployBackend`
- fn `as_str()`
- fn `parse()`
- fn `new()`
- fn `render_unit()`
- fn `add_service()`
- fn `remove_service()`
- fn `service()`
- fn `services()`
- fn `deploy_order()`
- fn `deploy()`
- fn `undeploy()`
- fn `restart()`
- fn `status()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
