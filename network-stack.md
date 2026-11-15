# Network Stack Component

## Overview

The SigmaOS Network Stack provides comprehensive networking capabilities inspired by Arch Linux's networking tools. It supports multiple network protocols, configuration methods, and management interfaces while maintaining simplicity and transparency.

## Architecture

### Design Principles

- **Protocol Support**: Support for standard networking protocols
- **Configuration Simplicity**: Simple, text-based configuration
- **User Control**: Users have full control over network settings
- **Transparency**: All network operations are visible
- **Modularity**: Network components can be extended
- **Security**: Built-in security features

### Network Stack Architecture

```
┌─────────────────────────────────────┐
│         Network Applications        │
├─────────────────────────────────────┤
│         Network Services            │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   DNS   │ │   DHCP  │ │   NAT   │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Network Protocols           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   TCP   │ │   UDP   │ │   ICMP  │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Network Interface           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Ethernet │ │   WiFi  │ │   VPN   │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Hardware Drivers            │
└─────────────────────────────────────┘
```

## API Reference

### Network Manager

```rust
/// Network manager
pub struct NetworkManager {
    pub interfaces: HashMap<String, NetworkInterface>,
    pub connections: HashMap<String, Connection>,
    pub routes: Vec<Route>,
    pub dns_config: DnsConfig,
    pub firewall: Firewall,
}

/// Create network manager
pub fn new() -> Result<NetworkManager, Error>

/// Initialize network manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Get network interfaces
pub fn get_interfaces(&self) -> Vec<&NetworkInterface>

/// Get active connections
pub fn get_connections(&self) -> Vec<&Connection>

/// Add connection
pub fn add_connection(&mut self, connection: Connection) -> Result<(), Error>

/// Remove connection
pub fn remove_connection(&mut self, name: &str) -> Result<(), Error>

/// Connect to network
pub fn connect(&mut self, connection_name: &str) -> Result<(), Error>

/// Disconnect from network
pub fn disconnect(&mut self, connection_name: &str) -> Result<(), Error>
```

### Network Interface

```rust
/// Network interface
pub struct NetworkInterface {
    pub name: String,
    pub mac_address: String,
    pub ip_addresses: Vec<IpAddress>,
    pub ipv6_addresses: Vec<Ipv6Address>,
    pub gateway: Option<IpAddress>,
    pub dns_servers: Vec<IpAddress>,
    pub mtu: u32,
    pub speed: u32,
    pub duplex: DuplexMode,
    pub operstate: OperState,
    pub wireless: bool,
    pub statistics: InterfaceStatistics,
}

/// IP address
pub struct IpAddress {
    pub address: Ipv4Addr,
    pub prefix_length: u8,
    pub gateway: Option<Ipv4Addr>,
}

/// IPv6 address
pub struct Ipv6Address {
    pub address: Ipv6Addr,
    pub prefix_length: u8,
    pub gateway: Option<Ipv6Addr>,
}

/// Interface statistics
pub struct InterfaceStatistics {
    pub rx_bytes: u64,
    pub tx_bytes: u64,
    pub rx_packets: u64,
    pub tx_packets: u64,
    pub rx_errors: u64,
    pub tx_errors: u64,
    pub rx_dropped: u64,
    pub tx_dropped: u64,
}
```

### Connection Management

```rust
/// Network connection
pub struct Connection {
    pub name: String,
    pub connection_type: ConnectionType,
    pub interface: String,
    pub ipv4_method: IpMethod,
    pub ipv6_method: IpMethod,
    pub ipv4_addresses: Vec<IpAddress>,
    pub ipv6_addresses: Vec<Ipv6Address>,
    pub dns_config: DnsConfig,
    pub mtu: Option<u32>,
    pub priority: i32,
    pub autoconnect: bool,
    pub state: ConnectionState,
}

/// Connection types
pub enum ConnectionType {
    Ethernet,
    Wifi,
    Bridge,
    Bond,
    Vlan,
    Tunnel,
    Pppoe,
    Vpn,
}

/// IP configuration methods
pub enum IpMethod {
    Dhcp,
    Static,
    Ipv4Ll,
    Ipv6Ll,
    Disabled,
    Auto6,
    Dhcp6,
}

/// Connection states
pub enum ConnectionState {
    Down,
    Connecting,
    Up,
    Failed,
    Unknown,
}
```

### DNS Configuration

```rust
/// DNS configuration
pub struct DnsConfig {
    pub nameservers: Vec<IpAddress>,
    pub search_domains: Vec<String>,
    pub domain: Option<String>,
    pub options: Vec<String>,
}

/// Add DNS server
pub fn add_nameserver(&mut self, nameserver: IpAddress) -> Result<(), Error>

/// Remove DNS server
pub fn remove_nameserver(&mut self, nameserver: IpAddress) -> Result<(), Error>

/// Set search domain
pub fn set_search_domain(&mut self, domain: String) -> Result<(), Error>

/// Set DNS domain
pub fn set_domain(&mut self, domain: String) -> Result<(), Error>
```

### Routing

```rust
/// Network route
pub struct Route {
    pub destination: IpAddress,
    pub gateway: Option<IpAddress>,
    pub interface: String,
    pub metric: u32,
    pub table: u32,
}

/// Add route
pub fn add_route(&mut self, route: Route) -> Result<(), Error>

/// Remove route
pub fn remove_route(&mut self, route: &Route) -> Result<(), Error>

/// Get routes
pub fn get_routes(&self) -> Vec<&Route>

/// Set default route
pub fn set_default_route(&mut self, gateway: IpAddress, interface: &str) -> Result<(), Error>
```

### Firewall

```rust
/// Firewall configuration
pub struct Firewall {
    pub rules: Vec<FirewallRule>,
    pub chains: HashMap<String, Vec<FirewallRule>>,
    pub enabled: bool,
}

/// Firewall rule
pub struct FirewallRule {
    pub action: FirewallAction,
    pub protocol: Protocol,
    pub source: Option<IpAddress>,
    pub destination: Option<IpAddress>,
    pub port: Option<u16>,
    pub interface: Option<String>,
}

/// Firewall actions
pub enum FirewallAction {
    Accept,
    Drop,
    Reject,
    Log,
}

/// Protocol types
pub enum Protocol {
    Tcp,
    Udp,
    Icmp,
    All,
}

/// Enable firewall
pub fn enable(&mut self) -> Result<(), Error>

/// Disable firewall
pub fn disable(&mut self) -> Result<(), Error>

/// Add firewall rule
pub fn add_rule(&mut self, rule: FirewallRule) -> Result<(), Error>

/// Remove firewall rule
pub fn remove_rule(&mut self, rule: &FirewallRule) -> Result<(), Error>
```

## Configuration

### Network Configuration

```rust
/// Network configuration
pub struct NetworkConfig {
    pub hostname: String,
    pub domain: Option<String>,
    pub dns_config: DnsConfig,
    pub connections: Vec<Connection>,
    pub routes: Vec<Route>,
    pub firewall: Firewall,
    pub dhcp_client: Option<DhcpClient>,
    pub dhcp_server: Option<DhcpServer>,
}

/// DHCP client configuration
pub struct DhcpClient {
    pub interface: String,
    pub client_id: Option<String>,
    pub hostname: Option<String>,
    pub domain_name: Option<String>,
    pub requested_options: Vec<u8>,
}

/// DHCP server configuration
pub struct DhcpServer {
    pub interface: String,
    pub subnet: String,
    pub range_start: IpAddress,
    pub range_end: IpAddress,
    pub lease_time: u32,
    pub dns_servers: Vec<IpAddress>,
    pub gateway: IpAddress,
}
```

## Usage Examples

### Basic Network Setup

```rust
use sigmaos_network::NetworkManager;
use sigmaos_network::config::NetworkConfig;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create network manager
    let mut nm = NetworkManager::new()?;
    nm.initialize()?;
    
    // Get interfaces
    let interfaces = nm.get_interfaces();
    for interface in interfaces {
        println!("Interface: {}", interface.name);
        println!("  MAC: {}", interface.mac_address);
        println!("  Status: {:?}", interface.operstate);
    }
    
    // Add Ethernet connection
    let connection = Connection::new()
        .name("eth0-connection")
        .connection_type(ConnectionType::Ethernet)
        .interface("eth0")
        .ipv4_method(IpMethod::Dhcp)
        .ipv6_method(IpMethod::Auto6)
        .autoconnect(true);
    
    nm.add_connection(connection)?;
    
    // Connect to network
    nm.connect("eth0-connection")?;
    
    println!("Connected to network");
    
    Ok(())
}
```

### Static IP Configuration

```rust
use sigmaos_network::NetworkManager;
use sigmaos_network::config::{Connection, IpAddress};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut nm = NetworkManager::new()?;
    nm.initialize()?;
    
    // Create static IP connection
    let connection = Connection::new()
        .name("static-ip")
        .connection_type(ConnectionType::Ethernet)
        .interface("eth0")
        .ipv4_method(IpMethod::Static)
        .ipv4_addresses(vec![
            IpAddress::new("192.168.1.100".parse()?, 24)
                .with_gateway("192.168.1.1".parse()?)
        ])
        .dns_config(DnsConfig::new()
            .nameserver("8.8.8.8".parse()?)
            .nameserver("8.8.4.4".parse()?));
    
    nm.add_connection(connection)?;
    nm.connect("static-ip")?;
    
    Ok(())
}
```

### WiFi Configuration

```rust
use sigmaos_network::NetworkManager;
use sigmaos_network::config::{Connection, ConnectionType};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut nm = NetworkManager::new()?;
    nm.initialize()?;
    
    // Create WiFi connection
    let connection = Connection::new()
        .name("home-wifi")
        .connection_type(ConnectionType::Wifi)
        .interface("wlan0")
        .ipv4_method(IpMethod::Dhcp)
        .ssid("HomeNetwork")
        .password("password123")
        .priority(10)
        .autoconnect(true);
    
    nm.add_connection(connection)?;
    
    // Connect to WiFi
    nm.connect("home-wifi")?;
    
    println!("Connected to WiFi network");
    
    Ok(())
}
```

### Firewall Configuration

```rust
use sigmaos_network::Firewall;
use sigmaos_network::config::{FirewallRule, FirewallAction, Protocol};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut firewall = Firewall::new()?;
    
    // Enable firewall
    firewall.enable()?;
    
    // Add rules
    firewall.add_rule(FirewallRule::new()
        .action(FirewallAction::Accept)
        .protocol(Protocol::Tcp)
        .port(22) // SSH
    )?;
    
    firewall.add_rule(FirewallRule::new()
        .action(FirewallAction::Accept)
        .protocol(Protocol::Tcp)
        .port(80) // HTTP
    )?;
    
    firewall.add_rule(FirewallRule::new()
        .action(FirewallAction::Accept)
        .protocol(Protocol::Tcp)
        .port(443) // HTTPS
    )?;
    
    // Drop all other traffic
    firewall.add_rule(FirewallRule::new()
        .action(FirewallAction::Drop)
        .protocol(Protocol::All)
    )?;
    
    println!("Firewall configured");
    
    Ok(())
}
```

### Network Monitoring

```rust
use sigmaos_network::NetworkManager;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let nm = NetworkManager::new()?;
    
    // Get interface statistics
    for interface in nm.get_interfaces() {
        println!("Interface: {}", interface.name);
        println!("  RX: {} bytes, {} packets", interface.statistics.rx_bytes, interface.statistics.rx_packets);
        println!("  TX: {} bytes, {} packets", interface.statistics.tx_bytes, interface.statistics.tx_packets);
        println!("  Errors: RX={}, TX={}", interface.statistics.rx_errors, interface.statistics.tx_errors);
    }
    
    // Get connection status
    for connection in nm.get_connections() {
        println!("Connection: {} ({:?})", connection.name, connection.state);
    }
    
    Ok(())
}
```

## Best Practices

### Network Configuration

1. **Use DHCP for simplicity**: Start with DHCP for easy setup
2. **Static IPs for servers**: Use static IPs for servers and infrastructure
3. **Secure DNS**: Use trusted DNS servers
4. **Enable firewall**: Always enable firewall for security
5. **Monitor traffic**: Monitor network traffic for anomalies

### Security

1. **Firewall rules**: Implement proper firewall rules
2. **Encryption**: Use VPNs for sensitive connections
3. **DNS security**: Use DNS over HTTPS/TLS when available
4. **Network segmentation**: Isolate different network segments
5. **Regular updates**: Keep network software updated

### Performance

1. **Optimize MTU**: Set appropriate MTU for your network
2. **Use quality of service**: Implement QoS for critical traffic
3. **Monitor bandwidth**: Monitor bandwidth usage and optimize
4. **Cache DNS**: Use local DNS caching
5. **Compression**: Enable compression where appropriate

## Troubleshooting

### Common Issues

1. **No network connection**: Check cable, WiFi signal, and IP configuration
2. **Slow speeds**: Check network congestion and bandwidth
3. **DNS resolution failures**: Check DNS server configuration
4. **Connection drops**: Check for interference and signal strength
5. **Firewall blocking**: Check firewall rules

### Debugging Tools

- **ping**: Test network connectivity
- **traceroute**: Trace network path
- **netstat**: Show network connections
- **tcpdump**: Capture network traffic
- **wireshark**: Analyze network packets

## See Also

- [Network Protocols](network-protocols.md) - Protocol implementations
- [DNS Configuration](dns-configuration.md) - DNS setup
- [Firewall Management](firewall-management.md) - Firewall rules
- [Network Monitoring](network-monitoring.md) - Traffic analysis
- [VPN Configuration](vpn-configuration.md) - VPN setup

---

*Last updated: $(date)*
*Version: 1.0.0*
