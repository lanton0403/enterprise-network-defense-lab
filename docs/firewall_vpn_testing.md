# Firewall and VPN Testing

Documentation and evidence for 8 test scenarios covering firewall (pfSense) and OpenVPN implementations.

## 1. Directory Structure

| Component | Description |
| :--- | :--- |
| `README.md` | Execution guide and test analysis |
| `evidence/` | Directory containing test screenshots (`FW-01` - `FW-06`, `VPN-01` - `VPN-02`) |

---

## 2. Environment and Test Nodes

| Node | Test Role | IP Address | Configuration Notes |
| :--- | :--- | :--- | :--- |
| `KALI-LINUX` (External) | External client / OpenVPN Client | `192.168.42.223` (WAN) / `10.56.3.2` (VPN) | Static route `10.56.0.0/16 via 192.168.42.44` |
| `pfSense-FW1` | Core Firewall & OpenVPN Server | `192.168.42.44` (WAN) / `10.56.2.254` (LAN) | pfSense CE 2.7.2, NAT Port Forward & OpenVPN UDP/1194 |
| `WEB-SERVER` (DMZ) | DMZ Web Server | `10.56.1.10` | Nginx HTTP (Port 80) |
| `EMPLOYEE-PC` (LAN) | Internal LAN Workstation | `10.56.2.10` | Zone isolation testing |
| `DB-SERVER` (LAN) | Internal Database Server | `10.56.2.30` | MySQL port access test (`TCP/3306`) over VPN |
| `ADMIN-HOST` (LAN) | Internal Admin Host | `10.56.2.1` (`192.168.102.112` via bridge) | Egress filtering test |

---

## 3. Summary of Test Results

| Test ID | Category | Access Flow | Protocol / Port | Expected Result | Actual Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| `FW-01` | NAT / Firewall | External -> DMZ Web | `TCP/80` (`192.168.42.44` -> `10.56.1.10`) | Allow access (`HTTP 200 OK`) | Returns `HTTP/1.1 200 OK` (`nginx/1.31.9`) | Pass | `evidence/fw-01-external-http-dmz.png` |
| `FW-02` | Firewall (WAN) | External -> DMZ SSH | `TCP/22` (`10.56.1.10`) | Block direct connection | `Connection timed out` | Pass | `evidence/fw-02-external-dmz-ssh-blocked.png` |
| `FW-03` | Firewall (WAN) | External -> Internal LAN | `ICMP` (`10.56.2.10`) | Block inbound to LAN | `4 packets transmitted, 0 received, 100% packet loss` | Pass | `evidence/fw-03-external-internal-blocked.png` |
| `FW-04` | Firewall (DMZ) | DMZ -> Internal LAN | `ICMP` (`10.56.1.10` -> `10.56.2.10`) | Prevent lateral movement | `10 packets transmitted, 0 packets received, 100% packet loss` | Pass | `evidence/fw-04-dmz-internal-blocked.png` |
| `FW-05` | Firewall (DMZ) | DMZ -> pfSense WebGUI | `TCP/443` (`10.56.1.10` -> `10.56.2.254`) | Block administration access | `curl: (28) Connection timed out after 5001 milliseconds` | Pass | `evidence/fw-05-dmz-webgui-blocked.png` |
| `FW-06` | Firewall (LAN) | Internal -> Internet (Egress) | `TCP/21` (`1.1.1.1:21`) | Block unencrypted FTP egress | `TcpTestSucceeded : False` (Ping succeeds) | Pass | `evidence/fw-06-internal-egress-blocked.png` |
| `VPN-01` | OpenVPN | VPN Client -> Internal LAN | `UDP/1194` Tunnel + `ICMP` (`10.56.2.10`) | Assign IP `10.56.3.2` and ping LAN | `tun0` active (`10.56.3.2/24`), ping `0% packet loss` (`ttl=63`) | Pass | `evidence/vpn-01-connect-lan.png` |
| `VPN-02` | OpenVPN | VPN Client -> DMZ Web & LAN DB | `TCP/80` (`10.56.1.10`) & `TCP/3306` (`10.56.2.30`) | Allow DMZ Web, block LAN MySQL | Web returns `HTTP/1.1 200 OK`; MySQL returns `Connection timed out` | Pass | `evidence/vpn-02-dmz-db-policy.png` |
