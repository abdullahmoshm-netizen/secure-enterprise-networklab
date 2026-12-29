# Enterprise Network Infrastructure Lab

A practical enterprise network infrastructure lab designed and implemented using Cisco Packet Tracer.

## Project Overview

This project demonstrates a single-site enterprise network with VLAN segmentation, Layer 3 switching, inter-VLAN routing, network services, and access-layer security.

## Network Topology

The network consists of:
- 1 Edge Router
- 1 Layer 3 Distribution Switch
- 2 Access Switches
- 1 Server
- 6 End Devices

## Technologies & Features

- VLAN Segmentation
- Layer 3 Switching
- Inter-VLAN Routing
- 802.1Q Trunking
- DHCP Configuration
- DNS Configuration
- Port Security
- Sticky MAC Address Learning
- Network Connectivity Testing

## VLAN & IP Addressing

| VLAN | Name | Network | Default Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | USERS | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.1 |

**Server Configuration:**
- IP Address: `192.168.30.10`
- DNS Server: `192.168.30.10`
- DHCP Services: Enabled

## Network Security

Port Security is configured on access ports using:
- Maximum of one secure MAC address per port.
- Sticky MAC address learning.
- Restrict violation mode.

## Verification & Testing

The following tests were performed:
- DHCP address assignment.
- DNS hostname resolution.
- Inter-VLAN connectivity.
- Server reachability using IP address.
- Hostname-based ping testing.
- Port Security verification.

## Project Files

- `Cisco Network Project.pkt` – Cisco Packet Tracer project file.
- `Cisco Network Project3.pdf` – Project documentation and implementation details.

## Tools

- Cisco Packet Tracer

## Author

**Abdullah AlMethan**
