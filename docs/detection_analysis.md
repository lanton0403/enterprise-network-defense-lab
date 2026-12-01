# Detection Analysis - Suricata IDS/IPS & Wazuh SIEM

## 1. Scope and Zone-Based Rule Architecture

The system deploys custom Suricata detection rules segregated by network zone on pfSense (`wan_custom.rules`, `dmz_custom.rules`, and `lan_custom.rules`). Rules cover 4 attack categories (Port Scanning, DoS/DDoS, Web Attack SQLi/XSS, Malware C2) alongside a custom Hex tracking payload (SID 1000005). All Suricata alerts are forwarded via Syslog (`UDP/514`) to Wazuh Manager (`10.56.2.20`) and correlated using custom rules in `local_rules.xml`.

| Attack Category | Monitoring Sensor | Suricata SID | Wazuh Rule ID | Detection Content |
| --- | --- | --- | --- | --- |
| Port Scanning | WAN (`em0`) | 1000001 - 1000004 | 100100 | TCP SYN scan, ICMP ping sweep, NULL scan, XMAS scan |
| DoS / DDoS Flood | WAN (`em0`) | 1002001 - 1002005 | 100101 | SYN/UDP/ICMP flood, HTTP GET flood, Slowloris |
| Web Attack (SQLi/XSS) | DMZ (`em1`) | 1001001 - 1001040 | 100102 | SQLi (`UNION SELECT`, tautology), XSS, path traversal |
| Custom Tracking Payload | DMZ (`em1`) | 1000005 | 100104 | Hex pattern `|32 34 31 31 38 35 36|` in payload |
| Malware C2 Beacon | LAN (`em2`) | 1001101 - 1001103 | 100103 | HTTP beacon (`/gate.php`), `bot_id=` parameter, DNS C2 |

## 2. Detection Logic

- Port Scanning (`wan_custom.rules`): Tracks probe packets by source address (`track by_src`) within short sliding windows (SYN scan: 20 SYN packets in 5 seconds; NULL/XMAS scan: 10 packets with anomalous TCP flags in 5 seconds; ICMP ping sweep: 10 Echo Requests in 10 seconds).
- DoS / DDoS (`wan_custom.rules`): Tracks traffic volume by destination address (`track by_dst`) combined with alert rate-limiting (`type both` / `type limit`) to detect flooding without exhausting Wazuh log capacity.
- Web Attack & Custom Payload (`dmz_custom.rules`): Utilizes Suricata sticky buffers (`http.uri`, `http.request_body`, `http.user_agent`). URIs are normalized and URL-decoded before pattern matching against SQLi/XSS signatures, regular expressions (`pcre`), or Hex tracking strings (`|32 34 31 31 38 35 36|`).
- Malware C2 (`lan_custom.rules`): Applies to outbound traffic from the internal network (`10.56.2.0/24`) toward external networks. Inspects HTTP POST requests (`/gate.php`), `bot_id=` parameters, anomalous User-Agents, and simulated C2 domain queries.

## 3. Core Test Results

| Test ID | Attack Category | Capture Interface | Suricata SID | Wazuh Rule (Level) | Result |
| --- | --- | --- | --- | --- | --- |
| IDS-01 | Port Scanning (`nmap -sS`) | WAN (`em0`) | 1000001 | 100100 (Level 10) | PASS |
| IDS-02 | DoS / SYN Flood (`hping3`) | WAN (`em0`) | 1002001 | 100101 (Level 12) | PASS |
| IDS-03 | Web Attack (`UNION SELECT`) | DMZ (`em1`) | 1001001 | 100102 (Level 13) | PASS |
| IDS-04 | Malware C2 Beacon (`/gate.php`) | LAN (`em2`) | 1001101 | 100103 (Level 12) | PASS |
| IDS-05 | Custom Tracking Payload | DMZ (`em1`) | 1000005 | 100104 (Level 15) | PASS |

## 4. Technical Notes and Optimization

### 4.1. Alert Deduplication via Zone-Based Rule Separation
- Deploying a single unified rule set across all three pfSense interfaces (`WAN`, `DMZ`, `LAN`) causes external web attack traffic to traverse `em0` and `em1` simultaneously, resulting in duplicate alerts on the Wazuh Dashboard.
- Resolution: Segregate rule sets by zone function:
  - `WAN (em0)` monitors external reconnaissance and perimeter DoS.
  - `DMZ (em1)` inspects deep application-layer HTTP traffic targeting the Web Server (`SQLi`, `XSS`, `Custom Hex`).
  - `LAN (em2)` monitors internal outbound traffic for malware C2 beacons prior to pfSense NAT translation.

### 4.2. Simultaneous Activation of Scan and DoS Rules
- High-intensity SYN flooding triggers both the SYN flood rule (SID 1002001) and the SYN scan rule (SID 1000001) due to the high volume of SYN packets generated within the 5-second window. This is expected behavior for Suricata engine pattern matching and is controlled via `threshold` filters.

### 4.3. Signature-Based Detection Limitations
- Evasion Techniques: Double URL encoding, SQL comment insertion (`/**/`), or modified User-Agent strings can bypass static signatures.
- Encrypted Traffic (TLS/HTTPS): Suricata operates in passive inspection mode without SSL/TLS decryption, limiting payload inspection on port 443 without dedicated SSL inspection proxies.
- C2 Identification Scope: Current C2 rules rely on simulated URL/parameter patterns; production environments require behavioral analysis (periodic connection frequency, JA3 fingerprinting, anomalous DNS queries).

