

\# ACL Policy and Testing



\## 1. VLAN20-FILTER



Applied inbound on R1 interface GigabitEthernet0/0.20.



\### Policy

\- Allows ICMP echo-reply traffic from VLAN 20 to VLAN 10.

\- Allows established TCP return traffic from VLAN 20 to VLAN 10.

\- Blocks new traffic initiated from VLAN 20 to VLAN 10.

\- Allows DNS queries from VLAN 20 to server 192.168.30.10 (UDP/TCP port 53).

\- Allows HTTP traffic from VLAN 20 to server 192.168.30.10 (TCP port 80).

\- Blocks other IP traffic from VLAN 20 to the server.

\- Allows other traffic from VLAN 20 to other destinations.



\## 2. SSH-MGMT-ACCESS



Applied inbound on the VTY lines of R1, SW1, and SW2.



\### Policy

\- Permits SSH management access from VLAN 10 (192.168.10.0/24).

\- Permits SSH management access from VLAN 20 (192.168.20.0/24).

\- Denies SSH management access from all other source networks.



\## 3. Verification Results



| Test | Expected Result | Result |

|---|---|---|

| VLAN 20 to VLAN 10 ping | Blocked | Passed |

| VLAN 10 to VLAN 20 ping | Allowed | Passed |

| VLAN 20 to server DNS | Allowed | Passed |

| VLAN 20 to server HTTP | Allowed | Passed |

| VLAN 20 to server ping | Blocked | Passed |

| Admin PC SSH to R1, SW1, SW2 | Allowed | Passed |

| IT PC SSH to R1, SW1, SW2 | Allowed | Passed |

| Server VLAN SSH to R1 | Denied | Passed |



\## 4. Security Notes



\- SSH Version 2 is enabled on network devices.

\- VTY access is restricted using a standard ACL.

\- Unused switch ports are administratively shut down.

\- Port Security with sticky MAC addresses is configured on active access ports.

\- Configuration files must not expose passwords or password hashes.



