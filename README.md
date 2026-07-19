#  Enterprise Network Design | Multi-Area OSPF & Virtual Links

## About The Project 
This repository contains a comprehensive Cisco Packet Tracer lab that simulates a multi-area enterprise network. The project focuses on integrating various routing and switching technologies, including VLANs, Inter-VLAN routing, DHCP, and Multi-Area OSPF configurations with Virtual Links.
![Network topology](TOPOLGY.png)

---

## Key Technologies & Concepts 
* **IPv4 Subnetting (VLSM):** Designing optimal subnets for specific host requirements.
* **Switching:** VLANs creation, Access/Trunk ports configuration.
* **Inter-VLAN Routing:** Using a Multilayer Switch (SVI) to route traffic between VLANs.
* **DHCP Services:** Centralized DHCP Server with `ip helper-address` for different broadcast domains.
* **Routing:** Multi-Area OSPF (Area 0, Area 50, Area 100).
* **Advanced OSPF:** Configuring OSPF Virtual Links across a transit area.

---

## Tasks Accomplished

### 1. Subnetting & IP Allocation
* Subnetted the major network `200.40.10.0/24` to accommodate exactly 5 hosts per subnet.
* Formula used: `2^n - 2 >= 5` -> Host bits = 3.
* New Subnet Mask: `/29` (`255.255.255.248`) with a block size of 8.
  * **VLAN 10:** `200.40.10.0/29`
  * **VLAN 20:** `200.40.10.8/29`
  * **VLAN 30:** `200.40.10.16/29`

### 2. VLANs & Inter-VLAN Routing
* Configured VLANs (10, 20, 30) on the Multilayer Switch.
* Enabled `ip routing` and created Switch Virtual Interfaces (SVIs) to act as Default Gateways for the PCs.

### 3. Centralized DHCP Server Configuration
* Configured a DHCP server residing in VLAN 30 to serve IP addresses to VLAN 10, 20, and 30.
* Applied `ip helper-address [Server-IP]` on VLAN 10 & 20 SVIs to forward DHCP broadcast requests to the server.
* **Troubleshooting Note:** Overwrote the default `serverPool` on the Packet Tracer DHCP service to ensure the PC in VLAN 30 successfully receives its Default Gateway.

### 4. Multi-Area OSPF Configuration
* Implemented OSPF across three distinct areas:
  * **Area 0 (Backbone):** Left-side network containing the Multilayer Switch and Router13.
  * **Area 50 (Transit Area):** The middle core network.
  * **Area 100:** Right-side network hosting the Google Server (`8.8.8.0/24`).

### 5. OSPF Virtual Link Setup
* **The Challenge:** Area 100 was not directly connected to Area 0, violating OSPF backbone design rules, which prevented Area 100 routes from being injected into Area 0.
* **The Solution:** Created an OSPF Virtual Link through Area 50 to logically connect the ABR of Area 100 (Router8) to the ABR of Area 0 (Router10).
* Hardcoded the `router-id` on both ABRs to ensure stable Virtual Link formation:
  * On Router10: `area 50 virtual-link 8.8.8.8`
  * On Router8: `area 50 virtual-link 10.10.10.10`

### 6. End-to-End Reachability (Testing)
* Successfully verified full network convergence.
* Pings from PCs in VLAN 10/20/30 (Area 0) can successfully reach the simulated Google Server (`8.8.8.8`) in Area 100.

---

##  How to Use This Lab 
1. Download the `.pkt` file from this repository.
2. Open it using **Cisco Packet Tracer** (Version 8.0 or higher is recommended).
3. To test connectivity, open any PC in the VLANs (e.g., PC0), go to Command Prompt, and type:
   ```cmd
   ping 8.8.8.8
