\# Testing and Verification



\## 1. Inter-VLAN Connectivity



\*\*Test:\*\* Ping from PC1 (VLAN 10) to PC2 (VLAN 20).



\*\*Command:\*\*

`ping 192.168.20.21`



\*\*Result:\*\* PASS



\- Packets Sent: 4

\- Packets Received: 4

\- Packet Loss: 0%



\## 2. DHCP Assignment



\*\*Test:\*\* Verify automatic IP configuration on PC1.



\*\*Command:\*\*

`ipconfig /all`



\*\*Result:\*\* PASS



\- IPv4 Address: 192.168.10.21

\- Subnet Mask: 255.255.255.0

\- Default Gateway: 192.168.10.1

\- DHCP Server: 192.168.10.1

\- DNS Server: 192.168.30.10

\- DNS Suffix: enterprise.local



\## 3. DNS Resolution



\*\*Test:\*\* Resolve the internal domain name.



\*\*Command:\*\*

`nslookup www.enterprise.local`



\*\*Result:\*\* PASS



\- DNS Server: 192.168.30.10

\- Resolved Hostname: www.enterprise.local

\- Resolved IP Address: 192.168.30.10



\*\*Observation:\*\* The initial DNS request timed out, but the subsequent query successfully resolved the hostname.



\## 4. HTTP Access via DNS



\*\*Test:\*\* Access the internal website using its DNS hostname.



\*\*URL:\*\*

`http://www.enterprise.local`



\*\*Result:\*\* PASS



\- The internal enterprise website loaded successfully using its hostname.



\## 5. Client-to-Server Connectivity



\*\*Test:\*\* Ping from PC1 to Server1.



\*\*Command:\*\*

`ping 192.168.30.10`



\*\*Result:\*\* PASS



\- PC1 successfully reached Server1.



\## 6. Summary



The network successfully passed the five connectivity and service verification tests.



Verified services and features:

\- Inter-VLAN Routing

\- DHCP Address Assignment

\- DNS Name Resolution

\- HTTP Website Access

\- Client-to-Server Connectivity



Further security enhancements and documentation remain planned.

