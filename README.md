# Enterprise SOC & Privileged Access Management (PAM) Homelab

A virtualized enterprise network security lab designed to simulate real-world perimeter defense, network segmentation, endpoint detection, centralized SIEM log monitoring, and Privileged Access Management (PAM) on commodity hardware.

## Network Topology

```text
                        [ Internet / WAN ]
                                |
                       +--------+--------+

                       |  Sophos /       |
                       |  FortiGate FW   |
                       +---+----+----+---+

                           |    |    |
            +--------------+    |    +--------------+

            |                   |                   |
     [ LAN Segment ]     [ DMZ Segment ]    [ Security / Mgmt ]
     172.16.16.0/24       10.10.20.0/24        10.10.58.0/24

            |                   |                   |
   +--------+--------+   +------+------+   +--------+--------+

   | Windows Server  |   | Web / App   |   | Wazuh SIEM      |
   | Active Directory|   | Test Server |   | ManageEngine    |
   | Endpoints (EDR) |   |             |   | PAM360 / FortiPAM|
   +-----------------+   +-------------+   +-----------------+
```


## 🔐 Key Security Controls Implemented
- Perimeter & Segmentation: Firewall policies enforcing strict least-privilege traffic rules between LAN, DMZ, and Management zones, alongside Intrusion Prevention System (IPS) inspection.
- Identity & Access Management: Windows Server Active Directory domain controller configured with role-based access control (RBAC) and Group Policy Objects (GPOs).
- Endpoint & Threat Detection: Sophos Endpoint Detection & Response (EDR) integrated with centralized log forwarding to Wazuh SIEM for alert correlation and triage.
- Privileged Access Management (PAM): Privileged session recording, credential vaulting, and just-in-time admin elevation tested using ManageEngine PAM360 connected to a FortiGate virtual firewall.
- Traffic & Vulnerability Analysis: Packet capture inspection with Wireshark and internal vulnerability scanning with Nessus.

## Purpose & Community Impact
Built to test enterprise security architectures safely without costly cloud subscriptions, and used as a hands-on blueprint for mentoring aspiring Nigerian cybersecurity engineers transitioning from non-computing backgrounds.


## Lab Implementation Previews

### 1. Multi-Zone Network Segmentation & DHCP Scopes (Sophos Firewall)
![Sophos Firewall Segmentation](sophos-dhcp-segmentation.png)

### 2. Privileged Access Management (PAM360) Session Auditing
![PAM360 Managed Sessions](pam360-recorded-sessions.png)

### 3. Recorded Privileged SSH Session into FortiGate-Lab
![FortiGate PAM SSH Session](fortigate-pam-ssh-session.png)

### 4. Windows Server 2022 Active Directory (`estherslab.com`)
![Windows Server Active Directory](active-directory-estherslab.png)
