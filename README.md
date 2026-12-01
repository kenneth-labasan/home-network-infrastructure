# Home Network Infrastructure Redesign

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
        R["TP-Link ER605<br/>Dual-WAN Router"]
        SW["TP-Link TL-SG108PE<br/>PoE Switch"]
        AP["TP-Link EAP610 AX1800<br/>Access Point"]

        R --- SW
        SW ---|PoE| AP
    end

    subgraph SERVER["VLAN 20 - Servers"]
        SRV["Dell OptiPlex 3090<br/>Home Lab Server"]
    end

    subgraph IOT["VLAN 30 - IoT"]
        CAM["TP-Link VIGI C340"]
        FUTURE["Future IoT Devices"]
    end

    subgraph GUEST["VLAN 40 - Guest"]
        G["Guest Devices"]
    end

    subgraph USER["VLAN 50 - Home Users"]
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

    SW --- SRV
    SW ---|PoE| CAM
    SW --- LAP1
    SW --- PC

    AP -.-|AP-2F-Room| WLAN
    AP -.-|Guest-WiFi| G
    AP -.-|IoT| FUTURE

    ISP1 -.-|Alternative Wi-Fi| WLAN
    ISP2 -.-|Alternative Wi-Fi| WLAN

    classDef planned stroke-dasharray:5 5
    class FUTURE planned
```

*Solid lines represent wired connections, while dashed lines represent wireless connectivity. Infrastructure devices are grouped according to their management VLAN.*

**Design Note:** VLAN 1 was used during the initial configuration. VLAN 10 serves as the dedicated infrastructure management network.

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

Ten LAN-to-LAN access control rules were configured on the TP-Link ER605.

| ID | Rule Name | Source VLAN | Destination VLAN | Policy |
|---|---|---|---|---|
| 1 | Deny_Guest_to_Management | 40 - Guest | 10 - Management | Block |
| 2 | Deny_Guest_to_Servers | 40 - Guest | 20 - Servers | Block |
| 3 | Deny_Guest_to_IoT | 40 - Guest | 30 - IoT | Block |
| 4 | Deny_Guest_to_HomeUsers | 40 - Guest | 50 - HomeUsers | Block |
| 5 | Deny_IoT_to_Management | 30 - IoT | 10 - Management | Block |
| 6 | Deny_IoT_to_Servers | 30 - IoT | 20 - Servers | Block |
| 7 | Deny_IoT_to_HomeUsers | 30 - IoT | 50 - HomeUsers | Block |
| 8 | Deny_IoT_to_Guest | 30 - IoT | 40 - Guest | Block |
| 9 | Deny_Guest_to_LAN | 40 - Guest | 1 - LAN | Block |
| 10 | Deny_IoT_to_LAN | 30 - IoT | 1 - LAN | Block |

All ten ACL rules share the following configuration:

| Parameter | Configuration |
|---|---|
| Policy | Block |
| Protocols | ALL |
| Direction | LAN-to-LAN |
| Effective Time | Any |

![ER605 Access Control Configuration](assets/configuration/er605-acl-config.png)

*Figure 7. Configured LAN-to-LAN access control rules on the TP-Link ER605.*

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

### Security Design Rationale

The access control configuration was designed to:

- Restrict Guest devices from accessing other internal VLAN networks.
- Restrict IoT devices from initiating communication with other internal VLAN networks.
- Protect infrastructure management interfaces and home lab services from unnecessary access.
- Reduce unauthorized communication between network segments.
- Maintain required internet connectivity and legitimate network services.

### Access Control Review and Improvement

The initial access control configuration consisted of six deny rules.

During a subsequent review, I identified four additional communication paths that were not explicitly restricted:

- IoT to HomeUsers.
- IoT to Guest.
- Guest to VLAN 1.
- IoT to VLAN 1.

I expanded the ACL configuration from six to ten rules to address these gaps.

During configuration verification, I identified that the IoT-to-Guest rule had been assigned an Allow policy instead of Block. I corrected the policy and reviewed all ten rules against the intended access control requirements.

This review reinforced the importance of verifying actual rule parameters rather than relying solely on descriptive rule names.

### Post-Configuration Service Verification

After implementing the additional ACL rules, I performed connectivity checks to determine whether the changes affected existing network services.

| Test | Result |
|---|---|
| CCTV live viewing from HomeUsers using VIGI PC Client | Pass |
| Internet connectivity from HomeUsers | Pass |
| Internet connectivity from Guest-WiFi | Pass |
| Internet connectivity from IoT Wi-Fi | Pass |
| ER605 management access from HomeUsers | Pass |
| TL-SG108PE management access from HomeUsers | Pass |
| EAP610 management access from HomeUsers | Pass |

All seven service connectivity checks passed following the ACL update.

The VIGI C340 camera remained accessible through VIGI PC Client from the HomeUsers network despite the additional IoT-to-HomeUsers block rule.

### Access Control Considerations

The ER605 LAN isolation feature remains disabled. Individual ACL rules are used to implement selective inter-network traffic restrictions.

The Guest Network feature is also enabled on the EAP610 Guest-WiFi SSID, providing an additional access restriction mechanism at the wireless access point.

The configured ER605 LAN-to-LAN ACL rules do not control communication between clients within the same LAN.

Devices connected directly to either ISP router operate outside the ER605-managed VLAN architecture and its inter-VLAN access control policies.

### Verification Status

- ACL configuration review: 10 of 10 rules match the intended policy.
- Post-configuration service connectivity: 7 of 7 checks passed.
- Comprehensive ACL restriction testing: Pending.

The successful service connectivity checks demonstrate that the tested network services remained operational following the configuration changes.

However, these results do not independently establish that every configured traffic restriction is enforced. Detailed source-to-destination restriction testing is documented separately under Testing and Validation.

