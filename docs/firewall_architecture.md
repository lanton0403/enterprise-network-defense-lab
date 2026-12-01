# pfSense Firewall & VPN Architecture (CE 2.7.2)

Scope: Firewall and VPN defense subsystems, security monitoring, and boundary isolation.
Reference Config: [`pfsense_config.xml.example`](../configs/firewall/pfsense_config.xml.example) - Full Policy Table: [`firewall_policy.csv`](../configs/firewall/firewall_policy.csv) - Test Results: [`firewall_vpn_testing.md`](firewall_vpn_testing.md)

## 1. Objectives and System Placement

The pfSense CE 2.7.2 firewall running in GNS3 performs four primary functions: routing, stateful packet inspection, network address translation, and OpenVPN server hosting. The system enforces strict multi-zone isolation under a default-deny and least-privilege model.

| Interface | pfSense Name | Zone | IP Address | Connected Assets |
|---|---|---|---|---|
| `em0` | WAN | External | `192.168.42.44/24` | NAT1 `192.168.42.1`, EXT-PC, EXT-CLIENT |
| `em1` | OPT1 | DMZ | `10.56.1.254/24` | WEB-SERVER `10.56.1.10` |
| `em2` | LAN | Internal | `10.56.2.254/24` | ADMIN-HOST `.1`, EMPLOYEE-PC `.10`, WAZUH `.20`, DB `.30` |
| `tun` | OpenVPN | VPN | `10.56.3.1/24` | VPN client `10.56.3.2 - .254` |

```mermaid
flowchart LR
    subgraph EXT["EXTERNAL - 192.168.42.0/24"]
        NAT1["NAT1<br/>192.168.42.1"]
        EXTPC["EXT-PC<br/>192.168.42.205"]
        EXTCLIENT["EXT-CLIENT<br/>192.168.42.50"]
    end

    subgraph FW["pfSense-Firewall-1 - CE 2.7.2"]
        WANIF["WAN em0<br/>192.168.42.44"]
        DMZIF["OPT1 em1<br/>10.56.1.254"]
        LANIF["LAN em2<br/>10.56.2.254"]
        OVPN["OpenVPN Server<br/>UDP4/1194 - 10.56.3.0/24"]
    end

    subgraph DMZ["DMZ - 10.56.1.0/24"]
        WEB["WEB-SERVER<br/>10.56.1.10"]
    end

    subgraph LAN["INTERNAL - 10.56.2.0/24"]
        ADMIN["ADMIN-HOST<br/>10.56.2.1"]
        EMP["EMPLOYEE-PC<br/>10.56.2.10"]
        WAZUH["WAZUH-MANAGER<br/>10.56.2.20"]
        DB["DB-SERVER<br/>10.56.2.30"]
    end

    subgraph VPNZ["VPN - 10.56.3.0/24"]
        VPNCLIENT["VPN client<br/>10.56.3.2"]
    end

    NAT1 --- WANIF
    EXTPC --- WANIF
    EXTCLIENT --- WANIF
    WANIF ==>|"TCP 80/443 via NAT"| DMZIF
    WANIF -->|"Default Deny"| LANIF
    DMZIF --- WEB
    LANIF --- ADMIN
    LANIF --- EMP
    LANIF --- WAZUH
    LANIF --- DB
    VPNCLIENT -.->|"UDP/1194"| WANIF
    WANIF --- OVPN
    OVPN -.->|"LAN + Web DMZ"| LANIF
```

## 2. Policy Matrix and Design Principles

| Source ? / Destination ? | External | DMZ | Internal | VPN Pool | pfSense |
|---|---|---|---|---|---|
| External | - | Allow TCP 80/443 via NAT | Block all | Block all | Allow ICMP and UDP 1194 |
| DMZ | Allow TCP 80/443 updates | - | Block all | Block all | Allow ICMP and DNS 53 |
| Internal | Allow TCP 80/443 and ICMP | Allow TCP 80/443 | - | Block all | Allow DNS 53 and WebGUI from `.1` |
| VPN | Block all | Allow TCP 80/443 to Web | Allow except DB 3306 & SSH/WebGUI | - | Allow DNS 53 |

Core Security Principles:
- Default Deny and Rule Ordering: Rules are evaluated top-down and match on the first rule hit. Specific allow rules precede broad block rules, and each interface ends with a default-deny rule with logging enabled.
- Stateful Inspection: All allow rules maintain state tables, automatically permitting return traffic without reverse rules.
- Least Privilege: Only required protocols, ports, and source/destination addresses are permitted. Lateral movement from DMZ to Internal is strictly blocked, and WebGUI administration is restricted to `10.56.2.1`.

## 3. Firewall Rule Summary

The system consists of 36 primary policies: 1 optional bogon network block on WAN and 35 filtering rules across 4 interfaces.

### 3.1. WAN Interface

| # | Rule ID | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 0 | FW-WAN-00 | Block | Any | Bogon Networks | Any | * | No | Block bogon networks on WAN interface |
| 10 | FW-WAN-01 | Pass | UDP | Any | WAN Address | 1194 | Yes | Allow external OpenVPN connections |
| 20 | FW-WAN-02 | Pass | TCP | Any | WEB_SERVER | 80 | Yes | Publish HTTP via NAT port forward |
| 30 | FW-WAN-03 | Pass | TCP | Any | WEB_SERVER | 443 | Yes | Publish HTTPS via NAT port forward |
| 40 | FW-WAN-04 | Pass | ICMP | Any | WAN Address | * | No | Allow ICMP echo diagnostics |
| 50 | FW-WAN-05 | Block | TCP | Any | WAN Address | 22 | Yes | Block external SSH administrative access |
| 60 | FW-WAN-06 | Block | Any | Any | DMZ_NET | * | Yes | Block all other access to DMZ zone |
| 70 | FW-WAN-07 | Block | Any | Any | LAN_NET | * | Yes | Block absolute external access to LAN |
| 80 | FW-WAN-08 | Block | Any | Any | Any | * | Yes | Default deny rule on WAN interface |

### 3.2. OPT1 - DMZ Interface

| # | Rule ID | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 10 | FW-DMZ-01 | Pass | ICMP | DMZ_NET | PFSENSE_DMZ | * | No | Allow ping gateway `10.56.1.254` |
| 20 | FW-DMZ-02 | Pass | UDP | DMZ_NET | PFSENSE_LAN | 53 | No | Internal DNS resolution via Unbound |
| 30 | FW-DMZ-03 | Pass | TCP | DMZ_NET | PFSENSE_LAN | 53 | No | Fallback TCP DNS resolution |
| 40 | FW-DMZ-04 | Block | Any | DMZ_NET | LAN_NET | * | Yes | Prevent lateral movement from DMZ to LAN |
| 50 | FW-DMZ-05 | Block | Any | DMZ_NET | VPN_NET | * | Yes | Prevent DMZ connecting to VPN clients |
| 60 | FW-DMZ-06 | Pass | TCP | WEB_SERVER | Any | 80 | Yes | Download OS updates via HTTP |
| 70 | FW-DMZ-07 | Pass | TCP | WEB_SERVER | Any | 443 | Yes | Download OS updates via HTTPS |
| 80 | FW-DMZ-08 | Block | Any | Any | Any | * | Yes | Default deny rule on DMZ interface |

### 3.3. LAN - Internal Interface

| # | Rule ID | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 5 | FW-LAN-00 | Pass | TCP | ADMIN_HOST | pfSense | 443 | No | Restrict WebGUI config to admin host `10.56.2.1` |
| 10 | FW-LAN-01 | Pass | TCP | LAN_NET | WEB_SERVER | 80 | Yes | Internal HTTP access to DMZ Web Server |
| 20 | FW-LAN-02 | Pass | TCP | LAN_NET | WEB_SERVER | 443 | Yes | Internal HTTPS access to DMZ Web Server |
| 30 | FW-LAN-03 | Block | Any | LAN_NET | DMZ_NET | * | Yes | Block non-HTTP/S management ports to DMZ |
| 40 | FW-LAN-04 | Block | Any | LAN_NET | VPN_NET | * | Yes | Block proactive connection to VPN subnet |
| 50 | FW-LAN-05 | Pass | UDP | LAN_NET | PFSENSE_LAN | 53 | No | Internal DNS resolution |
| 60 | FW-LAN-06 | Pass | TCP | LAN_NET | PFSENSE_LAN | 53 | No | Fallback TCP DNS resolution |
| 70 | FW-LAN-07 | Pass | TCP | LAN_NET | Any | 80 | No | Outbound HTTP internet access |
| 80 | FW-LAN-08 | Pass | TCP | LAN_NET | Any | 443 | No | Outbound HTTPS internet access |
| 90 | FW-LAN-09 | Pass | ICMP | LAN_NET | Any | * | No | Outbound ICMP ping diagnostics |
| 100 | FW-LAN-10 | Block | Any | Any | Any | * | Yes | Default deny and egress filtering rule on LAN |

### 3.4. OpenVPN Interface

| # | Rule ID | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 5 | FW-VPN-00a | Pass | TCP | VPN_NET | WEB_SERVER | 443 | No | Allow HTTPS access to DMZ Web Server |
| 6 | FW-VPN-00b | Pass | TCP | VPN_NET | WEB_SERVER | 80 | No | Allow HTTP access to DMZ Web Server |
| 10 | FW-VPN-01 | Block | TCP | VPN_NET | PFSENSE_LAN | 22 | Yes | Block SSH management over VPN |
| 20 | FW-VPN-02 | Block | TCP | VPN_NET | PFSENSE_LAN | 443 | Yes | Block WebGUI access over VPN |
| 30 | FW-VPN-03 | Block | TCP | VPN_NET | DB_SERVER | 3306 | Yes | Block direct database access |
| 40 | FW-VPN-04 | Pass | Any | VPN_NET | LAN_NET | * | Yes | Access authorized internal resources |
| 50 | FW-VPN-05 | Block | Any | VPN_NET | DMZ_NET | * | Yes | Block other ports into DMZ |
| 60 | FW-VPN-06 | Block | Any | VPN_NET | Any | * | Yes | Block internet egress through VPN tunnel |

## 4. NAT and Device Management

- Inbound Port Forwarding: Redirects ports 80 and 443 from WAN to `10.56.1.10`. NAT reflection is disabled to allow internal clients to access the web server directly while preserving original source IPs for monitoring.
- Outbound NAT: Applied exclusively to `10.56.2.0/24` and `10.56.1.0/24`. No NAT is configured for the VPN subnet `10.56.3.0/24` to prevent VPN traffic from leaking to the internet.
- System Security: HTTPS WebGUI administration on port 443 with dedicated certificate, SSH service disabled, NTP time synchronization with `0.vn.pool.ntp.org` (`Asia/Ho_Chi_Minh`), and hardware checksum offloading disabled on virtual network interfaces.

## 5. Security Monitoring Integration and Defense Evaluation

- SIEM Integration: Suricata sensors deployed on WAN, OPT1, and LAN interfaces feed logs and alerts into Wazuh SIEM at `10.56.2.20:514` via Syslog.
- Test Validation: 37 test scenarios executed successfully (23 firewall tests and 14 VPN tests), validating robust network-layer perimeter defense.

