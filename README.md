
# Home Network Infrastructure Redesign

> A self-directed physical networking project applying CCNA concepts to dual-WAN redundancy, VLAN segmentation, IPv4 addressing, access control, and systematic network troubleshooting.

## Project Highlights

| Area | Implementation and Results |
|---|---|
| Network Architecture | Redesigned a flat LAN into a VLAN-based network |
| Network Segmentation | 6 configured VLAN networks |
| WAN Redundancy | 2 ISP connections; 3 of 3 failover and failback scenarios passed |
| Access Control | 12 IPv4 ACL rules configured |
| Inter-VLAN Validation | 10 restriction paths tested; 9 passed and 1 inconclusive |
| Wired DHCP Validation | 2 of 2 scenarios passed |
| Wireless Segmentation | 3 SSIDs mapped to dedicated VLANs; 3 of 3 validation scenarios passed |
| Infrastructure Management | 9 of 9 selected management connectivity checks passed |
| Troubleshooting | 9 documented troubleshooting cases |
| Technical Evidence | 52 numbered configuration and validation figures |

**Core Skills:** VLANs · IEEE 802.1Q · IPv4 Subnetting · DHCP · Inter-VLAN Routing · ACLs · Dual-WAN Failover · Wireless Networking · TCP/IP Troubleshooting · Technical Documentation

**Project Status:** Core implementation complete; selected operational and access control tests completed. Further security and performance validation is documented under Future Improvements.


## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Technologies and Skills](#technologies-and-skills)
- [Project Scope](#project-scope)
- [Previous Network Architecture — Before CCNA](#previous-network-architecture--before-ccna)
- [Redesigned Network Architecture — After CCNA](#redesigned-network-architecture--after-ccna)
- [VLAN and IP Addressing Design](#vlan-and-ip-addressing-design)
- [Practical Application of CCNA Concepts](#practical-application-of-ccna-concepts)
- [Network Access Control](#network-access-control)
- [Testing and Validation](#testing-and-validation)
- [Troubleshooting and Challenges](#troubleshooting-and-challenges)
- [Lessons Learned](#lessons-learned)
- [Future Improvements](#future-improvements)

## Project Overview

This project documents the evolution of my physical home network from a basic dual-WAN setup into a logically segmented network following my Cisco CCNA studies and certification.

My original network was designed primarily to provide internet redundancy through WAN failover. All connected devices shared a common LAN without dedicated VLAN segmentation.

After developing my understanding of networking fundamentals through CCNA preparation, I redesigned the existing infrastructure to apply these concepts in a real-world environment using TP-Link networking equipment.

The redesigned network incorporates VLAN segmentation, IPv4 subnetting, LAN configuration, DHCP, access control, and wireless network segmentation while retaining the existing dual-WAN infrastructure.

This project focuses on network architecture, design decisions, practical implementation, and technical validation rather than step-by-step configuration tutorials.

## Project Objectives

- Apply CCNA networking concepts to physical networking equipment.
- Transition from a flat network to a VLAN-based architecture.
- Organize devices into dedicated network segments based on their functions.
- Establish a structured IPv4 addressing and DHCP configuration.
- Manage network access through configured access control policies.
- Integrate wired and wireless connectivity into the segmented network.
- Retain internet redundancy through dual-WAN infrastructure.
- Establish a foundation for future home lab expansion.

## Technologies and Skills

**Networking:** VLANs, IPv4 subnetting, LAN configuration, DHCP, ACLs, dual-WAN failover, wireless networking, PoE, and network segmentation.

**Network Infrastructure:**
- TP-Link ER605 — Dual-WAN Router
- TP-Link TL-SG108PE — Managed PoE Switch
- TP-Link EAP610 AX1800 — Wireless Access Point

**Server Hardware:**
- Dell OptiPlex 3090 — Home Lab Server

**End Devices:**
- TP-Link VIGI C340 — IP Surveillance Camera
- Desktop computers and laptops
- Smartphones and tablets

**Configuration Environments:**
- TP-Link GUI — Physical network implementation
- Cisco IOS CLI — Cisco Packet Tracer practice


## Project Scope

This documentation represents a self-directed home network implementation designed to demonstrate practical networking knowledge, infrastructure design, configuration, troubleshooting, and validation.

It distinguishes between implemented configurations, verified results, and planned improvements.

## Previous Network Architecture — Before CCNA

### Network Overview

Before obtaining my CCNA certification, my home network was primarily designed to provide internet connectivity and redundancy through a dual-WAN failover configuration.

Both internet service providers were connected to a TP-Link ER605 router, while a TL-SG108PE switch provided connectivity to the access point, IP camera, laptop, and desktop computer.

The network followed a flat LAN architecture without dedicated VLAN segmentation.

Wireless devices could connect through the TP-Link EAP610 access point or directly to either ISP router's wireless network as an alternative connection option.

### Network Topology

```mermaid
flowchart TD
    ISP1["ISP 1 - Converge"]
    ISP2["ISP 2 - PLDT"]

    ISP1 --- R
    ISP2 --- R

    R["TP-Link ER605<br/>Dual-WAN Failover"]
    R --- SW["TP-Link TL-SG108PE"]

    subgraph LAN["Flat LAN - No VLAN Segmentation"]
        AP["TP-Link EAP610 AX1800"]
        CAM["TP-Link VIGI C340"]
        LAP["Laptop 1"]
        PC["Desktop"]
    end

    subgraph WLAN["Wireless Client Devices"]
        LAP2["Laptop 2"]
        MAC["MacBook Neo"]
        IPAD["iPad"]
        IP1["iPhone 1"]
        IP2["iPhone 2"]
        AND1["Android 1"]
        AND2["Android 2"]
    end

    SW --- AP
    SW --- CAM
    SW --- LAP
    SW --- PC

    AP -.-|Wireless| WLAN
    ISP1 -.-|Alternative Wi-Fi| WLAN
    ISP2 -.-|Alternative Wi-Fi| WLAN
```

*Solid lines represent wired connections. Dashed lines represent wireless connectivity.*

### Existing Configuration

- Dual-WAN failover for internet redundancy.
- Centralized wired connectivity through a network switch.
- Wireless connectivity through a dedicated access point.
- Shared LAN for connected devices.
- No dedicated VLAN segmentation.

### Design Limitations

Although the original network met my basic connectivity requirements, it had several architectural limitations:

- Lack of logical network segmentation.
- Personal devices and surveillance equipment shared the same LAN.
- No dedicated network segments for different device roles.
- Limited ability to implement granular inter-VLAN access control.

These limitations motivated me to redesign the network by applying the networking concepts I acquired during my CCNA studies.

## Redesigned Network Architecture — After CCNA

### Network Overview

Following my CCNA studies and certification, I redesigned my existing home network to apply networking concepts in a physical environment.

The redesigned architecture transitions from a flat LAN to a VLAN-based network, logically separating devices according to their functions and network access requirements.

The existing TP-Link ER605 and TL-SG108PE were retained, while the network configuration was expanded to incorporate VLAN segmentation, IPv4 subnetting, dedicated LANs, DHCP, ACLs, and wireless network segmentation.

The dual-WAN infrastructure was retained to support internet redundancy.

### Network Topology


```mermaid
flowchart TD
    ISP1["ISP 1 - Converge<br/>Home-WiFi-1"]
    ISP2["ISP 2 - PLDT<br/>Home-WiFi-2"]

    ISP1 ---|Primary WAN| R
    ISP2 ---|Backup WAN| R

    subgraph MGMT["VLAN 10 - Management"]
        R["TP-Link ER605<br/>Dual-WAN Router<br/>192.168.10.1"]
        SW["TP-Link TL-SG108PE<br/>PoE Switch<br/>192.168.10.2"]
        AP["TP-Link EAP610 AX1800<br/>Access Point<br/>192.168.10.3"]

        R ---|"Port 4<br/>Tagged: 10, 20, 30, 40, 50<br/>Untagged: 1"| SW
        SW ---|"Port 2 - PoE<br/>Tagged: 30, 40, 50<br/>Untagged: 10"| AP
    end

    subgraph LAN["VLAN 1 - Initial Configuration"]
        SETUP["Reserved Setup Port"]
    end

    subgraph SERVER["VLAN 20 - Servers"]
        SRV["Dell OptiPlex 3090<br/>Proxmox Home Lab"]
    end

    subgraph IOT["VLAN 30 - IoT"]
        CAM["TP-Link VIGI C340"]
        FUTURE["Future IoT Devices"]
    end

    subgraph GUEST["VLAN 40 - Guest"]
        G["Guest Devices"]
    end

    subgraph USER["VLAN 50 - HomeUsers"]
        LAP1["Laptop 1"]
        PC["Desktop PC"]

        subgraph WLAN["Wireless Devices"]
            LAP2["Laptop 2"]
            MAC["MacBook Neo"]
            IPAD["iPad"]
            IP1["iPhone 1"]
            IP2["iPhone 2"]
            AND1["Android 1"]
            AND2["Android 2"]
        end
    end

    SW ---|Port 1| SETUP
    SW ---|Port 7| SRV
    SW ---|Port 3 - PoE| CAM
    SW ---|Port 5| LAP1
    SW ---|Port 6| PC

    AP -.-|AP-2F-Room| WLAN
    AP -.-|Guest-WiFi| G
    AP -.-|IoT| FUTURE

    ISP1 -.-|Alternative Wi-Fi| WLAN
    ISP2 -.-|Alternative Wi-Fi| WLAN

    classDef planned stroke-dasharray:5 5
    class FUTURE planned
```

*Solid lines represent wired connections, while dashed lines represent wireless connectivity. Switch port labels refer to physical ports on the TL-SG108PE. Infrastructure devices are grouped according to their management VLAN.*

**Design Notes:**

- VLAN 1 is retained for initial configuration, with Port 1 reserved for temporary access.
- VLAN 10 serves as the dedicated infrastructure management network.
- Ports 2 and 4 carry multiple VLANs using IEEE 802.1Q tagging and corresponding untagged VLAN assignments.
- Port 8 provides dedicated wired access to the Management VLAN and is omitted from the diagram because no permanent endpoint is connected.
- Direct ISP wireless connections operate outside the ER605-managed VLAN architecture.
- Devices identified as future IoT devices represent planned expansion rather than currently installed equipment.

### Architectural Improvements

- Transitioned from a flat LAN to a VLAN-based network architecture.
- Organized network devices into dedicated logical segments.
- Established dedicated IP addressing and LAN configurations.
- Integrated DHCP for automatic IP address assignment.
- Applied ACLs to control communication between network segments.
- Extended VLAN segmentation to wireless connectivity through dedicated SSIDs.
- Retained the existing dual-WAN infrastructure.
- Established dedicated network segments for home lab services, surveillance, guests, and personal devices.
- Reserved a network segment for future IoT expansion.

## VLAN and IP Addressing Design

### Design Approach

I applied Variable Length Subnet Masking (VLSM) to allocate IPv4 subnets according to the estimated number of devices and future expansion requirements of each network segment.

Rather than assigning a /24 subnet to every network, I selected smaller subnet sizes, including /27, /28, and /29, based on their respective addressing requirements.

The addressing design incorporates all three RFC 1918 private IPv4 address ranges. Where applicable, I aligned the third octet with the VLAN ID to simplify network identification and troubleshooting.

Logical separation is implemented through VLAN membership, while communication between network segments is managed through routing and access control policies.

### Internal VLAN Allocation

| VLAN ID | Network Name | Purpose |
|---|---|---|
| 1 | LAN | Temporary network for initial configuration |
| 10 | Management | Network infrastructure management |
| 20 | Servers | Home lab servers and services |
| 30 | IoT | IP surveillance camera and future IoT devices |
| 40 | Guest | Guest wireless connectivity |
| 50 | Home Users | Personal wired and wireless devices |

### IPv4 Addressing Scheme

| VLAN | Network/CIDR | Subnet Mask | Default Gateway | DHCP Range |
|---|---|---|---|---|
| 1 | 192.168.0.32/29 | 255.255.255.248 | 192.168.0.33 | 192.168.0.34 |
| 10 | 192.168.10.0/28 | 255.255.255.240 | 192.168.10.1 | 192.168.10.2 – 192.168.10.14 |
| 20 | 10.10.20.0/27 | 255.255.255.224 | 10.10.20.1 | 10.10.20.2 – 10.10.20.30 |
| 30 | 172.16.30.0/28 | 255.255.255.240 | 172.16.30.1 | 172.16.30.2 – 172.16.30.14 |
| 40 | 192.168.40.0/27 | 255.255.255.224 | 192.168.40.1 | 192.168.40.2 – 192.168.40.30 |
| 50 | 10.10.50.0/28 | 255.255.255.240 | 10.10.50.1 | 10.10.50.2 – 10.10.50.14 |

VLAN 1 was used for initial configuration only, with a DHCP pool limited to a single address.

### Subnet Capacity Planning

| VLAN | Network Name | Prefix | Usable Host Addresses | Capacity After Gateway |
|---|---|---|---:|---:|
| 1 | LAN (Initial Setup) | /29 | 6 | 5 |
| 10 | Management | /28 | 14 | 13 |
| 20 | Servers | /27 | 30 | 29 |
| 30 | IoT | /28 | 14 | 13 |
| 40 | Guest | /27 | 30 | 29 |
| 50 | Home Users | /28 | 14 | 13 |

Subnet sizes were selected according to estimated device counts, functional requirements, and potential expansion.

The Servers and Guest networks were allocated larger subnets to accommodate additional virtual machines, network services, and simultaneous guest connections.

The Home Users network was allocated a /28 subnet to accommodate two wired and seven wireless devices, leaving four additional endpoint addresses after accounting for the default gateway.

The available host capacity represents the theoretical number of usable endpoint addresses and does not necessarily reflect the configured DHCP pool or reserved addresses.

### ISP-Side IP Addressing

Both ISP routers were assigned separate, non-overlapping private IPv4 subnets before being connected to the ER605 dual-WAN router.

| ISP | Role | Network/CIDR | Gateway | DHCP Range |
|---|---|---|---|---|
| Converge | Primary | 192.168.0.0/28 | 192.168.0.1 | 192.168.0.2 – 192.168.0.14 |
| PLDT | Backup | 192.168.0.16/28 | 192.168.0.17 | 192.168.0.18 – 192.168.0.30 |

I selected /28 subnets instead of /30 to accommodate additional household devices connecting directly to either ISP router through Wi-Fi or Ethernet.

This provides an alternative connectivity option when the downstream network infrastructure is unavailable, provided the ISP equipment and internet connection remain operational.

### Subnet Design Rationale

- **VLAN 1 — LAN:** Allocated for temporary access during the initial configuration.
- **VLAN 10 — Management:** Sized to accommodate existing network infrastructure and planned additional networking equipment.
- **VLAN 20 — Servers:** Allocated a larger subnet to support the home lab environment and potential virtual machines and network services.
- **VLAN 30 — IoT:** Sized for the existing surveillance camera and future IoT devices.
- **VLAN 40 — Guest:** Dedicated to guest wireless connectivity.
- **VLAN 50 — Home Users:** Sized for the existing wired and wireless personal devices, with additional capacity for expansion.

### LAN Configuration

The TP-Link ER605 serves as the central router for the internal VLAN networks. Six LAN networks were configured with their respective VLAN IDs, gateway addresses, subnet masks, and DHCP settings.

VLAN 1 was used during the initial configuration, while VLAN 10 was designated for infrastructure management.

DHCP servers are enabled on all six LAN networks, while DHCP relay is disabled.

![ER605 LAN Configuration](assets/configuration/er605-lan-config.png)

*Figure 1. ER605 LAN interfaces, VLAN IDs, gateway addresses, subnet masks, and DHCP server status.*

### Switch VLAN Configuration

I implemented IEEE 802.1Q VLAN segmentation on the TP-Link TL-SG108PE to establish logical network separation across the physical switching infrastructure.

Tagged VLAN membership was configured on uplink ports to carry traffic from multiple VLANs, while untagged membership was assigned according to the requirements of individual network endpoints.

![802.1Q VLAN Configuration](assets/configuration/sg108pe-vlan-config.png)

*Figure 2. Configured VLAN membership, tagged ports, and untagged ports on the TL-SG108PE.*

#### VLAN Membership

| VLAN ID | VLAN Name | Member Ports | Tagged Ports | Untagged Ports |
|---|---|---|---|---|
| 1 | Default | 1, 4 | None | 1, 4 |
| 10 | Management | 2, 4, 8 | 4 | 2, 8 |
| 20 | Servers | 4, 7 | 4 | 7 |
| 30 | IoT | 2, 3, 4 | 2, 4 | 3 |
| 40 | Guest | 2, 4 | 2, 4 | None |
| 50 | HomeUsers | 2, 4, 5, 6 | 2, 4 | 5, 6 |

### Port VLAN ID (PVID) Configuration

I configured Port VLAN IDs (PVIDs) to associate incoming untagged Ethernet frames with their intended VLANs.

The PVID assignments complement the tagged and untagged VLAN membership configuration, ensuring that untagged ingress traffic is classified into the appropriate VLAN.

![802.1Q PVID Configuration](assets/configuration/sg108pe-pvid-config.png)

*Figure 3. PVID assignments for all eight switch ports.*

#### Switch Port Configuration

| Port | Untagged VLAN | Tagged VLANs | PVID |
|---|---|---|---|
| 1 | 1 | None | 1 |
| 2 | 10 | 30, 40, 50 | 10 |
| 3 | 30 | None | 30 |
| 4 | 1 | 10, 20, 30, 40, 50 | 1 |
| 5 | 50 | None | 50 |
| 6 | 50 | None | 50 |
| 7 | 20 | None | 20 |
| 8 | 10 | None | 10 |

Ports 2 and 4 are configured to carry multiple VLANs. The remaining ports have individual untagged VLAN assignments.

This configuration demonstrates the practical application of IEEE 802.1Q tagging, VLAN membership, PVID assignment, and logical network segmentation using physical networking equipment.

### Wireless Network Segmentation

I extended the VLAN-based network architecture to wireless connectivity by configuring multiple SSIDs on the TP-Link EAP610 AX1800 access point.

Each SSID is associated with a dedicated VLAN based on its intended purpose, allowing wireless clients to obtain IP addresses from their corresponding DHCP networks.

#### SSID-to-VLAN Mapping

| SSID | VLAN ID | Network | Frequency Band | Security Mode | Guest Network |
|---|---|---|---|---|---|
| AP-2F-Room | 50 | HomeUsers | 2.4 GHz / 5 GHz | WPA-Personal | Disabled |
| IoT | 30 | IoT | 2.4 GHz | WPA-Personal | Disabled |
| Guest-WiFi | 40 | Guest | 2.4 GHz / 5 GHz | WPA-Personal | Enabled |

The HomeUsers and Guest networks are available on both 2.4 GHz and 5 GHz frequency bands, while the IoT network is configured on 2.4 GHz.

The Guest Network feature is enabled specifically for the Guest-WiFi SSID.

![EAP610 SSID VLAN Mapping](assets/configuration/eap610-ssid-vlan-mapping.png)

*Figure 4. Configured SSID-to-VLAN mappings across the 2.4 GHz and 5 GHz frequency bands.*

<details>
<summary>View additional wireless configuration evidence</summary>

![EAP610 2.4 GHz Configuration](assets/configuration/eap610-ssid-2.4ghz.png)

*Figure 5. Configured 2.4 GHz wireless networks.*

![EAP610 5 GHz Configuration](assets/configuration/eap610-ssid-5ghz.png)

*Figure 6. Configured 5 GHz wireless networks.*

</details>

#### Access Point Uplink Configuration

The EAP610 is connected to Port 2 of the TL-SG108PE switch through a single Ethernet cable that provides both data connectivity and Power over Ethernet (PoE).

| Configuration | Assigned Value |
|---|---|
| Switch Port | Port 2 |
| Untagged VLAN | VLAN 10 |
| Tagged VLANs | VLANs 30, 40, 50 |
| PVID | 10 |
| Management Network | 192.168.10.0/28 |
| Management IP Address | 192.168.10.3 |
| Power Source | PoE |

The access point's management traffic uses VLAN 10, while wireless client traffic is associated with VLANs 30, 40, and 50 according to the connected SSID.

This design allows multiple logically separated wireless networks to operate through a single physical access point and Ethernet uplink.

#### Alternative ISP Wireless Connectivity

Both ISP routers maintain independent wireless networks outside the ER605-managed VLAN architecture.

| SSID | Provider | Network/CIDR | Purpose |
|---|---|---|---|
| Home-WiFi-1 | Converge | 192.168.0.0/28 | Alternative connectivity |
| Home-WiFi-2 | PLDT | 192.168.0.16/28 | Alternative connectivity |

These wireless networks provide manual fallback connectivity when the downstream network infrastructure is unavailable, provided the ISP equipment and internet service remain operational.

Devices connected directly to either ISP router operate outside the ER605-managed VLAN architecture and its inter-VLAN access control policies.

## Practical Application of CCNA Concepts

During my CCNA preparation, I practiced networking concepts using Cisco IOS CLI in Cisco Packet Tracer.

I applied these concepts to my physical home network using TP-Link's graphical management interfaces. Although the configuration methods differ between vendors, the underlying networking principles remain applicable.

### Cisco IOS CLI vs. TP-Link GUI

| Networking Concept | Cisco IOS Practice | TP-Link Implementation |
|---|---|---|
| VLAN Creation | `vlan` and `name` commands | 802.1Q VLAN configuration |
| Access Port Assignment | `switchport mode access` and `switchport access vlan` | Untagged VLAN membership and PVID |
| Trunk Configuration | `switchport mode trunk` | Multi-VLAN uplink configuration |
| Allowed VLANs | `switchport trunk allowed vlan` | Tagged and untagged VLAN membership |
| Native VLAN | `switchport trunk native vlan` | Untagged VLAN membership and corresponding PVID |
| IPv4 Subnetting | IPv4 address and subnet mask allocation | Subnet planning for dedicated LAN networks |
| Inter-VLAN Routing | Router subinterfaces or Layer 3 interfaces | ER605 VLAN-associated LAN interfaces |
| DHCP | DHCP pool configuration | ER605 DHCP server configuration |
| Access Control | Cisco IOS ACL configuration | ER605 access control rules |

The comparison represents equivalent networking concepts rather than identical configuration methods.

### Practical Skills Applied

#### VLAN Segmentation

Applied VLAN concepts to separate infrastructure management, servers, IoT devices, guests, and home users into dedicated logical networks.

#### IPv4 Subnetting

Applied subnet capacity planning to allocate appropriately sized IPv4 networks based on device requirements and potential expansion.

#### LAN Configuration and Inter-VLAN Routing

Configured dedicated LAN networks on the ER605, assigning gateway addresses and subnet masks to their corresponding VLANs.

#### DHCP

Configured DHCP address pools for automatic client addressing and DHCP reservations for selected infrastructure devices.

#### Access Control

Applied ACL concepts to restrict communication from selected network segments to other internal networks.

#### Wireless VLAN Mapping

Associated wireless SSIDs with their respective VLANs and integrated wireless client traffic with the existing 802.1Q switching infrastructure.

### Technical Development

This implementation strengthened my understanding of how networking concepts translate from a simulated Cisco environment to physical networking equipment.

It also provided practical experience in interpreting vendor-specific configuration interfaces, planning network architecture, assigning VLAN memberships, managing IP addressing, and troubleshooting connectivity.


## Network Access Control

### Access Control Design

After implementing VLAN segmentation, I configured access control rules on the TP-Link ER605 to manage communication between internal networks.

VLANs establish separate Layer 2 broadcast domains, while access control policies provide a mechanism for restricting routed traffic between network segments.

The primary objective was to restrict Guest and IoT devices from accessing other internal networks while maintaining internet connectivity and required network services.

### ACL Configuration

A total of twelve LAN-to-LAN access control rules were configured on the TP-Link ER605, consisting of ten inter-VLAN restrictions and two router management restrictions.

| ID | Rule Name | Source VLAN | Destination | Protocols | Policy |
|---|---|---|---|---|---|
| 1 | Deny_Guest_to_Management | 40 - Guest | 10 - Management | ALL | Block |
| 2 | Deny_Guest_to_Servers | 40 - Guest | 20 - Servers | ALL | Block |
| 3 | Deny_Guest_to_IoT | 40 - Guest | 30 - IoT | ALL | Block |
| 4 | Deny_Guest_to_HomeUsers | 40 - Guest | 50 - HomeUsers | ALL | Block |
| 5 | Deny_IoT_to_Management | 30 - IoT | 10 - Management | ALL | Block |
| 6 | Deny_IoT_to_Servers | 30 - IoT | 20 - Servers | ALL | Block |
| 7 | Deny_IoT_to_HomeUsers | 30 - IoT | 50 - HomeUsers | ALL | Block |
| 8 | Deny_IoT_to_Guest | 30 - IoT | 40 - Guest | ALL | Block |
| 9 | Deny_Guest_to_LAN | 40 - Guest | 1 - LAN | ALL | Block |
| 10 | Deny_IoT_to_LAN | 30 - IoT | 1 - LAN | ALL | Block |
| 11 | Deny_IoT_to_RouterManagement1 | 30 - IoT | Me (Router) | HTTP | Block |
| 12 | Deny_IoT_to_RouterManagement2 | 30 - IoT | Me (Router) | HTTPS | Block |

All twelve ACL rules share the following configuration:

| Parameter | Configuration |
|---|---|
| Policy | Block |
| IP Type | IPv4 |
| Direction | LAN-to-LAN |
| Effective Time | Any |

The ten inter-VLAN restrictions apply to all protocols, while the two router management restrictions specifically target HTTP and HTTPS traffic.

![ER605 Access Control Configuration](assets/configuration/er605-acl-config.png)

*Figure 7. Final LAN-to-LAN access control configuration containing twelve ACL rules on the TP-Link ER605.*

### Access Control Policy Matrix

| Source / Destination | VLAN 1 | VLAN 10 | VLAN 20 | VLAN 30 | VLAN 40 | VLAN 50 |
|---|---|---|---|---|---|---|
| VLAN 1 - LAN | N/A | — | — | — | — | — |
| VLAN 10 - Management | — | N/A | — | — | — | — |
| VLAN 20 - Servers | — | — | N/A | — | — | — |
| VLAN 30 - IoT | Block | Block | Block | N/A | Block | Block |
| VLAN 40 - Guest | Block | Block | Block | Block | N/A | Block |
| VLAN 50 - HomeUsers | — | — | — | — | — | N/A |

**Legend:**
- Block: Explicit ACL restriction.
- — : No explicit block rule in the documented ACL configuration.
- N/A: Communication within the same VLAN is outside the scope of these LAN-to-LAN ACL rules.

The matrix represents the configured inter-VLAN restrictions. Router-local management restrictions are addressed separately because access to the router's own services differs from forwarded traffic between VLAN networks.

### Security Design Rationale

The access control configuration was designed to:

- Restrict Guest devices from accessing other internal VLAN networks.
- Restrict IoT devices from initiating communication with other internal VLAN networks.
- Protect infrastructure management interfaces and home lab services from unnecessary access.
- Restrict IoT access to the ER605 HTTP and HTTPS management services.
- Reduce unauthorized communication between network segments.
- Maintain required internet connectivity and legitimate network services.

### Access Control Review and Improvement

The initial access control configuration consisted of six deny rules.

During a subsequent review, I identified additional communication paths that were not explicitly restricted. I expanded the ACL configuration from six to ten rules to address these gaps.

During configuration verification, I identified that the IoT-to-Guest rule had been assigned an Allow policy instead of Block. I corrected the policy and reviewed all ten rules against the intended access control requirements.

This review reinforced the importance of verifying actual rule parameters rather than relying solely on descriptive rule names.

#### Router Management Access Restriction

During further access control validation, I discovered that a device connected to the IoT network could still establish an HTTPS connection to the ER605 management IP address despite the existing IoT-to-Management restriction.

This demonstrated the need to distinguish access to the router's own management services from traffic forwarded between internal VLAN networks.

To address this issue, I configured two additional ACL rules using the built-in IP group `Me` as the destination.

| Source | Destination | Protocol | Destination Port | Policy |
|---|---|---|---|---|
| IoT | Me (Router) | HTTP | TCP 80 | Block |
| IoT | Me (Router) | HTTPS | TCP 443 | Block |

Subsequent validation confirmed that the tested HTTP and HTTPS services were no longer reachable from the IoT network.

I also verified that DHCP address allocation, gateway ICMP connectivity, and external HTTPS connectivity remained operational following the additional restrictions.

The final ACL configuration was expanded from ten to twelve rules.

#### Connection State Configuration Review

I reviewed the connection state configuration of the `Deny_IoT_to_HomeUsers` ACL rule to assess its behavior in relation to legitimate return traffic.

| Connection State | Configuration |
|---|---|
| New | Selected |
| Established | Selected |
| Invalid | Selected |
| Related | Selected |

<details>
<summary>View connection state configuration</summary>

![ER605 Connection State Configuration](assets/configuration/er605-stateful-acl-config.png)

*Connection state settings of the IoT-to-HomeUsers ACL rule.*

</details>

Connectivity testing confirmed that HomeUsers devices could establish HTTP and HTTPS connections to the CCTV camera in VLAN 30, while ICMP requests initiated from the IoT network toward a tested HomeUsers endpoint were unsuccessful.

These observations were consistent with the intended directional access policy and stateful traffic handling.

I retained the existing connection state configuration without modification because the tested services remained accessible from HomeUsers.

The individual behavior of every connection state was not independently validated.

### Post-Configuration Service Verification

After expanding the ACL configuration from six to ten rules, I performed connectivity checks to determine whether the changes affected existing network services.

| Test | Result |
|---|---|
| CCTV live viewing from HomeUsers using VIGI PC Client | Pass |
| Internet connectivity from HomeUsers | Pass |
| Internet connectivity from Guest-WiFi | Pass |
| Internet connectivity from IoT Wi-Fi | Pass |
| ER605 management access from HomeUsers | Pass |
| TL-SG108PE management access from HomeUsers | Pass |
| EAP610 management access from HomeUsers | Pass |

All seven initial service connectivity checks passed following the ACL update.

The VIGI C340 camera remained accessible through VIGI PC Client from the HomeUsers network despite the IoT-to-HomeUsers block rule.

Following the addition of the router management restrictions, further connectivity tests confirmed that IoT DHCP and external HTTPS connectivity remained operational.

Additional testing also confirmed that the selected infrastructure management services and Proxmox management interface remained accessible from HomeUsers.

Detailed connectivity and restriction test results are documented separately under Testing and Validation.

### Access Control Considerations

The ER605 LAN isolation feature remains disabled. Individual ACL rules are used to implement selective inter-network traffic restrictions.

The Guest Network feature is also enabled on the EAP610 Guest-WiFi SSID on both 2.4 GHz and 5 GHz frequency bands, providing an additional access restriction mechanism at the wireless access point.

This configuration implements a layered security approach through VLAN segmentation, gateway ACLs, and wireless guest restrictions.

The combined security configuration may affect the ability to independently determine whether certain Guest network restrictions are enforced by the ER605, the EAP610, or both.

The configured ER605 LAN-to-LAN ACL rules do not control communication between clients within the same VLAN.

Devices connected directly to either ISP router operate outside the ER605-managed VLAN architecture and its inter-VLAN access control policies.

The documented ACL configuration applies to IPv4 traffic. IPv6 access control enforcement was not validated.

### Verification Status

- Final ACL configuration: Twelve rules configured.
- Initial post-configuration service connectivity: 7 of 7 checks passed.
- Router management access restrictions: Tested.
- Inter-VLAN restriction paths: 10 of 10 tested.
- Inter-VLAN restriction validation: Nine passed and one inconclusive.
- Connection state configuration: Reviewed for the IoT-to-HomeUsers rule.
- Temporary endpoint firewall rule: Removed and removal verified after testing.

All ten inter-VLAN restriction tests produced unsuccessful connection attempts from the restricted source networks.

However, the IoT-to-Guest restriction test was classified as inconclusive because a successful destination connectivity baseline could not be established.

Guest-origin restrictions were tested under the combined ER605 ACL and EAP610 Guest Network configuration. The individual contribution of each security mechanism was not independently established.

These results demonstrate the observed access control behavior for the selected endpoints and protocols rather than comprehensive isolation across all possible traffic types.

Detailed source-to-destination restriction tests, supporting evidence, and validation limitations are documented separately under Testing and Validation.

## Testing and Validation

### Validation Approach

Following the network redesign, I performed connectivity and configuration validation to determine whether the implemented network operated according to its intended design.

The validation process focused on:

- Dual-WAN failover and failback.
- DHCP address allocation.
- Wired VLAN connectivity.
- Wireless SSID-to-VLAN mapping.
- IP surveillance camera connectivity.
- Infrastructure management accessibility.
- Access control enforcement.

The following sections distinguish completed tests from additional validation requirements.


### Dual-WAN Failover and Failback

I tested the dual-WAN configuration to verify that the ER605 could transition from the primary internet connection to the backup connection and return to the primary connection after recovery.

Converge was configured as the primary WAN connection, while PLDT was designated as the backup connection.

I used a Windows laptop connected to the HomeUsers network to observe changes in the outbound network path using the Windows traceroute command.

```powershell
tracert -d youtube.com
```

The `-d` option prevents hostname resolution for intermediate hops, allowing the observed IP addresses to be compared directly.

#### Test Results

| Test ID | Test Scenario | Expected WAN | First Hop | Second Hop | Observed WAN | Result |
|---|---|---|---|---|---|---|
| WAN-01 | Primary WAN available | Converge | 10.10.50.1 | 192.168.0.1 | Converge | Pass |
| WAN-02 | Primary WAN disconnected | PLDT | 10.10.50.1 | 192.168.0.17 | PLDT | Pass |
| WAN-03 | Primary WAN restored | Converge | 10.10.50.1 | 192.168.0.1 | Converge | Pass |

#### WAN-01 — Primary WAN Connectivity

With both ISP connections available, I performed a traceroute to establish the initial outbound network path.

The first hop was the ER605 HomeUsers gateway at 10.10.50.1, while the second hop was the Converge router at 192.168.0.1.

The destination was successfully reached, confirming that the primary WAN connection was being used.

<details>
<summary>View WAN-01 validation evidence</summary>

![Primary WAN Connectivity](assets/validation/wan-primary.png)

*Figure 8. Traceroute showing the outbound network path through Converge.*

</details>

#### WAN-02 — WAN Failover

I physically disconnected the primary WAN Ethernet connection from the ER605 to simulate a WAN link failure.

After the backup connection became active, I repeated the traceroute command.

The first hop remained 10.10.50.1, while the second hop changed to 192.168.0.17, corresponding to the PLDT router.

The destination was successfully reached through the backup WAN connection.

<details>
<summary>View WAN-02 validation evidence</summary>

![WAN Failover Validation](assets/validation/wan-failover.png)

*Figure 9. Traceroute showing the outbound network path through PLDT following primary WAN disconnection.*

</details>

#### WAN-03 — WAN Failback

I reconnected the primary WAN Ethernet connection and repeated the traceroute command after the primary connection became available.

The second hop returned to 192.168.0.1, confirming that the outbound network path had returned to the Converge connection.

<details>
<summary>View WAN-03 validation evidence</summary>

![WAN Failback Validation](assets/validation/wan-failback.png)

*Figure 10. Traceroute showing the restored outbound network path through Converge.*

</details>

#### Validation Outcome

All three WAN validation scenarios passed.

The first hop remained consistent throughout the tests, while the changes in the second hop corresponded to the expected ISP router.

The observed results confirmed that the ER605 transitioned from the primary WAN connection to the backup connection following a physical link disconnection and returned to the primary connection after recovery.

#### Testing Limitations

The validation focused on observed outbound network path changes during physical WAN disconnection and reconnection.

The following aspects were not measured or independently validated:

- WAN failover and failback duration.
- Packet loss during WAN transitions.
- Continuity of existing network sessions.
- Upstream ISP service failure while the physical WAN link remains active.
- Comparative ISP throughput and performance.

### DHCP and Wired VLAN Validation

I performed wired connectivity tests to verify that endpoint devices received IPv4 configurations corresponding to their assigned switch port VLANs.

A Windows computer was used to validate DHCP address allocation on the HomeUsers and Servers networks.

The following commands were used for DHCP lease management and configuration verification:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

#### Test Results

| Test ID | Network | Assigned IPv4 Address | Subnet Mask | Default Gateway | DHCP Server | Result |
|---|---|---|---|---|---|---|
| DHCP-01 | VLAN 50 - HomeUsers | 10.10.50.3 | 255.255.255.240 | 10.10.50.1 | 10.10.50.1 | Pass |
| DHCP-02 | VLAN 20 - Servers | 10.10.20.6 | 255.255.255.224 | 10.10.20.1 | 10.10.20.1 | Pass |

#### DHCP-01 — HomeUsers Network

The wired Windows computer received an IPv4 address of 10.10.50.3/28 from the ER605 DHCP server.

The assigned IPv4 address, subnet mask, default gateway, and DHCP server address matched the intended VLAN 50 addressing configuration.

![HomeUsers Wired DHCP Validation](assets/validation/dhcp-wired-vlan50.png)

*Figure 11. Successful DHCP address allocation on VLAN 50.*

#### DHCP-02 — Servers Network

The Windows computer was connected to the switch port assigned to VLAN 20.

I released the previous DHCP lease and renewed the network configuration. The computer successfully received an IPv4 address of 10.10.20.6/27.

The assigned IPv4 address, subnet mask, default gateway, and DHCP server address matched the intended Servers network configuration.

![Servers Wired DHCP Validation](assets/validation/dhcp-wired-vlan20.png)

*Figure 12. Successful DHCP address allocation on VLAN 20.*

#### DNS Configuration Observations

| Network | DNS Servers Received |
|---|---|
| VLAN 50 - HomeUsers | 1.1.1.1, 8.8.8.8 |
| VLAN 20 - Servers | 10.10.20.1 |

The tested networks provided different DNS server settings through DHCP.

#### Validation Outcome

Both wired VLAN validation tests passed.

The observed address assignments were consistent with the configured 802.1Q VLAN membership, PVID assignments, IPv4 subnet allocation, and DHCP settings.

Earlier implementation testing also confirmed DHCP-based addressing on both ISP-side networks and the temporary VLAN 1 network.

These results verify DHCP address allocation on the tested connections but do not independently establish inter-VLAN traffic isolation or the behavior of every switch port.

### Wireless VLAN Validation

I performed wireless connectivity tests to verify that each configured EAP610 SSID provided IPv4 addressing corresponding to its assigned VLAN.

The same Windows computer was connected individually to each wireless network while its Ethernet connection remained disconnected.

The following commands were used to verify wireless association and DHCP configuration:

```powershell
netsh wlan show interfaces
ipconfig /all
```

#### Test Results

| Test ID | SSID | VLAN | Assigned IPv4 Address | Subnet Mask | Default Gateway | DHCP Server | Result |
|---|---|---|---|---|---|---|---|
| WLAN-01 | AP-2F-Room | 50 | 10.10.50.10 | 255.255.255.240 | 10.10.50.1 | 10.10.50.1 | Pass |
| WLAN-02 | Guest-WiFi | 40 | 192.168.40.2 | 255.255.255.224 | 192.168.40.1 | 192.168.40.1 | Pass |
| WLAN-03 | IoT | 30 | 172.16.30.3 | 255.255.255.240 | 172.16.30.1 | 172.16.30.1 | Pass |

#### WLAN-01 — HomeUsers Wireless Network

The Windows computer successfully connected to the AP-2F-Room SSID using the 5 GHz frequency band.

The client received an IPv4 address of 10.10.50.10/28, confirming that the wireless connection received addressing corresponding to VLAN 50.

<details>
<summary>View WLAN-01 validation evidence</summary>

![HomeUsers Wireless Connection](assets/validation/wlan-vlan50-connection.png)

*Figure 13. Successful wireless association with AP-2F-Room.*

![HomeUsers Wireless DHCP Validation](assets/validation/dhcp-wireless-vlan50.png)

*Figure 14. DHCP configuration corresponding to VLAN 50.*

</details>

#### WLAN-02 — Guest Wireless Network

The Windows computer successfully connected to the Guest-WiFi SSID using the 5 GHz frequency band.

The client received an IPv4 address of 192.168.40.2/27, confirming that the wireless connection received addressing corresponding to VLAN 40.

<details>
<summary>View WLAN-02 validation evidence</summary>

![Guest Wireless Connection](assets/validation/wlan-vlan40-connection.png)

*Figure 15. Successful wireless association with Guest-WiFi.*

![Guest Wireless DHCP Validation](assets/validation/dhcp-wireless-vlan40.png)

*Figure 16. DHCP configuration corresponding to VLAN 40.*

</details>

#### WLAN-03 — IoT Wireless Network

The Windows computer successfully connected to the IoT SSID using the 2.4 GHz frequency band.

The client received an IPv4 address of 172.16.30.3/28, confirming that the wireless connection received addressing corresponding to VLAN 30.

<details>
<summary>View WLAN-03 validation evidence</summary>

![IoT Wireless Connection](assets/validation/wlan-vlan30-connection.png)

*Figure 17. Successful wireless association with the IoT SSID.*

![IoT Wireless DHCP Validation](assets/validation/dhcp-wireless-vlan30.png)

*Figure 18. DHCP configuration corresponding to VLAN 30.*

</details>

#### Wireless Connection Observations

| Parameter | AP-2F-Room | Guest-WiFi | IoT |
|---|---|---|---|
| Observed Frequency Band | 5 GHz | 5 GHz | 2.4 GHz |
| Wireless Standard | 802.11ax | 802.11ax | 802.11ax |
| Channel | 161 | 161 | 6 |
| Authentication | WPA2-Personal | WPA2-Personal | WPA2-Personal |
| Encryption Cipher | CCMP | CCMP | CCMP |
| DNS Servers | 1.1.1.1, 8.8.8.8 | 1.1.1.1, 8.8.8.8 | 1.1.1.1, 8.8.8.8 |

#### Validation Outcome

All three wireless VLAN validation scenarios passed.

The observed IPv4 configurations were consistent with the configured SSID-to-VLAN mappings, IEEE 802.1Q switch uplink configuration, IPv4 subnet allocation, and DHCP services.

The HomeUsers wired and wireless tests also confirmed that clients using different physical connection methods received addressing from the same intended VLAN 50 network.

#### Testing Limitations

The tests verified wireless association and DHCP address allocation on the observed frequency bands.

The results do not independently establish inter-VLAN access control enforcement, wireless client isolation, coverage throughout the property, or measured wireless throughput.



### IP Surveillance Camera Validation

The TP-Link VIGI C340 was connected to Port 3 of the TL-SG108PE switch, which is assigned to VLAN 30 and provides Power over Ethernet (PoE).

I identified the camera's assigned IP address through the ER605 DHCP client list and added the camera to VIGI PC Client.

#### Camera Network Configuration

| Parameter | Configuration |
|---|---|
| Device | TP-Link VIGI C340 |
| VLAN | VLAN 30 - IoT |
| IPv4 Address | 172.16.30.2 |
| Network | 172.16.30.0/28 |
| Default Gateway | 172.16.30.1 |
| Switch Port | Port 3 |
| Power Source | PoE |

#### Initial Connectivity Validation

| Validation | Result |
|---|---|
| Camera received an IP address from VLAN 30 | Pass |
| Camera successfully added to VIGI PC Client | Pass |
| CCTV live viewing from HomeUsers | Pass |
| CCTV accessibility after ACL expansion | Pass |

#### TCP Connectivity and Access Restriction Testing

I performed additional TCP connectivity tests to determine whether the camera's HTTP and HTTPS ports remained accessible from HomeUsers while being restricted from the Guest network.

A Windows laptop was used to perform the tests while connected individually to the AP-2F-Room and Guest-WiFi SSIDs.

The following PowerShell commands were used:

```powershell
Test-NetConnection 172.16.30.2 -Port 80
Test-NetConnection 172.16.30.2 -Port 443
```

#### Test Results

| Test ID | Source Network | Source IP | Destination Port | Expected Behavior | Observed Behavior | Result |
|---|---|---|---|---|---|---|
| ACL-CAM-01 | VLAN 50 - HomeUsers | 10.10.50.10 | TCP 80 | Allow | Reachable | Pass |
| ACL-CAM-01 | VLAN 50 - HomeUsers | 10.10.50.10 | TCP 443 | Allow | Reachable | Pass |
| ACL-CAM-02 | VLAN 40 - Guest | 192.168.40.2 | TCP 80 | Block | Unreachable | Pass |
| ACL-CAM-02 | VLAN 40 - Guest | 192.168.40.2 | TCP 443 | Block | Unreachable | Pass |

#### ACL-CAM-01 — HomeUsers-to-CCTV Connectivity

The Windows laptop successfully established TCP connections to ports 80 and 443 on the CCTV camera from VLAN 50.

These results established a working connectivity baseline for the subsequent Guest network restriction tests.

<details>
<summary>View ACL-CAM-01 validation evidence</summary>

![HomeUsers CCTV Connectivity](assets/validation/acl-homeusers-cctv-validation.png)

*Figure 19. Successful TCP connectivity to the CCTV camera from the HomeUsers network.*

</details>

#### ACL-CAM-02 — Guest-to-CCTV Restriction

I connected the Windows laptop to Guest-WiFi and repeated the same TCP connectivity tests.

Both connection attempts were unsuccessful, matching the intended restriction between VLAN 40 and VLAN 30.

<details>
<summary>View ACL-CAM-02 validation evidence</summary>

![Guest CCTV Access Restriction](assets/validation/acl-guest-cctv-validation.png)

*Figure 20. Unsuccessful TCP connection attempts to the CCTV camera from the Guest network.*

</details>

#### Validation Outcome

All four TCP connectivity checks produced the expected results.

The CCTV camera remained accessible from HomeUsers despite the configured IoT-to-HomeUsers block rule, while the tested TCP ports were inaccessible from the Guest network.

The results demonstrate that the selected access restrictions did not prevent HomeUsers from establishing the tested connections to the CCTV camera.

#### Testing Limitations

The TCP tests verified connectivity to ports 80 and 443 but did not independently validate application-level authentication, all camera protocols, or streaming performance.

Guest network restrictions were tested under the combined ER605 ACL and EAP610 Guest Network configuration. The individual contribution of each security mechanism was not independently established.


### Infrastructure Management Validation

I performed infrastructure management connectivity tests to determine whether the network management interfaces remained accessible from HomeUsers while being restricted from the IoT and Guest networks.

DHCP reservations were configured for the TL-SG108PE switch and EAP610 access point to provide consistent management addressing.

#### Infrastructure Management Interfaces

| Device | Management IP Address | Management Protocol | TCP Port |
|---|---|---|---:|
| TP-Link ER605 | 192.168.10.1 | HTTPS | 443 |
| TP-Link TL-SG108PE | 192.168.10.2 | HTTP | 80 |
| TP-Link EAP610 | 192.168.10.3 | HTTPS | 443 |

#### Validation Method

I used a Windows laptop connected individually to the AP-2F-Room, IoT, and Guest-WiFi SSIDs while its Ethernet connection remained disconnected.

The following PowerShell commands were used to test the management services:

```powershell
Test-NetConnection 192.168.10.1 -Port 443
Test-NetConnection 192.168.10.2 -Port 80
Test-NetConnection 192.168.10.3 -Port 443
```

Successful TCP connections from HomeUsers were used as reference baselines when evaluating the restrictions applied to the IoT and Guest networks.

#### Test Results

| Destination Device | TCP Port | HomeUsers | IoT | Guest |
|---|---:|---|---|---|
| ER605 | 443 | Reachable | Unreachable | Unreachable |
| TL-SG108PE | 80 | Reachable | Unreachable | Unreachable |
| EAP610 | 443 | Reachable | Unreachable | Unreachable |

All nine management connectivity checks produced the expected results under the final access control configuration.

#### HomeUsers Management Connectivity

I successfully established TCP connections to the management services of all three infrastructure devices from the HomeUsers network.

During testing, I observed that the TL-SG108PE did not respond to TCP port 443 despite being reachable through ICMP.

Further testing confirmed that its management interface was accessible through HTTP on TCP port 80.

This demonstrated the importance of identifying an operational destination service before performing access restriction tests.

<details>
<summary>View HomeUsers management connectivity evidence</summary>

![HomeUsers Management Connectivity](assets/validation/acl-homeusers-management.png)

*Figure 21. Infrastructure management connectivity testing from the HomeUsers network.*

![Switch HTTP Management Connectivity](assets/validation/acl-homeusers-switch-http.png)

*Figure 22. Successful TCP connectivity to the TL-SG108PE HTTP management interface.*

</details>

#### IoT Management Access Restrictions

I connected the Windows laptop to the IoT SSID and tested access to the infrastructure management services.

Access to the TL-SG108PE HTTP service and EAP610 HTTPS service was unsuccessful.

During the initial router management test, however, I discovered that the ER605 HTTPS service remained reachable despite the configured IoT-to-Management ACL.

<details>
<summary>View initial router management accessibility</summary>

![Initial IoT Router Management Access](assets/validation/acl-router-management-before.png)

*Figure 23. Successful HTTPS connectivity to the ER605 from the IoT network before the additional router management restrictions.*

</details>

I addressed this finding by configuring two additional ACL rules targeting HTTP and HTTPS traffic from the IoT network to the built-in IP group `Me`.

After applying the additional rules, I repeated the management connectivity tests.

<details>
<summary>View IoT management restriction evidence</summary>

![IoT Router Management Restriction](assets/validation/acl-iot-router-management-after.png)

*Figure 24. Unsuccessful HTTP and HTTPS connection attempts to the ER605 management IP address following the ACL update.*

![IoT Infrastructure Management Restriction](assets/validation/acl-iot-management-validation.png)

*Figure 25. Unsuccessful connection attempts to the TL-SG108PE and EAP610 management services from the IoT network.*

</details>

#### Router Management and Gateway Validation

To determine whether the additional router management restrictions affected required network services, I performed further connectivity tests from the IoT network.

The tests included the ER605 management IP address, the IoT default gateway, external HTTPS connectivity, and DHCP address allocation.

| Validation | Destination | Observed Behavior | Result |
|---|---|---|---|
| Router management HTTP | 192.168.10.1:80 | Unreachable | Pass |
| Router management HTTPS | 192.168.10.1:443 | Unreachable | Pass |
| IoT gateway HTTP | 172.16.30.1:80 | Unreachable | Pass |
| IoT gateway HTTPS | 172.16.30.1:443 | Unreachable | Pass |
| IoT gateway ICMP | 172.16.30.1 | Reachable | Pass |
| External HTTPS connectivity | google.com:443 | Reachable | Pass |
| DHCP lease renewal | VLAN 30 | Successful | Pass |

The results demonstrated that the tested router web management services were restricted without preventing the observed gateway ICMP connectivity, external HTTPS connectivity, or DHCP address allocation.

<details>
<summary>View router management and service validation evidence</summary>

![IoT Gateway Validation](assets/validation/acl-iot-gateway-validation.png)

*Figure 26. IoT gateway connectivity with HTTP and HTTPS management access restricted.*

![IoT Internet Connectivity](assets/validation/acl-iot-internet-validation.png)

*Figure 27. Successful external HTTPS connectivity following the additional ACL configuration.*

![IoT DHCP Validation](assets/validation/acl-iot-dhcp-validation.png)

*Figure 28. Successful DHCP lease renewal following the router management restrictions.*

</details>

#### Guest Management Access Restrictions

I connected the Windows laptop to Guest-WiFi and repeated the management connectivity tests.

The tested management services of the ER605, TL-SG108PE, and EAP610 were unreachable from the Guest network.

Additional testing was performed against the Guest default gateway and an external HTTPS destination.

| Validation | Destination | Observed Behavior | Result |
|---|---|---|---|
| Router management HTTP | 192.168.10.1:80 | Unreachable | Pass |
| Router management HTTPS | 192.168.10.1:443 | Unreachable | Pass |
| Guest gateway HTTP | 192.168.40.1:80 | Unreachable | Pass |
| Guest gateway HTTPS | 192.168.40.1:443 | Unreachable | Pass |
| External HTTPS connectivity | google.com:443 | Reachable | Pass |

ICMP requests to the router management IP address and Guest default gateway were also unsuccessful.

Despite the unsuccessful ICMP requests to the gateway, external HTTPS connectivity remained operational.

<details>
<summary>View Guest management restriction evidence</summary>

![Guest Router Management Restriction](assets/validation/acl-guest-router-management.png)

*Figure 29. Unsuccessful HTTP and HTTPS connection attempts to the ER605 from the Guest network.*

![Guest Infrastructure Management Restriction](assets/validation/acl-guest-management-validation.png)

*Figure 30. Unsuccessful connection attempts to the TL-SG108PE and EAP610 management services.*

![Guest Internet Connectivity](assets/validation/acl-guest-internet-validation.png)

*Figure 31. Successful external HTTPS connectivity from the Guest network.*

</details>

#### Validation Outcome

The infrastructure management connectivity tests demonstrated that the selected management services remained accessible from HomeUsers while being restricted from the IoT and Guest networks.

The discovery of accessible router-local management services resulted in the expansion of the ER605 ACL configuration from ten to twelve rules.

Subsequent testing demonstrated that the additional router management restrictions did not prevent the tested IoT DHCP and internet connectivity functions.

#### Testing Limitations

- The TCP tests verified management port reachability rather than application-level authentication.
- Guest restrictions were tested under the combined ER605 ACL and EAP610 Guest Network configuration.
- The individual contribution of each Guest network security mechanism was not independently established.
- Long-term DHCP reservation persistence was not independently validated.
- IPv6 management access restrictions were not tested.
- The TL-SG108PE management interface uses HTTP, which does not provide encrypted management communication.


### ACL Validation

Following the expansion of the ER605 access control configuration, I performed source-to-destination connectivity tests to evaluate whether the implemented restrictions operated according to the intended security policy.

The validation focused on restricting communication initiated from the IoT and Guest networks while maintaining access to required services from HomeUsers.

#### Validation Method

I used a Windows laptop and a MacBook Neo as test endpoints.

The Windows laptop was connected individually to the appropriate wired VLAN ports and wireless SSIDs, while the MacBook was used as either a destination endpoint or a source device depending on the test scenario.

The validation process included:

- Verifying the source and destination IPv4 addresses.
- Establishing a working connectivity baseline from an unrestricted network.
- Testing connectivity from the restricted source networks.
- Comparing observed results against the intended access control policy.
- Revalidating baseline connectivity where applicable.
- Investigating factors that could affect the reliability of the test results.

TCP connectivity testing was used for devices with known operational services, while ICMP was used for endpoint reachability testing.

The primary commands used during validation were:

**Windows PowerShell**

```powershell
ipconfig
Test-NetConnection <Destination-IP> -Port <Port>
Test-NetConnection <Destination-IP> -InformationLevel Detailed
```

**macOS Terminal**

```bash
ipconfig getifaddr en0
ping -c 4 <Destination-IP>
```

#### Servers Network Access Validation

I tested access to the Proxmox management interface hosted on the Dell OptiPlex 3090 server in VLAN 20.

| Parameter | Configuration |
|---|---|
| Destination Device | Dell OptiPlex 3090 |
| Service | Proxmox Management Interface |
| Destination VLAN | 20 - Servers |
| Destination IP | 10.10.20.2 |
| Destination Port | TCP 8006 |

The following PowerShell command was used:

```powershell
Test-NetConnection 10.10.20.2 -Port 8006
```

| Test ID | Source Network | Source IP | Expected Behavior | Observed Behavior | Result |
|---|---|---|---|---|---|
| ACL-SRV-01 | VLAN 50 - HomeUsers | 10.10.50.10 | Allow | Reachable | Pass |
| ACL-SRV-02 | VLAN 30 - IoT | 172.16.30.3 | Block | Unreachable | Pass |
| ACL-SRV-03 | VLAN 40 - Guest | 192.168.40.2 | Block | Unreachable | Pass |

The Proxmox management service was reachable from HomeUsers, establishing a successful baseline for the IoT and Guest restriction tests.

Both restricted source networks were unable to establish a TCP connection to the tested management service.

<details>
<summary>View Servers network validation evidence</summary>

![HomeUsers Server Connectivity](assets/validation/acl-homeusers-server-validation.png)

*Figure 32. Successful TCP connectivity to the Proxmox management service from HomeUsers.*

![IoT Server Access Restriction](assets/validation/acl-iot-server-validation.png)

*Figure 33. Unsuccessful TCP connection to the Proxmox management service from the IoT network.*

![Guest Server Access Restriction](assets/validation/acl-guest-server-validation.png)

*Figure 34. Unsuccessful TCP connection to the Proxmox management service from the Guest network.*

</details>

All three connectivity checks produced the expected results.

#### HomeUsers Network Access Validation

I used a MacBook Neo connected to AP-2F-Room as the destination endpoint for validating access restrictions targeting VLAN 50.

The MacBook received an IPv4 address of 10.10.50.4 and remained connected to the HomeUsers network throughout the restriction tests.

The Windows laptop was initially connected through a wired VLAN 50 switch port to establish a connectivity baseline.

I then disconnected its Ethernet connection and connected individually to the IoT and Guest-WiFi SSIDs.

| Test ID | Source Network | Destination IP | Expected Behavior | Observed Behavior | Result |
|---|---|---|---|---|---|
| ACL-HOME-01 | VLAN 50 - HomeUsers | 10.10.50.4 | Allow | Reachable | Pass |
| ACL-HOME-02 | VLAN 30 - IoT | 10.10.50.4 | Block | Unreachable | Pass |
| ACL-HOME-03 | VLAN 40 - Guest | 10.10.50.4 | Block | Unreachable | Pass |
| ACL-HOME-04 | VLAN 50 - HomeUsers | 10.10.50.4 | Allow | Reachable | Pass |

The initial baseline confirmed that the destination endpoint was reachable from HomeUsers.

ICMP requests initiated from the IoT and Guest networks were unsuccessful.

After completing both restriction tests, I reconnected the Windows laptop to its wired VLAN 50 connection and repeated the connectivity test.

The successful final baseline confirmed that the destination endpoint remained reachable from HomeUsers.

<details>
<summary>View HomeUsers network validation evidence</summary>

![HomeUsers Destination Address](assets/validation/acl-homeusers-destination-ip.png)

*Figure 35. IPv4 address assigned to the MacBook in VLAN 50.*

![HomeUsers Connectivity Baseline](assets/validation/acl-homeusers-baseline.png)

*Figure 36. Successful initial ICMP connectivity test within VLAN 50.*

![IoT to HomeUsers Restriction](assets/validation/acl-iot-homeusers-validation.png)

*Figure 37. Unsuccessful ICMP connectivity test from the IoT network.*

![Guest to HomeUsers Restriction](assets/validation/acl-guest-homeusers-validation.png)

*Figure 38. Unsuccessful ICMP connectivity test from the Guest network.*

![HomeUsers Baseline Revalidation](assets/validation/acl-homeusers-baseline-revalidation.png)

*Figure 39. Successful final HomeUsers connectivity baseline.*

</details>

All four test scenarios produced the expected results.

#### IoT-to-Guest Access Validation

To evaluate the restriction between VLAN 30 and VLAN 40, I connected the MacBook Neo to Guest-WiFi.

The MacBook received an IPv4 address of 192.168.40.3.

I initially attempted to establish a connectivity baseline from the wired HomeUsers network before performing the IoT restriction test.

| Test ID | Source Network | Destination IP | Expected Behavior | Observed Behavior | Result |
|---|---|---|---|---|---|
| ACL-GUEST-01 | VLAN 50 - HomeUsers | 192.168.40.3 | Establish baseline | Unreachable | Baseline unsuccessful |
| ACL-GUEST-02 | VLAN 30 - IoT | 192.168.40.3 | Block | Unreachable | Inconclusive |

Although the IoT-to-Guest connectivity attempt was unsuccessful as intended, the initial HomeUsers-to-Guest baseline was also unsuccessful.

The EAP610 Guest Network feature was enabled on both frequency bands of the Guest-WiFi SSID and represented an additional potential restriction mechanism.

Because a working destination baseline could not be established, I could not independently determine whether the observed restriction was enforced by the ER605 ACL, the EAP610 Guest Network feature, or another factor.

I retained the existing security configuration rather than disabling the Guest Network feature solely for validation.

<details>
<summary>View IoT-to-Guest validation evidence</summary>

![Guest Destination Address](assets/validation/acl-guest-destination-ip.png)

*Figure 40. IPv4 address assigned to the MacBook in VLAN 40.*

![Guest Connectivity Baseline](assets/validation/acl-guest-baseline.png)

*Figure 41. Unsuccessful initial connectivity baseline from HomeUsers.*

![IoT to Guest Restriction](assets/validation/acl-iot-guest-validation.png)

*Figure 42. Unsuccessful ICMP connectivity attempt from the IoT network.*

</details>

The intended restriction was observed, but the individual ACL enforcement result was classified as inconclusive.

#### VLAN 1 Access Validation

To evaluate the restrictions targeting the initial configuration network, I temporarily connected the Windows laptop to Port 1 of the TL-SG108PE switch.

The MacBook Neo was used as the source device and connected individually to the HomeUsers, IoT, and Guest wireless networks.

| Parameter | Configuration |
|---|---|
| Destination Device | Windows Laptop |
| Destination VLAN | 1 - LAN |
| Destination IP | 192.168.0.34 |
| Subnet Mask | 255.255.255.248 |
| Default Gateway | 192.168.0.33 |
| Switch Port | Port 1 |
| Test Protocol | ICMP |

##### Initial Baseline and Firewall Troubleshooting

The initial ICMP connectivity test from HomeUsers was unsuccessful despite the Windows laptop receiving the correct VLAN 1 IP configuration.

I verified the endpoint's IPv4 addressing, default gateway connectivity, outbound inter-VLAN connectivity, and Windows network profile.

The Ethernet connection was classified as a Public network.

The troubleshooting results indicated that inbound Windows Firewall filtering was a likely cause of the unsuccessful baseline.

Rather than disabling Windows Firewall, I created a temporary inbound ICMPv4 rule restricted to the Ethernet interface, the destination endpoint, and the three test source subnets.

After applying the temporary rule, the HomeUsers-to-LAN connectivity baseline was successfully established.

<details>
<summary>View initial baseline and corrective action evidence</summary>

![Initial LAN Baseline Failure](assets/validation/acl-lan-baseline-before.png)

*Figure 43. Unsuccessful initial ICMP connectivity test to the VLAN 1 endpoint.*

![Temporary Windows Firewall Rule](assets/validation/acl-lan-temporary-firewall-rule.png)

*Figure 44. Creation of a targeted inbound ICMP firewall rule.*

![Restored LAN Connectivity Baseline](assets/validation/acl-lan-baseline-after.png)

*Figure 45. Successful connectivity baseline following the temporary firewall rule configuration.*

</details>

During subsequent baseline revalidation, the connectivity test became unsuccessful again.

Further investigation revealed that the temporary firewall rule was no longer present in the queried policy store. The reason for its disappearance was not established.

I recreated the rule, verified its presence in the active firewall policy store, and repeated the connectivity tests.

##### Final VLAN 1 Restriction Tests

The following results were recorded during the repeated validation sequence.

| Test ID | Source Network | Source IP | Packet Loss | Expected Behavior | Result |
|---|---|---|---:|---|---|
| ACL-LAN-01 | VLAN 50 - HomeUsers | 10.10.50.4 | 0% | Allow | Pass |
| ACL-LAN-02 | VLAN 30 - IoT | 172.16.30.4 | 100% | Block | Pass |
| ACL-LAN-03 | VLAN 40 - Guest | 192.168.40.3 | 100% | Block | Pass |
| ACL-LAN-04 | VLAN 50 - HomeUsers | 10.10.50.4 | 0% | Allow | Pass |

I verified the temporary firewall rule in the active policy store after each restriction retest to reduce the possibility of endpoint firewall filtering invalidating the observed results.

<details>
<summary>View final VLAN 1 restriction test evidence</summary>

![IoT to LAN Restriction](assets/validation/acl-iot-lan-validation.png)

*Figure 46. Unsuccessful ICMP connectivity attempt from VLAN 30 to VLAN 1.*

![IoT Test Firewall Verification](assets/validation/acl-iot-lan-firewall-verification.png)

*Figure 47. Temporary firewall rule verified after the IoT restriction test.*

![Guest to LAN Restriction](assets/validation/acl-guest-lan-validation.png)

*Figure 48. Unsuccessful ICMP connectivity attempt from VLAN 40 to VLAN 1.*

![Guest Test Firewall Verification](assets/validation/acl-guest-lan-firewall-verification.png)

*Figure 49. Temporary firewall rule verified after the Guest restriction test.*

![LAN Baseline Revalidation](assets/validation/acl-lan-baseline-revalidation.png)

*Figure 50. Successful final HomeUsers-to-LAN connectivity baseline.*

![Final Firewall Verification](assets/validation/acl-lan-final-firewall-verification.png)

*Figure 51. Temporary firewall rule verified following final baseline revalidation.*

</details>

All four scenarios in the final validation sequence produced the expected results.

The successful initial and final connectivity baselines, together with the firewall rule verification, strengthened the reliability of the observed VLAN 1 restriction results.

##### Temporary Firewall Rule Cleanup

After completing the validation, I removed the temporary Windows Firewall rule.

I verified that no matching HomeLab-ICMP-Validation rule remained in either the persistent or active firewall policy store.

<details>
<summary>View firewall cleanup evidence</summary>

![Temporary Firewall Rule Cleanup](assets/validation/acl-lan-firewall-cleanup.png)

*Figure 52. Removal and verification of the temporary Windows Firewall rule.*

</details>

The temporary testing exception was removed without disabling Windows Firewall or changing its network profile.

No modifications were made to the ER605 ACL configuration during the endpoint firewall troubleshooting process.

#### Inter-VLAN Restriction Test Summary

The following matrix consolidates the results of all ten intended inter-VLAN restriction paths, including the CCTV and infrastructure management tests documented in the preceding subsections.

| Destination Network | IoT (VLAN 30) | Guest (VLAN 40) |
|---|---|---|
| VLAN 1 - LAN | Pass | Pass |
| VLAN 10 - Management | Pass | Pass |
| VLAN 20 - Servers | Pass | Pass |
| VLAN 30 - IoT | N/A | Pass |
| VLAN 40 - Guest | Inconclusive | N/A |
| VLAN 50 - HomeUsers | Pass | Pass |

| Validation Metric | Result |
|---|---:|
| Configured inter-VLAN restriction paths | 10 |
| Restriction paths tested | 10 |
| Paths meeting validation criteria | 9 |
| Inconclusive restriction paths | 1 |
| Untested restriction paths | 0 |

All ten restriction paths produced unsuccessful connection attempts from their respective restricted source networks.

Nine paths met the validation criteria, while the IoT-to-Guest path remained inconclusive due to the unsuccessful initial connectivity baseline.

Router-local management restrictions were validated separately under Infrastructure Management Validation and are not included in the ten inter-VLAN restriction paths.

#### Validation Outcome

The completed access control tests demonstrated that the selected internal services remained accessible from HomeUsers while the tested connection attempts from IoT and Guest devices were restricted.

The final twelve-rule ACL configuration was retained following validation and connection state configuration review.

The testing process also demonstrated the importance of establishing reliable connectivity baselines, distinguishing endpoint firewall behavior from network access restrictions, and revalidating connectivity after troubleshooting.

#### Testing Limitations

- The tests covered selected endpoints and representative ICMP and TCP traffic rather than every possible protocol and service.
- Guest network restrictions were evaluated under the combined ER605 ACL and EAP610 Guest Network configuration.
- The individual contribution of each Guest network security mechanism was not independently established.
- The IoT-to-Guest restriction lacked a successful destination connectivity baseline.
- The individual behavior of all ACL connection states was not independently tested.
- IPv6 access control enforcement was not validated.
- The reason for the disappearance of the initial temporary Windows Firewall rule was not established.
- The results do not establish comprehensive isolation against every possible network communication method.


### Validation Summary

Following the network redesign and subsequent access control improvements, I consolidated the validation results to evaluate the operational behavior of the implemented network infrastructure.

#### Overall Validation Results

| Validation Area | Result | Status |
|---|---|---|
| WAN failover and failback | 3 of 3 scenarios passed | Passed |
| ISP-side DHCP addressing | Address allocation verified | Passed |
| Wired VLAN addressing | 2 of 2 scenarios passed | Passed |
| Wireless SSID-to-VLAN mapping | 3 of 3 scenarios passed | Passed |
| CCTV onboarding and live viewing | Operational | Passed |
| CCTV TCP connectivity and restrictions | 4 of 4 checks passed | Passed |
| Infrastructure management connectivity | 9 of 9 selected service checks passed | Passed |
| IoT router management restrictions | Tested HTTP and HTTPS services restricted | Passed |
| IoT DHCP and internet connectivity after ACL update | Operational | Passed |
| Initial post-ACL service connectivity | 7 of 7 checks passed | Passed |
| Inter-VLAN restriction testing | 9 passed, 1 inconclusive | Partially validated |
| Connection state configuration | Reviewed for the IoT-to-HomeUsers rule | Reviewed |
| Temporary Windows Firewall rule cleanup | Removal verified | Completed |

#### Access Control Validation Summary

| Validation Metric | Result |
|---|---:|
| Final ER605 ACL rules | 12 |
| Inter-VLAN restriction rules | 10 |
| Router management restriction rules | 2 |
| Inter-VLAN restriction paths tested | 10 |
| Restriction paths meeting validation criteria | 9 |
| Inconclusive restriction paths | 1 |
| Untested inter-VLAN restriction paths | 0 |

All ten inter-VLAN restriction paths were tested, with unsuccessful connection attempts observed from the restricted source networks.

Nine paths met the validation criteria. The IoT-to-Guest restriction remained inconclusive because a successful destination connectivity baseline could not be established.

The Guest network restrictions were evaluated under the combined ER605 ACL and EAP610 Guest Network configuration.

The final twelve-rule ACL configuration was retained following connectivity validation and connection state configuration review.

#### Outstanding Validation Requirements

| Validation Area | Status |
|---|---|
| Independent IoT-to-Guest ACL enforcement | Inconclusive |
| Independent ER605 and EAP610 Guest restriction enforcement | Not isolated |
| Individual ACL connection state behavior | Not independently tested |
| Long-term DHCP reservation persistence | Not fully validated |
| Configuration backup restoration | Not tested |
| WAN failover and failback duration | Not measured |
| Packet loss during WAN transitions | Not measured |
| Existing session continuity during WAN transitions | Not measured |
| Upstream ISP failure with an active physical WAN link | Not tested |
| Wireless coverage and throughput | Not measured |
| IPv6 access control enforcement | Not tested |
| Same-VLAN client isolation | Not independently tested |

#### Overall Validation Outcome

The completed validation demonstrated that the tested network components and services generally operated according to the intended network design, subject to the documented testing limitations.

The ER605 successfully transitioned between the primary and backup WAN connections during physical link disconnection and reconnection.

Wired and wireless clients received IPv4 configurations corresponding to their assigned VLAN networks.

Required internal services remained accessible from HomeUsers, while the tested connection attempts from restricted IoT and Guest networks were unsuccessful.

The validation process also identified opportunities for configuration improvement, including the need for additional router-local management restrictions and the importance of accounting for endpoint firewall behavior during connectivity testing.

The completed tests provide practical evidence of VLAN implementation, IPv4 addressing, DHCP operation, inter-VLAN routing, wireless network segmentation, access control, dual-WAN redundancy, and network troubleshooting.

The results are limited to the tested devices, protocols, services, and network conditions and do not establish comprehensive security isolation or quantitative network performance.


## Troubleshooting and Challenges

During the network redesign and subsequent validation, I encountered several issues involving physical connectivity, VLAN configuration, infrastructure management access, access control policies, and endpoint firewall behavior.

These incidents provided practical experience in identifying network problems, investigating potential causes, implementing corrective actions, and verifying the results.

### Troubleshooting Approach

I applied a structured troubleshooting approach based on the nature of each issue:

- Identify the problem and observe its symptoms.
- Verify physical connectivity and network configuration.
- Examine relevant IP addressing, VLAN assignments, routing, and access control settings.
- Identify the root cause or most likely contributing factor.
- Implement an appropriate corrective action.
- Verify whether the issue has been resolved.
- Document the results and remaining limitations.

### Incorrect Physical Ethernet Connection

**Problem**

During the initial Converge router configuration, my Windows laptop continued receiving unexpected network addressing, and I was unable to access the intended router management interface.

**Investigation**

I initially attempted to resolve the issue by releasing and renewing the DHCP lease using the following commands:

```powershell
ipconfig /release
ipconfig /renew
```

However, the expected network configuration was not obtained.

Further inspection revealed that the Ethernet cable was still connected to a different network device rather than the intended Converge router.

**Corrective Action**

I connected the laptop to the correct Ethernet cable and labeled the cables to improve physical connection identification during subsequent configuration activities.

**Verification**

After correcting the physical connection, I successfully accessed the Converge router management interface and continued the configuration.

**Lesson Learned**

Unexpected DHCP addressing does not necessarily indicate a DHCP server problem. Physical connectivity and device identification should be verified before investigating higher-layer network services.

### Loss of Switch Management Access

**Problem**

During IEEE 802.1Q VLAN configuration on the TL-SG108PE, I lost access to the switch management interface after modifying the VLAN configuration of a switch port.

**Investigation**

The affected switch port had been assigned an incorrect VLAN configuration, preventing the laptop from using the expected management access path.

**Corrective Action**

I transferred the Ethernet connection to another switch port that still provided management access.

This allowed me to regain access to the switch and continue reviewing and configuring the VLAN assignments.

**Verification**

Switch management access was restored, and the VLAN configuration process continued.

Subsequent wired and wireless connectivity tests produced addressing consistent with the intended VLAN configuration.

**Lesson Learned**

Incorrect VLAN membership and PVID configuration can interrupt administrative access even when the switch itself remains operational.

Maintaining an accessible recovery port is important when modifying network infrastructure configuration.

### Loss of Access Point Management Access

**Problem**

During wireless SSID-to-VLAN configuration on the EAP610, I lost access to the access point management interface.

**Investigation**

The client device and access point management interface were associated with different IP subnets, and the available management connection was unsuccessful.

This highlighted the distinction between the access point's management network and the VLAN assignments of its wireless clients.

**Corrective Action**

I reset and reconfigured the EAP610 and enabled its Layer-3 Accessibility feature to support management access from a different IP subnet.

**Verification**

Management access through an Ethernet-connected client was restored.

Subsequent wireless validation confirmed that clients received IPv4 addressing corresponding to their assigned SSID VLANs.

Later management connectivity tests also confirmed that the EAP610 HTTPS management service was reachable from HomeUsers.

**Lesson Learned**

Wireless client connectivity and infrastructure management accessibility are separate operational requirements.

Management VLAN configuration, routed connectivity, and access control policies must be considered when administering an access point from another network segment.

### Incorrect ACL Policy Assignment

**Problem**

During the expansion of the ER605 access control configuration, I identified an incorrect policy assignment in the IoT-to-Guest ACL rule.

**Investigation**

The rule name indicated that traffic from IoT to Guest should be denied. However, reviewing its configuration revealed that the assigned policy was Allow rather than Block.

**Corrective Action**

I changed the policy of `Deny_IoT_to_Guest` from Allow to Block.

I also reviewed the other configured ACL rules against the intended source networks, destination networks, and security requirements.

**Verification**

The corrected policy matched the intended access control configuration.

Later connectivity testing produced an unsuccessful ICMP connection attempt from IoT to a Guest endpoint. However, independent functional validation of this specific ACL remained inconclusive because a successful destination connectivity baseline could not be established.

**Lesson Learned**

Descriptive ACL names do not guarantee that the actual rule parameters are correct.

Configuration verification and functional validation are separate activities, and both are necessary when implementing access control policies.

### Unauthorized Router Management Accessibility

**Problem**

During access control validation, I discovered that the ER605 HTTPS management service remained reachable from the IoT network despite the configured IoT-to-Management restriction.

**Investigation**

A TCP connectivity test to the ER605 management IP address at 192.168.10.1 on port 443 was successful.

This indicated that the existing inter-VLAN restriction did not effectively restrict access to the tested router-local management service.

**Corrective Action**

I configured two additional ACL rules using the built-in IP group `Me` as the destination.

| Rule | Source | Destination | Protocol | Policy |
|---|---|---|---|---|
| Deny_IoT_to_RouterManagement1 | IoT | Me | HTTP | Block |
| Deny_IoT_to_RouterManagement2 | IoT | Me | HTTPS | Block |

The ACL configuration was expanded from ten to twelve rules.

**Verification**

Subsequent TCP connectivity tests confirmed that the tested HTTP and HTTPS management ports were no longer reachable from IoT.

I also verified that gateway ICMP connectivity, DHCP lease renewal, and external HTTPS connectivity remained operational.

Supporting evidence is documented under Infrastructure Management Validation, Figures 23–28.

**Lesson Learned**

Restricting traffic between VLAN networks does not necessarily restrict access to services hosted directly on the router.

Router-local management traffic must be considered separately when designing and validating network access control policies.

### Identifying the Correct Switch Management Service

**Problem**

During infrastructure management validation, the TL-SG108PE did not respond to a TCP connectivity test on port 443.

**Investigation**

The switch remained reachable through ICMP, indicating that basic IP connectivity was operational.

I performed an additional TCP connectivity test on port 80 to determine whether the switch used HTTP rather than HTTPS for management access.

```powershell
Test-NetConnection 192.168.10.2 -Port 443
Test-NetConnection 192.168.10.2 -Port 80
```

The HTTP connectivity test was successful.

**Corrective Action**

I used TCP port 80 as the operational management service for subsequent switch access restriction tests.

No switch service configuration changes were required.

**Verification**

The HTTP management service was reachable from HomeUsers and unreachable from the tested IoT and Guest networks.

Supporting evidence is documented under Infrastructure Management Validation, Figures 21, 22, 25, and 30.

**Lesson Learned**

A failed TCP connectivity test does not necessarily indicate a routing or access control problem.

The destination service and its operational port must be identified before evaluating network reachability or security restrictions.

### Windows Firewall Interference During VLAN 1 Validation

**Problem**

During VLAN 1 access restriction testing, the initial connectivity baseline from HomeUsers to the Windows laptop was unsuccessful.

The Windows laptop was connected to Port 1 of the TL-SG108PE and had received the expected IPv4 address of 192.168.0.34.

**Investigation**

I verified the following:

- Correct IPv4 address, subnet mask, and default gateway.
- Successful connectivity to the VLAN 1 default gateway.
- Successful outbound ICMP connectivity to the MacBook in VLAN 50.
- Windows Ethernet network profile classified as Public.

The successful outbound connectivity and unsuccessful inbound ICMP requests indicated that Windows Firewall filtering was a likely contributing factor.

**Corrective Action**

Rather than disabling Windows Firewall or changing the network profile, I created a temporary inbound ICMPv4 firewall rule.

The rule was restricted to the required protocol, interface, destination IP address, and test source networks.

```powershell
New-NetFirewallRule -DisplayName "HomeLab-ICMP-Validation" `
  -Direction Inbound `
  -Protocol ICMPv4 `
  -IcmpType 8 `
  -Action Allow `
  -Profile Public `
  -InterfaceAlias "Ethernet" `
  -LocalAddress 192.168.0.34 `
  -RemoteAddress 10.10.50.0/28,172.16.30.0/28,192.168.40.0/27
```

**Verification**

| Test Condition | Packet Loss |
|---|---:|
| Before temporary firewall rule | 100% |
| After temporary firewall rule | 0% |

The successful retest following the firewall configuration strongly supported endpoint firewall filtering as the cause of the initial baseline failure.

Supporting evidence is documented under VLAN 1 Access Validation, Figures 43–45.

**Lesson Learned**

Endpoint firewall behavior can affect network connectivity tests and produce results that may be incorrectly attributed to router ACLs.

A working baseline should be established before evaluating network access restrictions.

### Missing Temporary Firewall Rule

**Problem**

After completing the initial VLAN 1 restriction tests, the final HomeUsers connectivity baseline became unsuccessful.

**Investigation**

I verified the Windows laptop's IPv4 configuration, network connection, and firewall profile.

I then attempted to retrieve the temporary firewall rule using PowerShell.

The rule could not be found, including when the verification was repeated using Administrator PowerShell.

The reason for the disappearance of the original rule was not established.

**Corrective Action**

I recreated the temporary firewall rule and verified its presence in the active firewall policy store.

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore `
  -DisplayName "HomeLab-ICMP-Validation" |
  Format-Table DisplayName, Enabled, Profile, Direction, Action
```

I repeated the VLAN 1 connectivity tests and verified the temporary firewall rule after each restriction retest.

**Verification**

| Test Scenario | Packet Loss | Result |
|---|---:|---|
| HomeUsers initial baseline | 0% | Pass |
| IoT-to-LAN restriction | 100% | Pass |
| Guest-to-LAN restriction | 100% | Pass |
| HomeUsers final baseline | 0% | Pass |

The repeated test sequence produced the expected connectivity results.

After completing validation, I removed the temporary firewall rule.

```powershell
Remove-NetFirewallRule -DisplayName "HomeLab-ICMP-Validation"
```

I verified that no matching rule remained in either the persistent or active firewall policy store.

No ER605 ACL changes were made during this troubleshooting process.

Supporting evidence is documented under VLAN 1 Access Validation, Figures 46–52.

**Lesson Learned**

An unsuccessful connectivity attempt should not automatically be interpreted as successful access control enforcement.

Revalidating the initial connectivity baseline and confirming the relevant test conditions improves the reliability of security validation.

Temporary troubleshooting configurations should also be removed and their removal verified after testing.

### Guest Network Restrictions Affecting Baseline Validation

**Problem**

During IoT-to-Guest restriction testing, I was unable to establish a successful connectivity baseline from HomeUsers to a MacBook connected to Guest-WiFi.

**Investigation**

The MacBook had received the expected VLAN 40 IPv4 address of 192.168.40.3.

Both the HomeUsers-to-Guest baseline and the subsequent IoT-to-Guest ICMP connectivity test were unsuccessful.

I reviewed the EAP610 configuration and confirmed that the Guest Network feature was enabled on both 2.4 GHz and 5 GHz frequency bands.

This represented an additional potential restriction mechanism alongside the ER605 ACL configuration.

**Corrective Action**

I retained the existing Guest Network feature and ER605 ACL configuration rather than weakening the operational security configuration solely to establish a connectivity baseline.

I classified the independent IoT-to-Guest ACL validation result as inconclusive.

**Verification**

The unsuccessful IoT-to-Guest connectivity attempt matched the intended restriction.

However, the individual contribution of the ER605 ACL, EAP610 Guest Network feature, or other potential factors could not be independently established.

Supporting evidence is documented under IoT-to-Guest Access Validation, Figures 40–42.

**Lesson Learned**

Multiple security controls can influence the same connectivity test.

Testing limitations should be documented when the individual behavior of each security mechanism cannot be isolated.

### Troubleshooting Summary

| Incident | Technical Area | Finding | Outcome |
|---|---|---|---|
| Incorrect Ethernet connection | Physical connectivity | Connected to the wrong network device | Resolved |
| Switch management access loss | VLAN configuration | Incorrect switch port VLAN configuration | Resolved |
| Access point management access loss | Wireless and management connectivity | Unsuccessful management path between subnets | Resolved |
| Incorrect ACL policy | Access control configuration | Allow assigned instead of Block | Configuration corrected |
| Router management accessibility | Router-local traffic | Existing ACL did not restrict the tested router management service | Resolved for tested services |
| Switch management service identification | TCP service connectivity | HTTP was operational instead of the tested HTTPS port | Identified and validated |
| Windows Firewall interference | Endpoint security | Inbound ICMP filtering strongly supported by testing | Baseline restored |
| Missing temporary firewall rule | Firewall configuration | Previously created rule could not be found | Validation repeated and cleanup completed |
| Guest connectivity baseline | Layered access control | Multiple potential restriction mechanisms | Independent validation inconclusive |

The troubleshooting process strengthened my understanding of physical network connectivity, VLAN behavior, infrastructure management, access control configuration, TCP service identification, endpoint firewall behavior, and systematic connectivity validation.

These incidents also demonstrated the importance of investigating the underlying cause of a connectivity problem rather than applying unnecessary configuration changes or drawing conclusions from a single failed test.


## Lessons Learned

The home network redesign provided an opportunity to apply theoretical networking knowledge to physical infrastructure and develop a deeper understanding of network implementation, troubleshooting, and validation.

### Translating Theory into Practical Implementation

My CCNA preparation provided a foundation in networking concepts through Cisco IOS CLI and Cisco Packet Tracer.

Implementing these concepts using physical TP-Link networking equipment demonstrated that configuration methods may differ between vendors, while the underlying networking principles remain applicable.

Understanding the purpose of a configuration is more important than simply memorizing commands or configuration procedures.

### Network Planning and Scalability

Planning VLAN assignments, IPv4 addressing, subnet capacity, and device roles before implementation helped establish a more organized network architecture.

I learned to consider both current network requirements and potential expansion when selecting subnet sizes and assigning network resources.

A structured addressing scheme also makes network identification, troubleshooting, and future configuration changes easier to manage.

### VLAN Segmentation and Access Control

VLAN segmentation and access control serve different but complementary purposes.

VLANs establish separate Layer 2 broadcast domains, while routing and access control policies determine how traffic can communicate between network segments.

I also learned that network segmentation alone does not guarantee security isolation. Router-local services, wireless guest restrictions, endpoint firewalls, and traffic direction must also be considered.

### Systematic Network Troubleshooting

The configuration and validation process reinforced the importance of investigating connectivity problems systematically.

Starting with physical connectivity, verifying IP addressing, identifying operational services, and reviewing access control policies helped narrow down potential causes.

I learned that an unsuccessful connectivity test does not automatically indicate a routing, VLAN, or ACL problem.

Different network components and endpoint configurations can produce similar symptoms.

### Configuration Verification and Functional Validation

A configuration that appears correct does not necessarily produce the intended operational behavior.

The incorrect IoT-to-Guest ACL policy and the initially accessible ER605 management service demonstrated the importance of reviewing actual configuration parameters and performing functional connectivity tests.

Establishing working connectivity baselines and repeating tests after corrective actions improved the reliability of the validation results.

### Network Security and Testing Limitations

The project demonstrated that multiple security mechanisms can influence the same connectivity test.

The combined ER605 ACL and EAP610 Guest Network configuration limited my ability to independently establish the contribution of each mechanism during certain restriction tests.

I learned the importance of distinguishing confirmed findings, suspected causes, and inconclusive results rather than making assumptions based on incomplete evidence.

### Configuration Management and Recovery

Losing management access to the switch and access point highlighted the importance of maintaining an accessible recovery path when modifying infrastructure settings.

The temporary Windows Firewall rule also demonstrated the importance of verifying configuration changes, maintaining awareness of active test conditions, and removing temporary exceptions after testing.

Maintaining configuration backups and performing controlled configuration changes can reduce the operational impact of configuration errors.

### Technical Documentation

Documenting the network architecture, configuration decisions, troubleshooting incidents, and validation results helped me develop a more structured approach to technical documentation.

I learned to distinguish between implemented configurations, verified operational behavior, outstanding validation requirements, and planned improvements.

Supporting technical claims with actual configuration screenshots and connectivity test results improves the reliability and usefulness of the documentation.

### Overall Learning Outcome

This project strengthened my practical understanding of networking fundamentals and their application to physical network infrastructure.

It also helped me develop skills in network planning, VLAN implementation, IPv4 addressing, DHCP configuration, wireless segmentation, access control, connectivity testing, and systematic troubleshooting.

The experience established a foundation for further development in network operations, infrastructure support, network monitoring, and home lab expansion.


## Future Improvements

Although the core network redesign has been implemented and validated, several opportunities remain to improve network coverage, security, scalability, reliability, and operational visibility.

The following improvements represent planned expansions and potential future enhancements rather than completed implementations.

### Physical Network Expansion

I plan to expand the existing physical network infrastructure to improve wireless coverage and accommodate additional wired and wireless devices.

The planned expansion includes:

- Installing an additional indoor access point on the first floor (`AP-1F-Indoor`).
- Installing an outdoor access point (`AP-Outdoor`).
- Adding a VLAN-capable switch on the second floor.
- Repurposing the existing second-floor access point Ethernet connection as an uplink to the additional switch.
- Connecting the existing EAP610 through the additional switch.
- Extending the existing VLAN architecture to the additional infrastructure.

Before implementation, I will need to evaluate switch port availability, PoE requirements, uplink capacity, and wireless access point placement.

### Management Network Security

The current configuration restricts the tested infrastructure management services from the IoT and Guest networks while maintaining management access from HomeUsers.

Potential improvements include:

- Restricting infrastructure management access to designated administrative devices or the dedicated Management VLAN.
- Reviewing management access from the Servers and initial configuration networks.
- Maintaining a documented wired management recovery path.
- Evaluating infrastructure equipment that supports encrypted management communication where HTTP-only management remains a limitation.

These improvements would further reduce unnecessary exposure of infrastructure management services.

### Access Control Improvements

Further access control validation could provide a more comprehensive understanding of the implemented security policies.

Potential improvements include:

- Independently validating the IoT-to-Guest restriction under controlled test conditions.
- Evaluating the individual contribution of the ER605 ACLs and EAP610 Guest Network feature.
- Testing representative TCP, UDP, and ICMP traffic across additional endpoints.
- Evaluating the behavior of individual ACL connection states.
- Reviewing IPv6 addressing and access control requirements.
- Evaluating same-VLAN client isolation where appropriate.

Any temporary changes introduced for testing should be controlled, documented, and reverted after validation.

### Network Monitoring and Alerting

I plan to explore centralized network monitoring using the existing home lab server.

Potential monitoring capabilities include:

- Network device availability monitoring.
- ICMP reachability and response time monitoring.
- Packet loss monitoring.
- SNMP-based monitoring where supported by the equipment.
- WAN availability and failover monitoring.
- Infrastructure resource utilization monitoring where available.
- Centralized dashboards and alert notifications.
- Historical network performance analysis.

The objective is to improve network visibility and develop practical experience in proactive monitoring, fault detection, and incident investigation.

### Dual-WAN Reliability and Performance Validation

The current dual-WAN validation confirmed successful outbound network path changes during physical WAN disconnection and reconnection.

Additional testing could include:

- Measuring WAN failover and failback duration.
- Measuring packet loss during WAN transitions.
- Evaluating the continuity of existing network sessions.
- Simulating upstream ISP service failure while the physical WAN connection remains active.
- Comparing latency, throughput, and connection stability between both ISP connections.
- Reviewing WAN address persistence and upstream DHCP reservation options.

These tests would provide a more quantitative understanding of the dual-WAN configuration and its operational limitations.

### Wireless Network Optimization

As the wireless infrastructure expands, additional validation could be performed to evaluate wireless performance and coverage.

Potential improvements include:

- Measuring wireless signal strength across different areas.
- Identifying coverage gaps and potential sources of interference.
- Reviewing wireless channel allocation and channel width.
- Measuring wireless throughput.
- Evaluating client roaming between access points.
- Validating SSID-to-VLAN mappings across the expanded infrastructure.

The objective is to improve wireless coverage and connection consistency while maintaining the existing network segmentation.

### IP Address Management

The current IPv4 addressing design provides dedicated subnets and DHCP pools based on estimated network requirements.

Future improvements could include:

- Maintaining a centralized inventory of assigned IP addresses.
- Documenting DHCP reservations and their associated devices.
- Monitoring subnet utilization and available address capacity.
- Validating DHCP reservation persistence following lease renewal and device restart.
- Reviewing subnet capacity before adding additional devices and services.

This would support more consistent address management and future network expansion.

### Configuration Backup and Recovery

Configuration backups have been created for the existing network infrastructure, but controlled restoration has not yet been validated.

Potential improvements include:

- Maintaining dated configuration backups.
- Recording configuration changes and associated reasons.
- Storing backup files securely.
- Establishing a documented configuration recovery procedure.
- Performing controlled backup restoration tests.
- Maintaining an updated record of physical connections and switch port assignments.

These practices would improve configuration recoverability and reduce the operational impact of configuration errors or equipment replacement.

### Home Lab Integration

The Servers VLAN provides a dedicated network segment for the existing Proxmox home lab environment.

Future integration opportunities include:

- Centralized network monitoring.
- Centralized log collection.
- Infrastructure and network service monitoring.
- Network incident simulation.
- Service availability and connectivity testing.
- Additional Linux and Windows Server workloads.
- Evaluation of internal service access requirements and corresponding access control policies.

These activities would extend the existing network infrastructure into a broader environment for developing practical network operations and IT infrastructure skills.

### Future Improvement Priorities

| Improvement Area | Priority | Status |
|---|---|---|
| Management access restrictions | High | Proposed |
| Additional access control validation | High | Proposed |
| Configuration backup and recovery testing | High | Proposed |
| Network monitoring and alerting | High | Planned enhancement |
| Dual-WAN reliability measurement | Medium | Proposed |
| Physical network expansion | Medium | Planned |
| Wireless coverage and performance optimization | Medium | Proposed |
| IP address management | Medium | Proposed |
| Additional home lab integration | Medium | Ongoing development |

### Project Conclusion

This project represents the practical evolution of my home network from a basic flat LAN with dual-WAN redundancy into a structured, VLAN-based network infrastructure.

By applying the networking concepts acquired during my CCNA studies, I implemented dedicated network segments, structured IPv4 addressing, DHCP services, IEEE 802.1Q VLAN configuration, wireless VLAN mapping, and access control policies using physical networking equipment.

The implementation and subsequent validation provided practical experience in network design, configuration, troubleshooting, security policy verification, and technical documentation.

While additional validation and improvements remain necessary, the current infrastructure establishes a foundation for continued learning in network operations, infrastructure support, network monitoring, virtualization, and network security.
