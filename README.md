# Enterprise Campus Network Design & Implementation

A Cisco Packet Tracer-based enterprise campus network project demonstrating the integration of routing, switching, network services, and security features in a multi-layer campus network.

## Project Overview

This project was designed to provide structured and reliable connectivity between the campus network, its VLAN-based user segments, and an external ISP network. The topology follows a hierarchical campus design with edge, core, distribution, and access layers.

The campus contains four user VLANs and connects to an external server network through an ISP-facing edge router.

## Network Topology

![Enterprise Campus Network Topology](Topology/Network-Topology.webp)

## Network Architecture

The topology contains the following components:

- **ISP Layer:** ISP-A router and the external server network (SRV1).
- **Edge Layer:** Edge router connecting the campus network to the ISP.
- **Core Layer:** Two core switches providing the campus core connectivity. HSRP is configured between them for gateway redundancy.
- **Distribution Layer:** DSW-1 connecting the core layer to the access layer.
- **Access Layer:** ASW-1 providing access connectivity to end devices.
- **End Devices:** Four PCs assigned to separate VLANs.

## VLAN Segmentation

| End Device | VLAN |
|---|---:|
| PC1 | 10 |
| PC2 | 20 |
| PC3 | 30 |
| PC4 | 40 |

Each VLAN is assigned a separate network. Inter-VLAN communication is provided using Switch Virtual Interfaces (SVIs).

> The exact IP subnet and gateway details for each VLAN will be added with the configuration documentation.

## Technologies and Implementation

| Technology | Implementation in this project |
|---|---|
| OSPF | Dynamic routing configured between the Edge Router and the Core Switches. |
| HSRP | Gateway redundancy configured between Core-SW-1 and Core-SW-2. Core-SW-1 is the active device and Core-SW-2 is the standby device. |
| VLAN | Four logical user VLANs: 10, 20, 30, and 40. |
| Inter-VLAN Routing | Implemented using SVIs on the Layer 3 core switches. |
| DHCP | DHCP services configured on Core-SW-1 to provide IP addresses to the VLANs. |
| NAT Overload (PAT) | Configured on the Edge Router to allow internal devices to access external networks using address translation. |
| ACL | Access Control Lists configured to control network traffic. Specific ACL rules will be documented with the device configurations. |
| Default Routing | Used for connectivity toward the external ISP network. |
| STP | Used to help prevent Layer 2 switching loops. |
| Network Redundancy | HSRP provides a redundant default-gateway arrangement at the core layer. |

### EtherChannel Design Note

EtherChannel was not implemented in this project. The design uses the available high-speed links for connectivity. The final device and interface details can be included in a future revision if needed.

## Project Objectives

- Design a structured, multi-layer enterprise campus network.
- Establish dynamic routing between the edge router and core switches.
- Segment users into separate VLANs.
- Enable communication between VLANs through SVI-based inter-VLAN routing.
- Provide automatic IP address allocation through DHCP.
- Provide external network access using NAT Overload (PAT).
- Improve gateway availability using HSRP.
- Apply ACLs to control network traffic.
- Verify connectivity between network segments and the external server network.

## Testing and Verification

Connectivity and the configured network services were tested successfully in Cisco Packet Tracer.

The project testing covered the implemented network functions, including:

- VLAN and inter-VLAN connectivity.
- DHCP address allocation.
- OSPF routing between the edge router and core switches.
- HSRP active/standby operation.
- NAT Overload (PAT) and external connectivity.
- ACL operation.
- End-to-end connectivity to the external server network.

Screenshots and command outputs can be added to the `Screenshots/` directory as the documentation is expanded.

## Tools

- Cisco Packet Tracer

## Repository Structure

```text
Enterprise-Campus-Network-Design/
├── README.md
├── Topology/
│   └── Network-Topology.webp
├── Configurations/
│   ├── Routers/
│   └── Switches/
├── Screenshots/
│   └── Testing/
└── Project-Files/
```

## Future Documentation Updates

The repository will be expanded with:

- Router and switch configuration commands.
- VLAN IP addressing and subnet details.
- OSPF, HSRP, DHCP, NAT, and ACL configuration evidence.
- Verification command outputs and testing screenshots.
- The Cisco Packet Tracer project file (`.pkt`).

## Project Status

**Network implementation and testing: completed.**  
**Configuration documentation and supporting evidence: to be added.**
