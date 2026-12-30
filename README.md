# Multi-Site Network Design and Simulation

## Project Type
Academic Group Project

## Project Overview

This project focuses on designing and simulating a multi-site network connecting three locations in Saudi Arabia:

- Abha
- Dammam
- Taif

The network was developed using Cisco Packet Tracer and consists of three Cisco routers, three switches, and seven computers distributed across three local area networks (LANs).

RIP dynamic routing was implemented to enable communication between the three locations.

## Technologies Used

- Cisco Packet Tracer
- Cisco 1841 Routers
- Cisco 2960 Switches
- RIP Dynamic Routing
- IPv4 Addressing
- ICMP

## Network Architecture

The network consists of three interconnected LANs:

| Location | Router | Connected Devices |
|----------|--------|-------------------|
| Abha | ABHA Router | 3 PCs |
| Dammam | DAMMAM Router | 2 PCs |
| Taif | TAIF Router | 2 PCs |

Each location has its own LAN connected through a Cisco switch.

The routers communicate using RIP dynamic routing to exchange network information.

## Key Features

- Three interconnected LANs.
- Dynamic routing using RIP.
- Static IPv4 addressing.
- Inter-site connectivity.
- Routing table verification.
- Network simulation and testing.

## Network Topology

The following screenshot illustrates the complete network topology.

![Network Topology](screenshots/01_Network_Topology.png)

## Configuration & Testing

### 1. IPv4 Configuration

The following screenshot shows the IP configuration of PC3.

![PC3 IP Configuration](screenshots/02_PC3_IP_Configuration.png)

### 2. Abha to Dammam Connectivity Test

The connectivity test confirms successful communication between Abha and Dammam.

**Result: 0% packet loss**

![Abha to Dammam Connectivity](screenshots/03_Connectivity_Test_Abha_Dammam.png)

### 3. Abha to Taif Connectivity Test

The connectivity test confirms successful communication between Abha and Taif.

**Result: 0% packet loss**

![Abha to Taif Connectivity](screenshots/04_Connectivity_Test_Abha_Taif.png)

### 4. RIP Routing Table Verification

The following screenshot shows the routing table of the ABHA router.

The routing table was checked using:

`show ip route`

![ABHA Routing Table](screenshots/05_ABHA_Routing_Table.png)

## Testing & Validation

| Test Case | Expected Result | Actual Result | Status |
|-----------|-----------------|---------------|--------|
| Abha to Dammam | Successful connectivity | 0% packet loss | Passed |
| Abha to Taif | Successful connectivity | 0% packet loss | Passed |
| RIP Routing | Dynamic routes displayed | Routes verified | Passed |
| IPv4 Configuration | Correct IP configuration | Configuration verified | Passed |

## Repository Structure

```text
Multi-Site-Network-Design/
│
├── README.md
│
├── files/
│   └── Mohammed Samili.pkt
│
└── screenshots/
    ├── 01_Network_Topology.png
    ├── 02_PC3_IP_Configuration.png
    ├── 03_Connectivity_Test_Abha_Dammam.png
    ├── 04_Connectivity_Test_Abha_Taif.png
    └── 05_ABHA_Routing_Table.png
```

## Project Files

### Cisco Packet Tracer File

[Download Network Simulation File](files/Mohammed%20Samili.pkt)

The `.pkt` file contains the complete network topology and device configurations.

### Screenshots

All network configuration and testing screenshots are available in the [screenshots folder](screenshots/).

## How to Open the Project

1. Download the `.pkt` file from the e Simulation Mode to inspect network communication.

## Collaboration

This project was developed as an academic group project in collaboration with one classmate.

The project involved network design, device configuration, dynamic routing, connectivity testing, and documentation.

## Project Outcomes

- Designed a multi-site network connecting three locations.
- Configured Cisco routers and switches.
- Implemented RIP dynamic routing.
- Verified inter-site connectivity.
- Tested network communication using ICMP.
- Documented network configurations and testing results.
- Gained practical experience in network design and simulation.

## Project Status

**Completed | Academic Group Project**

## Author

**Mohammed Sumaili**

GitHub: https://github.com/MohammedSumaili-beep

*Developed collaboratively as an academic group project.*
