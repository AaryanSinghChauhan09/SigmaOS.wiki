# SigmaOS-ethernet

**Engine:** `common_lib`  
**Category:** Network  
**Language:** rust

Ethernet II frame codec and ARP packet encode/decode for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ethernet

## API surface

- struct `MacAddr`
- struct `EthernetFrame`
- struct `VlanTag`
- struct `ArpPacket`
- enum `FrameError`
- fn `dei()`
- fn `encode()`
- fn `is_arp()`
- fn `is_broadcast()`
- fn `is_ethernet_ipv4()`
- fn `is_ipv4()`
- fn `is_multicast()`
- fn `is_vlan()`
- fn `parse()`
- fn `pcp()`
- fn `request()`
- fn `to_frame()`
- fn `to_string()`
- fn `vid()`
