\# Enterprise Network Project



\## 1. Project Overview

Design and implementation of an enterprise network infrastructure using Cisco Packet Tracer. The project focuses on network segmentation, inter-VLAN communication, automated IP addressing, and internal network services.



\## 2. Project Objectives

\- Design a structured enterprise network topology.

\- Implement VLAN segmentation.

\- Configure trunk links between switches.

\- Enable inter-VLAN routing using Router-on-a-Stick.

\- Configure DHCP for client devices.

\- Deploy internal DNS and HTTP services.

\- Verify network connectivity and service functionality.

\- Document device configurations and network implementation.



\## 3. Network Technologies

\- Cisco Packet Tracer

\- Cisco IOS

\- VLANs and 802.1Q Trunking

\- Router-on-a-Stick

\- DHCP

\- DNS

\- HTTP

\- IPv4 Addressing

\- Network Troubleshooting



\## 4. VLAN Design



| VLAN ID | VLAN Name | Network |

|---|---|---|

| 10 | Administration | 192.168.10.0/24 |

| 20 | IT | 192.168.20.0/24 |

| 30 | Servers | 192.168.30.0/24 |

| 99 | Management | 192.168.99.0/24 |

| 999 | Native VLAN | No IP assigned |



\## 5. Network Infrastructure

\- R1: Cisco Router configured for inter-VLAN routing and DHCP.

\- SW1: Main access and distribution switch.

\- SW2: Access switch connected to SW1.

\- Server1: Hosts internal DNS and HTTP services.

\- Four client PCs distributed across VLANs 10 and 20.



\## 6. Network Services



\### DHCP

Configured on R1 for VLAN 10 and VLAN 20 to automatically assign IP addresses to client devices.



\### DNS

Configured on Server1 with the internal domain:

`www.enterprise.local`



\### HTTP

An internal website is hosted on Server1 and accessible through its IP address and DNS hostname.



\## 7. Testing and Verification

\- Verified inter-VLAN connectivity.

\- Tested communication between client devices.

\- Verified DHCP address assignment.

\- Verified DNS name resolution.

\- Accessed the internal HTTP website from client devices.



\## 8. Project Structure

\- `Packet-Tracer/` – Network simulation files.

\- `Configurations/` – Router and switch configurations.

\- `Screenshots/` – Implementation and testing evidence.

\- `Documentation/` – Network design and technical documentation.



\## 9. Planned Improvements

\- SSH remote device management.

\- Access Control Lists (ACLs).

\- Switch Port Security.

\- Additional network security and management features.



\## 10. Project Status

Core network implementation completed. Documentation and security enhancements are in progress.



Completed Features

\### Secure Remote Management (SSH)



\- SSH Version 2 enabled on R1, SW1, and SW2.

\- Local user authentication configured.

\- RSA 1024-bit keys generated.

\- Telnet access disabled on VTY lines.

\- Dedicated Management VLAN 99 configured.

\- Switch management IP addresses:

&#x20; - SW1: `192.168.99.2`

&#x20; - SW2: `192.168.99.3`

\- SSH connectivity tested successfully from PC1 to all three devices.



See \[SSH-Secure-Management.md](Documentation/SSH-Secure-Management.md) for configuration details and verification results.

