# Subnet Planning & CIDR Allocation

This document explains the subnet calculation methodology and the IPv4 address allocation across the 4 network zones.

---

## 1. Network ID Derivation

The network address space is calculated using an ID-based prefix formula (`2411856`):

$$\text{Prefix Index} = 2411856 \pmod{200} = 56$$

All network zones utilize a `/24` prefix (`255.255.255.0`), providing $2^8 - 2 = 254$ usable host IP addresses per subnet.

---

## 2. Overall Subnet Allocation Table

| Zone Name | Network Address | CIDR | Subnet Mask | Usable IP Range | Broadcast | Gateway / Interface |
|---|---|---|---|---|---|---|
| External | `192.168.42.0` | `/24` | `255.255.255.0` | `192.168.42.1 - 192.168.42.254` | `192.168.42.255` | `192.168.42.1` (NAT1) / pfSense WAN (`.44`) |
| DMZ | `10.56.1.0` | `/24` | `255.255.255.0` | `10.56.1.1 - 10.56.1.254` | `10.56.1.255` | `10.56.1.254` (pfSense `em1` OPT1) |
| Internal | `10.56.2.0` | `/24` | `255.255.255.0` | `10.56.2.1 - 10.56.2.254` | `10.56.2.255` | `10.56.2.254` (pfSense `em2` LAN) |
| VPN | `10.56.3.0` | `/24` | `255.255.255.0` | `10.56.3.1 - 10.56.3.254` | `10.56.3.255` | `10.56.3.1` (OpenVPN Server `tun`) |

---

## 3. Zone Roles and Scope

1. External (`192.168.42.0/24`): Internet connection interface via GNS3 NAT1 (`.1`). pfSense WAN static IP is `192.168.42.44`, testing nodes (Kali Linux, External Clients) obtain dynamic IPs via DHCP.
2. DMZ (`10.56.1.0/24`): Neutral isolation zone hosting public-facing services (`WEB-SERVER` at `10.56.1.10`), completely isolated from the internal network.
3. Internal (`10.56.2.0/24`): Internal enterprise zone housing `ADMIN-HOST` (`10.56.2.1`), `EMPLOYEE-PC` (`10.56.2.10`), and `WAZUH-MANAGER` (`10.56.2.20`).
4. VPN (`10.56.3.0/24`): Tunnel IP pool allocated dynamically to remote OpenVPN clients (`10.56.3.2+`), enforcing Split Tunneling policies to authorized resources only.

