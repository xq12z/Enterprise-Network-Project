
# Switch Security and Hardening

## 1. Overview

This document describes the Layer 2 security measures implemented on SW1 and SW2 in the Enterprise Network Project.

The objective is to reduce unauthorized network access and improve switch security.

## 2. Port Security

Port Security was configured on all active end-device access ports.

### SW1
| Interface | VLAN | Connected Device |
|---|---:|---|
| Fa0/1 | 10 | PC1 |
| Fa0/2 | 20 | PC2 |
| Fa0/3 | 30 | Server1 |

### SW2
| Interface | VLAN | Connected Device |
|---|---:|---|
| Fa0/1 | 10 | PC3 |
| Fa0/2 | 20 | PC4 |

### Configuration

The following commands were used on access interfaces:

```cisco
switchport mode access
switchport port-security
switchport port-security mac-address sticky
```

Sticky MAC learning records the connected device's MAC address in the switch configuration.

The maximum number of secure MAC addresses is 1 by default. The default violation action is shutdown.

### Verification

Port Security was verified using:

```cisco
show port-security
show port-security interface fa0/1
show running-config
```

The verification confirmed that the active access ports learned their connected devices' MAC addresses.

## 3. Unused Port Shutdown

Unused switch interfaces were administratively disabled to reduce the risk of unauthorized connections.

### SW1
- FastEthernet0/4 through FastEthernet0/24

### SW2
- FastEthernet0/3 through FastEthernet0/24
- GigabitEthernet0/2

### Configuration

```cisco
interface range fa0/4-24
 description UNUSED-PORT
 shutdown
```

On SW2, GigabitEthernet0/2 was also configured with:

```cisco
interface gigabitEthernet0/2
 description UNUSED-PORT
 switchport mode access
 shutdown
```

### Verification

```cisco
show interfaces status
```

Unused interfaces were confirmed to be in the disabled state.

## 4. Secure Remote Management (SSH)

SSH Version 2 was enabled on both switches to provide secure remote management.

The configuration includes:
- SSH Version 2
- Local username authentication
- Domain name: enterprise.local
- VTY lines configured for local login
- Telnet access disabled by allowing SSH transport only

### Verification

```cisco
show ip ssh
show running-config
```

SSH connectivity was tested successfully from PC1 to both switches.

## 5. Management VLAN

A dedicated management VLAN was configured.

| Device | Management IP |
|---|---|
| SW1 | 192.168.99.2/24 |
| SW2 | 192.168.99.3/24 |

Default gateway:

```cisco
ip default-gateway 192.168.99.1
```

## 6. Security Summary

The following security measures have been implemented:

- Port Security with Sticky MAC on active access ports.
- Unused switch ports administratively disabled.
- SSH Version 2 for secure remote administration.
- Dedicated management VLAN (VLAN 99).
- Native VLAN 999 on trunk links.

These configurations improve Layer 2 security and strengthen network management.
