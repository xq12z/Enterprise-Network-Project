# SSH Secure Management

## 1. Overview

SSH (Secure Shell) was configured to provide secure remote management access to the enterprise network devices.

SSH Version 2 is enabled on the router and both switches. Local user authentication is used for administrative access.

## 2. Management IP Addressing

| Device | Management Interface | IP Address |
|---|---|---|
| R1 | G0/0.99 | 192.168.99.1 |
| SW1 | VLAN 99 | 192.168.99.2 |
| SW2 | VLAN 99 | 192.168.99.3 |

Management subnet: 192.168.99.0/24

Default gateway for the switches: 192.168.99.1

## 3. SSH Configuration

The following security settings were applied:

- SSH Version 2 enabled.
- Domain name configured as enterprise.local.
- Local administrative account configured.
- RSA key pair generated using a 1024-bit modulus.
- VTY lines configured with local authentication.
- Remote access restricted to SSH.

VTY configuration:

```cisco
login local
transport input ssh
```

## 4. Verification and Testing

SSH connectivity was successfully tested from PC1 to all three network devices.

| Device | Destination IP | Result |
|---|---|---|
| R1 | 192.168.10.1 | Successful |
| SW1 | 192.168.99.2 | Successful |
| SW2 | 192.168.99.3 | Successful |

All three devices accepted SSH login using the local administrative account.

## 5. Security Notes

- Passwords and password hashes are intentionally excluded from this documentation.
- SSH is used instead of Telnet for remote management.
- Management access is provided through the dedicated management VLAN 99.

## 6. Project Status

SSH secure remote management has been configured and tested successfully on R1, SW1, and SW2.