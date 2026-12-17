# DHCP Snooping – Enterprise Network Project

## 1. Overview
DHCP Snooping is a Layer 2 security feature implemented on SW1 and SW2 to protect the network against rogue DHCP servers and unauthorized DHCP messages.

## 2. Configuration

DHCP Snooping was enabled on VLANs 10 and 20 on both switches.

Option 82 insertion was disabled for Packet Tracer compatibility.

### SW1
- Trusted Interface: GigabitEthernet0/1 (connected to R1)
- Untrusted Interfaces: User access ports
- Protected VLANs: 10, 20

### SW2
- Trusted Interface: GigabitEthernet0/1 (connected to SW1)
- Untrusted Interfaces: User access ports
- Protected VLANs: 10, 20

## 3. Verification

The following commands were used:

```cisco
show ip dhcp snooping
show ip dhcp snooping binding
```

## 4. DHCP Testing Results

| Device | IP Address | VLAN | Result |
|---|---|---|---|
| ADMIN-PC01 | 192.168.10.21 | 10 | Passed |
| IT-PC01 | 192.168.20.21 | 20 | Passed |
| ADMIN-PC02 | 192.168.10.22 | 10 | Passed |
| IT-PC02 | 192.168.20.22 | 20 | Passed |

All four PCs successfully renewed their DHCP leases.

DHCP Snooping binding tables confirmed the IP-to-MAC mappings on both switches.

## 5. Security Outcome

- DHCP Snooping enabled on SW1 and SW2.
- Trusted and untrusted interfaces configured.
- DHCP address assignment verified across VLANs 10 and 20.
- Binding tables verified on both switches.

## 6. Notes

Option 82 insertion was disabled due to compatibility behavior observed during testing in Cisco Packet Tracer.