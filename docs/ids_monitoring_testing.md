# Security Monitoring Testing (Suricata IDS/IPS & Wazuh SIEM)

Documentation and video evidence for 5 core test scenarios covering 4 common attack categories and a custom Hex payload signature, demonstrating multi-zone intrusion detection on pfSense (`WAN`, `DMZ`, `LAN`) with centralized Wazuh SIEM log aggregation.

## 1. Directory Structure

| File | Description |
| --- | --- |
| `README.md` | Attack and detection test guide (`IDS-01` to `IDS-05`) |
| `ids_monitoring_demo.mp4` | Screen recording demonstrating real-time attack execution and Wazuh Dashboard alerts |

## 2. Core Test Scenarios

1. IDS-01 (Port Scanning): TCP SYN port scan from Kali Linux against pfSense external WAN (`SID 1000001` on `WAN` sensor / Wazuh Rule `100100`).
2. IDS-02 (DoS / SYN Flood): High-intensity SYN flood against Web Server port 80 (`SID 1002001` on `WAN` sensor / Wazuh Rule `100101`).
3. IDS-03 (Web Attack - SQLi/XSS): SQL Injection payload `UNION SELECT` via HTTP URI against DMZ Web Server (`SID 1001001` on `DMZ` sensor / Wazuh Rule `100102`).
4. IDS-04 (Malware C2 Beacon): Simulated HTTP beacon traffic (`POST /gate.php?bot_id=`) from an internal LAN workstation to an external C2 server (`SID 1001101`, `1001102` on `LAN` sensor / Wazuh Rule `100103`).
5. IDS-05 (Custom Hex Payload): HTTP packet containing custom tracking Hex payload matching `|32 34 31 31 38 35 36|` (`SID 1000005` on `DMZ` sensor / Wazuh Rule `100104`, Level 15).

## 3. Quick Execution Commands

```bash
# --- At KALI-LINUX (192.168.42.223) ---
sudo nmap -sS -Pn -n 10.56.1.10                                      # IDS-01 (SYN Scan detection)
sudo hping3 -S -p 80 --flood 192.168.42.44                           # IDS-02 (SYN Flood detection - run ~2s then Ctrl+C)
curl -g "http://192.168.42.44/item.php?id=1+UNION+SELECT+1,2,3"      # IDS-03 (SQLi detection)
curl "http://192.168.42.44/?id=2411856"                              # IDS-05 (Custom Hex payload detection)

# --- IDS-04 Simulation (Malware C2 Beacon) ---
# Step 1: At KALI-LINUX (192.168.42.223 - acting as external C2 server)
python3 -m http.server 8080

# Step 2: At EMPLOYEE-PC on LAN (10.56.2.10 - simulated infected workstation)
curl -X POST -A "BotAgent" -d "status=alive" "http://192.168.42.223:8080/gate.php?bot_id=emp01"
```

