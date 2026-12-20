# SigmaOS-ssh-port-forward-plugin

**Engine:** `ssh_forward`  
**Category:** Network  
**Language:** shell

SSH port-forward manager plugin

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ssh-port-forward-plugin

## API surface

- struct `SshTunnel`
- enum `ForwardDirection`
- fn `flag()`
- struct `PortForwardManager`
- fn `parse_forward_spec()`
- fn `parse_ssh_config()`
- fn `parse_ssh_args()`
- fn `bound_ports()`
- fn `new()`
- fn `create_tunnel()`
- fn `add_tunnel()`
- fn `tunnels()`
- fn `start_tunnel()`
- fn `stop_tunnel()`
- fn `conflicts()`
- fn `ssh_command()`
