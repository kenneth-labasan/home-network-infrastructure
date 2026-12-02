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

I used the Windows traceroute command to observe changes in the outbound network path.

```powershell
tracert youtube.com
```

| Test Scenario | Expected WAN Path | Observed WAN Path | Result |
|---|---|---|---|
| Primary WAN available | Converge | Converge | Pass |
| Primary WAN unavailable | PLDT | PLDT | Pass |
| Primary WAN restored | Converge | Converge | Pass |

The changes in the observed second hop demonstrated that the outbound network path transitioned between the two ISP connections.

The test was also repeated with the client connected through the TL-SG108PE switch to verify failover behavior within the downstream network infrastructure.

<!-- Insert WAN failover and failback validation evidence here -->

The tests confirmed the observed WAN path changes but did not measure failover duration, packet loss, or existing session continuity.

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

The TP-Link VIGI C340 was connected to a switch port assigned to VLAN 30.

I identified the camera's assigned IP address through the ER605 DHCP client list and added the camera to VIGI PC Client.

| Validation | Result |
|---|---|
| Camera received an IP address from VLAN 30 | Pass |
| Camera successfully added to VIGI PC Client | Pass |
| CCTV live viewing from HomeUsers | Pass |
| CCTV accessibility after ACL expansion | Pass |

<!-- Insert CCTV connectivity validation evidence here -->

### Infrastructure Management Validation

DHCP reservations were configured for selected infrastructure devices to provide consistent management addressing.

| Device | Management IP Address | Validation |
|---|---|---|
| TP-Link ER605 | 192.168.10.1 | GUI accessible |
| TP-Link TL-SG108PE | 192.168.10.2 | GUI accessible |
| TP-Link EAP610 | 192.168.10.3 | GUI accessible |

Management access from the HomeUsers network was successfully verified after the ACL configuration was expanded.

Long-term DHCP reservation persistence and management access restrictions require additional validation.

### ACL Validation

Following the expansion of the ACL configuration from six to ten rules, all seven post-configuration service connectivity checks passed.

The detailed service verification results are documented in the Network Access Control section.

Additional source-to-destination tests are required to independently verify the configured traffic restrictions.

### Validation Summary

| Validation Area | Status |
|---|---|
| WAN failover and failback | Passed - observed path changes |
| ISP-side DHCP addressing | Passed |
| Selected wired VLAN addressing | Passed |
| Wireless SSID-to-VLAN mapping | Passed |
| CCTV connectivity | Passed |
| Infrastructure management accessibility | Passed |
| Post-ACL service connectivity | Passed - 7 of 7 checks |
| Comprehensive ACL enforcement | Pending |
| DHCP reservation persistence | Pending |
| Configuration backup restoration | Not tested |
| Quantitative WAN failover performance | Not measured |

The completed tests demonstrate the operational behavior of the tested network components and services.

Additional validation remains necessary to assess access control enforcement, long-term addressing consistency, recovery procedures, and failover performance.
