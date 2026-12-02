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

