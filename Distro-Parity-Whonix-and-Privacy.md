# Distro Parity & Gap Analysis: SigmaOS vs. Whonix

> **Executive Summary**: Whonix is a specialized security and anonymity platform based on Debian/Kicksecure that enforces strong isolation through a two-tier architecture: a **Whonix-Gateway** running Tor and routing duties, and an isolated **Whonix-Workstation** running user applications. The Workstation is strictly partitioned from the physical network and is architecturally incapable of observing the host's real IP address. SigmaOS cannot claim parity with Whonix simply by packaging Tor, a VPN client, or sandbox profiles; true parity requires an explicit threat model, fail-closed routing, virtualized isolation boundaries, automated leak-testing infrastructure, and hardened workstation profiles.

---

## 1. Comprehensive Architectural Comparison

| Dimension | SigmaOS (Current Baseline) | Whonix Production Architecture | SigmaOS Parity Roadmap |
|:---|:---|:---|:---|
| **Primary Goal** | General-purpose sovereign desktop & server OS. | Anonymity, anti-surveillance, and leak prevention. | Multi-tier security profiles: Workstation, Gateway, and Privacy Sandbox. |
| **Network Architecture** | Monolithic network stack & packet filter in development. | Dedicated Gateway VM forces all traffic through Tor. | Two-tier virtual network topology: Gateway namespace/VM and Workstation namespace/VM. |
| **IP Leak Protection** | Untested in adversarial environments; clearnet defaults. | Workstation has zero knowledge of real IP or MAC address. | Fail-closed network namespace where physical interfaces are inaccessible to apps. |
| **DNS Protection** | Relies on standard libc resolver and upstream DHCP DNS. | Gateway-controlled Stream Isolation and Tor DNSPort resolution. | Transparent DNS interception redirecting all port 53 traffic to local onion resolver. |
| **Isolation Boundary** | Process namespaces, Landlock, and seccomp filters. | Hypervisor-enforced VM boundaries (KVM/VirtualBox/Qubes). | MicroVM isolation using KVM/virtio and unprivileged container jails. |
| **Threat Model** | Broad security charter; implicit adversary boundaries. | Explicit threat model: compromised workstation cannot leak real identity. | Formally documented threat model specifying trusted computing base and adversary classes. |
| **Gateway Role** | Single-node OS running desktop and network services together. | Gateway is strictly non-interactive, running Tor and routing only. | Dedicated headless `SigmaOS-anonymity-gateway` image and system service. |
| **Workstation Role** | Standard desktop session running Zenith and Wayland apps. | Hardened Debian Workstation with anti-fingerprinting configs. | Stripped `SigmaOS-workstation` profile with hardware identifiers redacted. |
| **Virtualization** | Microkernel/hypervisor plans in prototype state. | Production KVM and VirtualBox XML configurations with virtio. | Automated virtio-net and vsock provisioning with disposable workspace spawning. |
| **Firewall Discipline** | Stateful packet filter (`pf`-inspired) scaffolded. | Strict two-interface iptables/nftables fail-closed ruleset. | Kernel-enforced default-drop policy: blocks all non-tunneled outgoing packets. |
| **Update Security** | Cryptographic package signature verification designed. | Signed APT repositories, Tor-delivered updates, tirdad random ISN. | Signify/Ed25519 repository manifests verified before atomic A/B installation. |
| **Privacy Defaults** | Standard system defaults with opt-in security features. | Zero clearnet fallback, disabled network discovery, randomized MAC. | Secure-by-default profile: disable mDNS, SSDP, telemetry, and link-local leaks. |
| **Forensics & Testing** | Standard unit tests in Rust; no leak-testing pipeline. | Automated leak-test suites validating TCP, UDP, ICMP, and DNS. | Continuous CI leak-test harness fuzzing routing tables and packet headers. |
| **Desktop Environment** | Zenith Wayland compositor and desktop apps in prototype. | XFCE on hardened Debian with Kicksecure apparmor profiles. | Hardened Wayland session with strict clipboard and IPC isolation. |
| **Hardware Access** | WIP drivers for GPU, Wi-Fi, NVMe, and USB. | Host hypervisor manages physical hardware; VMs use virtio shims. | Workstation VM has zero access to raw PCI/USB devices, preventing firmware leaks. |
| **Documentation Depth** | Architectural specifications and capability matrix files. | Extensive leak mitigation documentation and operational guides. | Comprehensive operational guide covering attack vectors, operational security, and recovery. |
| **Scope Discipline** | Ambitious full-stack OS (kernel, desktop, apps, tools). | Focused, laser-sharp isolation system composed of vetted parts. | Phased decoupling: establish verified isolation primitives before expanding apps. |

---

## 2. Threat Model & Trust Boundaries

Whonix operates on an unambiguous principle: **assume the application environment will be fully compromised (e.g., via zero-day browser exploit), and ensure that even an attacker with root privileges inside the workstation cannot deanonymize the user.**

SigmaOS codifies this security model across three explicit trust zones:

```mermaid
flowchart TD
    subgraph Host_Zone["Host / Hypervisor Layer (Trust Zone 0)"]
        PhysNet["Physical NIC (Clearnet / ISP)"]
        Hypervisor["KVM / Microkernel Hypervisor"]
    end

    subgraph Gateway_Zone["SigmaOS-Gateway (Trust Zone 1 - Network Only)"]
        GW_In["eth0: Virtual NAT to Host"]
        Tor_Daemon["Tor Routing Daemon / SOCKS5 / TransPort / DNSPort"]
        GW_FW["Fail-Closed Firewall (nftables / pf)"]
        GW_Out["eth1: Internal Isolated Virtual Switch (10.152.152.0/24)"]
    end

    subgraph Workstation_Zone["SigmaOS-Workstation (Trust Zone 2 - User Activity)"]
        WS_NIC["eth0: Internal Virtual Switch (10.152.152.11)"]
        WS_Filter["Local Stream Isolator & AppArmor / Pledge Sandbox"]
        Apps["Hardened Browser, LibreOffice, Terminal, Mail"]
    end

    PhysNet <--> GW_In
    GW_In <--> GW_FW
    GW_FW <--> Tor_Daemon
    Tor_Daemon <--> GW_Out
    GW_Out <--> WS_NIC
    WS_NIC <--> WS_Filter
    WS_Filter <--> Apps
```

### Trust Boundary Rules:
1. **Physical IP Secrecy**: The Workstation VM possesses no route, interface, or ioctl capable of inspecting the physical network hardware or public IP.
2. **Fail-Closed Guarantee**: If the Tor daemon or VPN tunnel drops, all gateway forwarding ceases instantly; clearnet traffic is never forwarded under any condition.
3. **No Direct Socket Access**: Raw socket creation is restricted by capability boundaries (`CAP_NET_RAW` denied) in the Workstation.
4. **Stream Isolation**: Distinct applications (e.g., browser vs. package manager) are mapped to isolated Tor circuits to prevent cross-identity correlation.
5. **Hardware Serial Sanitization**: Workstation VMs receive synthetic virtual DMI tables, sanitized MAC addresses, and masked CPUID serials to prevent hardware fingerprinting.

---

## 3. The Fourteen Critical SigmaOS Gaps & Mitigation Roadmap

### Gap 1: Formally Documented Threat Model
- **Failure Mode**: Building security features without specifying the adversary class (local eavesdropper, rogue exit node, nation-state ISP, compromised application).
- **Mitigation**: Publish `Threat-Model-and-Security-Boundaries.md` declaring protected assets, untrusted inputs, out-of-scope attacks (e.g., compromised host hardware), and failure responses.

### Gap 2: Network Topology Isolation (Gateway/Workstation Split)
- **Failure Mode**: Running the Tor client on the same operating system instance where untrusted browsers and user scripts execute.
- **Mitigation**: Decouple the networking stack into `SigmaOS-anonymity-gateway` (network-only appliance) and `SigmaOS-workstation` connected exclusively over an isolated virtual network bridge.

### Gap 3: Mandatory Fail-Closed Routing
- **Failure Mode**: Network drops or daemon crashes causing the routing engine to revert to default clearnet routing.
- **Mitigation**: The gateway packet filter is initialized with default-drop policy before the network interface is brought up. Forwarding rules require packets to egress strictly through local Tor `TransPort` (port 9040).

### Gap 4: Protocol & DNS Leak Elimination
- **Failure Mode**: UDP applications, WebRTC peer connections, or misconfigured DNS resolvers bypassing the proxy and revealing true ISP origin.
- **Mitigation**: 
  - Direct DNS interception redirecting UDP/TCP port 53 to Tor `DNSPort` (port 5353).
  - Explicit blocking of all outbound UDP packets at the gateway except Tor directory connections where explicitly allowed.
  - Disable WebRTC direct ICE candidates in browser builds.

### Gap 5: Virtual Machine & Disposable Workspace Boundaries
- **Failure Mode**: Relying solely on process namespaces or chroots where kernel privilege escalation grants host access.
- **Mitigation**: Implement `SigmaOS-virtualization` supporting lightweight QEMU/KVM microVMs with ephemeral copy-on-write overlay filesystems (`SigmaOS-disposable-workspaces`) discarded on logout.

### Gap 6: Gateway Role Specialization
- **Failure Mode**: Allowing user tools, desktop sessions, or compilers onto the gateway image, increasing attack surface.
- **Mitigation**: Headless, stripped base image containing only the minimal kernel, network drivers, Tor daemon, and firewall supervisor.

### Gap 7: Workstation Hardening & Fingerprint Reduction
- **Failure Mode**: Standard desktop installations expose localized timezone, font lists, screen dimensions, and machine IDs.
- **Mitigation**: Enforce UTC timezone globally, randomize hostname and machine-id at boot, lock screen resolution canvas reporting in the compositor, and restrict font enumeration.

### Gap 8: Cryptographic Update Security & Rollback
- **Failure Mode**: Updates downloaded over clearnet or without authenticated cryptographic manifests vulnerable to replay or tampering.
- **Mitigation**: Deliver updates exclusively over onion mirrors, verified with dual Ed25519 signify signatures, staged into inactive boot environments with automatic rollback on boot health-check failure.

### Gap 9: Automated Leak-Testing Infrastructure
- **Failure Mode**: Believing routing is secure without continuously verifying it with automated integration tests.
- **Mitigation**: Create `SigmaOS-leak-tests` running automated test suites simulating DNS leaks, IPv6 probing, ICMP traceroute leakage, and raw socket bypass attempts.

### Gap 10: Peripheral & Device Channel Policies
- **Failure Mode**: Exploits bridging isolation through shared clipboard, microphones, host file sharing, or USB dongles.
- **Mitigation**: Strict default-deny virtualization policy for host folders, audio input devices, and USB passthrough. Sanitized unidirectional clipboard sharing requiring explicit user confirmation.

### Gap 11: Security & Operational Documentation
- **Failure Mode**: Users misconfiguring applications or assuming false security guarantees.
- **Mitigation**: Maintain verified checklists in the wiki for daily operations, operational security rules, and incident recovery.

### Gap 12: Host Virtualization Engine Support
- **Failure Mode**: Inability to run on standard KVM, VirtualBox, or QEMU environments.
- **Mitigation**: Package pre-built `.qcow2` and `.vmdk` images with optimized virtio drivers and cloud-init / ignition auto-configuration.

### Gap 13: Secure System Defaults
- **Failure Mode**: Requiring manual user intervention to activate security features.
- **Mitigation**: Zero clearnet fallback, least-privilege service users, locked root accounts, disabled core dumps, and kernel memory sanitization (`page_poison=on`, `slab_nomerge`).

### Gap 14: Hardened Application Packaging
- **Failure Mode**: Applications expecting write access across the home directory or raw network access.
- **Mitigation**: Package applications with Landlock sandbox profiles restricting file write scope to explicit workspace folders and sockets to local Unix domain sockets.

---

## 4. Twelve-Repository Privacy & Isolation Architecture

```
SigmaOS Isolation & Anonymity Ecosystem
├── SigmaOS-privacy                 # Central privacy configuration daemon & policy coordinator
├── SigmaOS-anonymity-gateway       # Headless Tor routing gateway and virtual switch manager
├── SigmaOS-secure-network          # Fail-closed firewall rules, DNS proxy, and stream isolator
├── SigmaOS-leak-tests              # Continuous automated leak test suite (DNS, UDP, IPv6, ICMP)
├── SigmaOS-security-policy         # AppArmor, Landlock, and seccomp profile definitions
├── SigmaOS-virtualization          # KVM / microVM orchestrator and virtio network bridge
├── SigmaOS-disposable-workspaces   # Ephemeral COW overlay workspace manager
├── SigmaOS-hardened-browser        # Fingerprint-resistant browser build & profile manager
├── SigmaOS-secure-updater          # Onion-routed, Signify-verified atomic update engine
├── SigmaOS-forensics               # Anti-forensic RAM shredding and swap encryption daemon
├── SigmaOS-threat-model            # Formal security specifications, contract tests, and proofs
└── SigmaOS-security-docs           # Canonical security and operations guide in SigmaOS.wiki
```

---

## 5. Phased Implementation Sequence

The sovereign privacy architecture must be assembled in strict dependency order:

```mermaid
flowchart LR
    P1["1. Threat Model & Contracts"] --> P2["2. Isolated Gateway"]
    P2 --> P3["3. Fail-Closed Network"]
    P3 --> P4["4. Hardened Workstation"]
    P4 --> P5["5. VM Isolation Boundaries"]
    P5 --> P6["6. Leak-Test CI Harness"]
    P6 --> P7["7. Signed Onion Updates"]
    P7 --> P8["8. Hardened Applications"]
```

1. **Phase 1: Threat Model**: Specify adversary capabilities, trusted computing base, and cryptographic contracts.
2. **Phase 2: Isolated Gateway**: Deploy minimal headless image running Tor and internal virtual network switch.
3. **Phase 3: Fail-Closed Network**: Enforce default-drop firewall rules, DNS redirection, and UDP blocking.
4. **Phase 4: Hardened Workstation**: Strip hardware identifiers, standardize UTC/fonts/canvas, and enforce least privilege.
5. **Phase 5: VM Boundaries**: Implement KVM microVM orchestration with disposable COW overlays.
6. **Phase 6: Leak Tests**: Automate continuous verification of DNS, IPv6, ICMP, and stream isolation.
7. **Phase 7: Signed Onion Updates**: Implement atomic A/B updates delivered over Tor with cryptographic signatures.
8. **Phase 8: Hardened Applications**: Package user applications with Landlock sandboxes and isolated SOCKS5 circuits.
