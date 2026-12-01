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

    ISP1 --- R
    ISP2 --- R

    subgraph INFRA["VLAN 1 - Network Infrastructure"]
        R["TP-Link ER605<br/>Dual-WAN Router"]
        SW["TP-Link TL-SG108PE<br/>PoE Switch"]
        AP["TP-Link EAP610 AX1800<br/>Access Point"]

        R --- SW
        SW ---|PoE| AP
    end

    subgraph SERVER["VLAN 20 - Home Lab"]
        SRV["Dell OptiPlex 3090<br/>Home Lab Server"]
    end

    subgraph IOT["VLAN 30 - CCTV and IoT"]
        CAM["TP-Link VIGI C340"]
        FUTURE["Future IoT Devices"]
    end

    subgraph GUEST["VLAN 40 - Guest Network"]
        G["Guest Devices"]
    end

    subgraph USER["VLAN 50 - Personal Devices"]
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
    AP -.-|IoT - Planned| FUTURE

    ISP1 -.-|Alternative Wi-Fi| WLAN
    ISP2 -.-|Alternative Wi-Fi| WLAN
```

*Solid lines represent wired connections, while dashed lines represent wireless connectivity. VLAN groups represent logical network membership.*

**Design Note:** Wireless devices connected directly to Home-WiFi-1 or Home-WiFi-2 operate outside the intended VLAN 50 connection path and may bypass the ER605-managed inter-VLAN access policies.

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
