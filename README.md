# Enterprise Network Defense Lab

[![Security Architecture](https://img.shields.io/badge/Architecture-Enterprise%20Defense-blue.svg)](docs/firewall_architecture.md)
[![pfSense CE](https://img.shields.io/badge/Firewall-pfSense%20CE%202.7.2-orange.svg)](configs/firewall/pfsense_config.xml.example)
[![Suricata IDS/IPS](https://img.shields.io/badge/IDS%2FIPS-Suricata-green.svg)](rules/)
[![Wazuh SIEM](https://img.shields.io/badge/SIEM-Wazuh-red.svg)](configs/monitoring/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An enterprise-grade network security defense lab simulating a secure multi-zone architecture (External, DMZ, Internal, and OpenVPN Remote Access). Designed, implemented, and verified using GNS3, pfSense CE, Suricata IDS/IPS, and Wazuh SIEM.

---

## 1. Project Overview

This repository showcases a complete cybersecurity defense architecture built for enterprise environments. It incorporates robust perimeter defense, micro-segmentation, zero-trust remote access, deep packet inspection (IDS/IPS), and centralized SIEM monitoring.

### Key Highlights:
- Secure Multi-Zone Architecture: Enforces strict boundary isolation between External, DMZ, Internal, and VPN zones.
- Stateful Packet Filtering & Egress Filtering: Implemented via pfSense CE with a comprehensive rule base (35+ granular rules).
- Encrypted Remote Access: OpenVPN SSL/TLS remote access with Split Tunneling and strict user access policies.
- Zone-Based Intrusion Detection (Suricata): Custom rules tailored to WAN, DMZ, and LAN sensors to prevent alert duplication and detect port scans, DoS floods, SQLi/XSS, and C2 beacons.
- Centralized Security Monitoring (Wazuh SIEM): Syslog log aggregation, custom correlation rules, and real-time security event tracking.

---

## 2. Network Architecture & Topology

The lab is modeled around 4 distinct security zones calculated using standard IP addressing.

| Zone Name | Network CIDR | Subnet Mask | Gateway / Interface | Connected Assets |
| :--- | :--- | :--- | :--- | :--- |
| External | `192.168.42.0/24` | `255.255.255.0` | `192.168.42.1` (NAT1) | Kali Linux, External Clients |
| DMZ | `10.56.1.0/24` | `255.255.255.0` | `10.56.1.254` (`em1` / OPT1) | Web Server (`10.56.1.10`) |
| Internal | `10.56.2.0/24` | `255.255.255.0` | `10.56.2.254` (`em2` / LAN) | Admin Host, Employee PC, Wazuh Manager, DB Server |
| VPN Pool | `10.56.3.0/24` | `255.255.255.0` | `10.56.3.1` (`tun` / OpenVPN) | Remote Employee Clients (`10.56.3.2+`) |

### Topology Diagram:
```mermaid
flowchart LR
    subgraph EXT["EXTERNAL ZONE (192.168.42.0/24)"]
        NAT["GNS3 NAT1<br/>192.168.42.1"]
        KALI["Kali Attacker / Client<br/>192.168.42.223"]
    end

    subgraph FW["pfSense Enterprise Firewall (CE 2.7.2)"]
        WAN["WAN (em0)<br/>192.168.42.44"]
        DMZ_IF["OPT1 (em1)<br/>10.56.1.254"]
        LAN_IF["LAN (em2)<br/>10.56.2.254"]
        OVPN["OpenVPN Server<br/>UDP/1194"]
    end

    subgraph DMZ["DMZ ZONE (10.56.1.0/24)"]
        WEB["Nginx Web Server<br/>10.56.1.10"]
    end

    subgraph LAN["INTERNAL ZONE (10.56.2.0/24)"]
        ADMIN["Admin Host<br/>10.56.2.1"]
        EMP["Employee PC<br/>10.56.2.10"]
        WAZUH["Wazuh SIEM Manager<br/>10.56.2.20"]
        DB["Database Server<br/>10.56.2.30"]
    end

    subgraph VPN["VPN POOL (10.56.3.0/24)"]
        CLI["Remote VPN Client<br/>10.56.3.2"]
    end

    NAT --- WAN
    KALI --- WAN
    WAN ==>|"NAT HTTP/S (80/443)"| DMZ_IF
    WAN -->|"Default Deny"| LAN_IF
    DMZ_IF --- WEB
    LAN_IF --- ADMIN
    LAN_IF --- EMP
    LAN_IF --- WAZUH
    LAN_IF --- DB
    CLI -.->|"UDP/1194"| WAN
    WAN --- OVPN
    OVPN -.->|"Split Tunnel (LAN + Web DMZ)"| LAN_IF
```

> Topology Files: GNS3 project files and draw.io diagrams are available in [`topology/`](topology/).

---

## 3. Key Security Controls

1. Firewall Micro-Segmentation (pfSense):
   - Default Deny: Strict inbound/outbound rules on all interfaces.
   - Egress Filtering: Blocks unauthorized outbound protocols (e.g., FTP `TCP/21`) from internal networks.
   - Lateral Movement Prevention: Explicitly blocks traffic from DMZ to Internal LAN and restricts VPN clients from accessing database servers (`TCP/3306`) or pfSense WebGUI.
   - Configuration Template: [`configs/firewall/pfsense_config.xml.example`](configs/firewall/pfsense_config.xml.example) · Full Policy Table: [`configs/firewall/firewall_policy.csv`](configs/firewall/firewall_policy.csv)

2. Zero-Trust OpenVPN Remote Access:
   - Certificate-only authentication (RSA 2048-bit CA, SHA256) with TLS Static Key protection.
   - Split tunneling enforced to prevent full-tunnel proxy risks and eliminate internet-over-VPN leakage.
   - Client Profile Template: [`configs/vpn/remote-employee.ovpn.example`](configs/vpn/remote-employee.ovpn.example)

3. Zone-Based Intrusion Detection (Suricata):
   - WAN Sensor: Detects Port Scans (SYN/NULL/XMAS) and DoS/DDoS SYN floods.
   - DMZ Sensor: Detects Web Attacks (SQLi, XSS) and inspects custom Hex signatures.
   - LAN Sensor: Monitors internal egress for Malware C2 beaconing.
   - Rule Files: [`rules/wan_custom.rules`](rules/wan_custom.rules), [`rules/dmz_custom.rules`](rules/dmz_custom.rules), [`rules/lan_custom.rules`](rules/lan_custom.rules)

4. Centralized SIEM (Wazuh):
   - Aggregates pfSense firewall logs and Suricata JSON alerts via Syslog (`UDP/514`).
   - Custom correlation rules (`configs/monitoring/local_rules.xml`) trigger high-severity alerts (Level 10-15) on Wazuh Dashboard.

---

## 4. Detection & Verification Results

The lab has been rigorously tested across 37 firewall/VPN scenarios and 5 core IDS/SIEM attack scenarios:

| Test ID | Category | Attack Vector / Scenario | Sensor / Interface | Expected Result | Actual Result | Status | Evidence |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| FW-01 | NAT / Firewall | External -> DMZ Web (`TCP/80`) | WAN (`em0`) | Allow HTTP traffic | `HTTP/1.1 200 OK` (Nginx) | PASS | [`assets/firewall_demo/fw-01-external-http-dmz.png`](assets/firewall_demo/fw-01-external-http-dmz.png) |
| FW-04 | Firewall | DMZ -> Internal LAN (`ICMP`) | DMZ (`em1`) | Block lateral movement | `100% packet loss` | PASS | [`assets/firewall_demo/fw-04-dmz-internal-blocked.png`](assets/firewall_demo/fw-04-dmz-internal-blocked.png) |
| VPN-01 | OpenVPN | VPN Client -> Internal LAN | `tun` / LAN | Connect & Ping LAN PC | `0% packet loss` (`ttl=63`) | PASS | [`assets/firewall_demo/vpn-01-connect-lan.png`](assets/firewall_demo/vpn-01-connect-lan.png) |
| IDS-01 | Suricata IDS | Port Scan (`nmap -sS`) | WAN (`em0`) | Detect SYN scan | Wazuh Rule `100100` (Level 10) | PASS | [`docs/ids_monitoring_testing.md`](docs/ids_monitoring_testing.md) |
| IDS-03 | Suricata IDS | Web Attack (`UNION SELECT`) | DMZ (`em1`) | Detect SQL Injection | Wazuh Rule `100102` (Level 13) | PASS | [`docs/ids_monitoring_testing.md`](docs/ids_monitoring_testing.md) |
| IDS-05 | Suricata IDS | Custom Payload (`2411856`) | DMZ (`em1`) | Detect Hex Payload | Wazuh Rule `100104` (Level 15) | PASS | [`docs/ids_monitoring_testing.md`](docs/ids_monitoring_testing.md) |

---

## 5. Repository Directory Structure

```text
enterprise-network-defense-lab/
├── .gitignore                         # Excludes system files, heavy videos (.mp4), and logs
├── README.md                          # Main project documentation (this file)
├── topology/                          # Network topology and addressing
│   ├── enterprise_topology.drawio     # Architecture diagram source
│   ├── enterprise_topology.gns3       # GNS3 lab project file
│   ├── enterprise_topology.png        # Network architecture export
│   ├── ip_addressing_table.csv        # Complete IP assignment table
│   └── network_interfaces.csv         # pfSense and switch port bindings
├── configs/                           # Device configuration templates (Sanitized)
│   ├── firewall/
│   │   ├── pfsense_config.xml.example # Sanitized pfSense XML configuration
│   │   └── firewall_policy.csv        # Granular firewall rule inventory
│   ├── vpn/
│   │   └── remote-employee.ovpn.example # Sanitized OpenVPN client profile
│   └── monitoring/
│       ├── ossec.conf                 # Wazuh Manager configuration
│       └── local_rules.xml            # Custom Wazuh SIEM correlation rules
├── rules/                             # Custom Suricata IDS/IPS detection rules
│   ├── wan_custom.rules               # WAN perimeter rules (Port Scan, DoS)
│   ├── dmz_custom.rules               # DMZ rules (SQLi, XSS, Student ID Hex)
│   └── lan_custom.rules               # LAN internal egress rules (C2 Beacon)
├── docs/                              # Technical design and testing reports
│   ├── subnet_calculation.md          # IP subnetting and CIDR planning
│   ├── firewall_architecture.md       # pfSense firewall design & rule matrix
│   ├── vpn_architecture.md            # OpenVPN server & PKI deployment guide
│   ├── detection_analysis.md          # Suricata & Wazuh detection analysis
│   ├── firewall_vpn_testing.md        # Firewall & VPN testing guide and results
│   ├── ids_monitoring_testing.md      # IDS/SIEM testing guide and demo links
│   └── references.md                  # Standards and technical references
└── assets/                            # Verification evidence and screenshots
    ├── firewall_demo/                 # Firewall test screenshots
    └── vpn_demo/                      # VPN evidence
```

---

## 6. References & Standards
- NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Security.
- NIST SP 800-77 Rev. 1: Guide to IPsec VPNs and Secure Remote Access.
- OWASP Top 10: Web Application Vulnerability Mitigation Strategies.
- Suricata Rules Reference Guide: Official Signature Syntax & Flow Keywords.
- Wazuh SIEM Documentation: Custom Rule Decoders & Alert Correlation.
