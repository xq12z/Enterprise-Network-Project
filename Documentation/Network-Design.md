\# Network Design Documentation



\## 1. Network Overview

The Enterprise Network Project is designed using Cisco Packet Tracer. The network uses a hierarchical structure consisting of one router, two switches, one server, and four client PCs.



\## 2. Network Topology



\- R1 connects to SW1 through GigabitEthernet0/1 on SW1.

\- SW1 connects to SW2 through GigabitEthernet0/2 on SW1 and GigabitEthernet0/1 on SW2.

\- SW1 connects to PC1, PC2, and Server1.

\- SW2 connects to PC3 and PC4.



\## 3. VLAN Design



| VLAN ID | VLAN Name | Network |

|---|---|---|

| 10 | Administration | 192.168.10.0/24 |

| 20 | IT | 192.168.20.0/24 |

| 30 | Servers | 192.168.30.0/24 |

| 99 | Management | 192.168.99.0/24 |

| 999 | Native | No IP assigned |



\## 4. IP Addressing



| Device | Interface | IP Address |

|---|---|---|

| R1 | G0/0.10 | 192.168.10.1/24 |

| R1 | G0/0.20 | 192.168.20.1/24 |

| R1 | G0/0.30 | 192.168.30.1/24 |

| R1 | G0/0.99 | 192.168.99.1/24 |

| Server1 | NIC | 192.168.30.10/24 |



Client PCs in VLAN 10 and VLAN 20 receive IP addresses dynamically through DHCP.



\## 5. Switching Configuration



\- SW1 and SW2 use access ports to connect end devices.

\- Trunk links carry VLANs 10, 20, 30, 99, and 999.

\- Native VLAN is configured as VLAN 999.

\- 802.1Q encapsulation is used for VLAN tagging.



\## 6. Routing Configuration



Router-on-a-Stick is implemented on R1 using subinterfaces on GigabitEthernet0/0.



Each subinterface provides the default gateway for its corresponding VLAN.



\## 7. Network Services



\- DHCP: Configured on R1 for VLAN 10 and VLAN 20.

\- DNS: Configured on Server1 using the hostname www.enterprise.local.

\- HTTP: Internal website hosted on Server1.



\## 8. Verification



The following tests were completed successfully:



\- Inter-VLAN connectivity.

\- Client-to-server connectivity.

\- DHCP address assignment.

\- DNS name resolution.

\- HTTP website accessibility using IP address and DNS hostname.



\## 9. Future Improvements



\- SSH remote management.

\- Access Control Lists.

\- Switch Port Security.

