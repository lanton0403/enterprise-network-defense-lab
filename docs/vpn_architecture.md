# VPN Subsystem Architecture - OpenVPN Remote Access on pfSense

## 1. Objectives
Establish a secure communication channel for remote users in the External zone (`192.168.42.0/24`) connecting into the system via mutual certificate authentication.

Post-connection policies:
- Client access is restricted to:
  - Internal network (`10.56.2.0/24`).
  - Authorized internal Web services in DMZ (`10.56.1.0/24`).
- Client is strictly restricted from:
  - Accessing pfSense administration ports.
  - Accessing database servers.
  - Routing internet traffic through the VPN tunnel.
- Supports Certificate Revocation Lists (CRL) for revoking compromised client certificates.

## 2. Operation Model
- Server Location: OpenVPN server runs directly on pfSense WAN interface `em0` (Static IP `192.168.42.44`, UDP protocol, port `1194`).
- Tunnel Network: Virtual IP pool `10.56.3.0/24`.
- Pushed Routes to Client:
  - Internal subnet: `10.56.2.0/24`.
  - DMZ subnet: `10.56.1.0/24`.
  - Internal DNS server: `10.56.2.254`.
- Traffic Control: All incoming client traffic is governed by firewall rules on the OpenVPN interface tab.

## 3. Server Configuration Parameters

| Parameter | Configuration Value |
| :--- | :--- |
| Operation Mode | Remote Access (SSL/TLS - SSL Certificate Only) |
| Protocol / Port | UDPv4 / 1194 |
| Device Mode | Layer 3 Tunneling (`tun`) |
| Tunnel Network | `10.56.3.0/24` |
| Pushed Routes | `10.56.2.0/24`, `10.56.1.0/24` |
| Redirect Gateway | Disabled (Split tunneling enabled) |
| Data Ciphers | AES-256-GCM, AES-128-GCM, CHACHA20-POLY1305 |
| Digest Algorithm | SHA256 |
| ECDH Curve | `prime256v1` |
| Control Channel Protection | TLS Static Key enabled |
| Max Clients | 20 concurrent connections |
| Additional Options | Inter-client communication disabled, duplicate connections disabled, compression disabled |
| MTU Optimization | `tun-mtu 1500`, `mssfix 1400` (packet fragmentation prevention) |

## 4. Public Key Infrastructure (PKI)
Managed via pfSense Certificate Manager:

- Certificate Authority (CA): Internal CA `Enterprise-OpenVPN-CA` (RSA 2048-bit, SHA256).
- Server Certificate: Issued `openvpn-server` certificate.
- User Certificates: Individual client certificates issued (`lab-client-02`, `remote-employee01`).
- Identity Verification: Server Hostname / Common Name validation.
- Revocation: Certificate Revocation List (CRL) support.

## 5. Routing and Split Tunneling
- Internal Traffic: Only traffic destined for `10.56.2.0/24` and `10.56.1.0/24` traverses the OpenVPN tunnel.
- Internet Traffic: All other internet bound traffic bypasses the VPN and routes directly via the client physical network interface.
- Internet-over-VPN Prevention: Enforced via pfSense default firewall deny rules and absence of outbound NAT for `10.56.3.0/24`.

## 6. OpenVPN Firewall Rule Matrix

Configured under Firewall > Rules > OpenVPN, evaluated top-down:

| # | Rule ID | Action | Source | Destination | Port | Description |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | `FW-VPN-00a` | PASS | `10.56.3.0/24` | `10.56.1.10` | TCP 443 | Allow internal HTTPS access to DMZ Web Server |
| 2 | `FW-VPN-00b` | PASS | `10.56.3.0/24` | `10.56.1.10` | TCP 80 | Allow internal HTTP access to DMZ Web Server |
| 3 | `FW-VPN-01` | REJECT | `10.56.3.0/24` | `10.56.2.254` | TCP 22 | Block SSH to pfSense LAN IP |
| 4 | `FW-VPN-02` | REJECT | `10.56.3.0/24` | `10.56.2.254` | TCP 443 | Block pfSense WebGUI administration |
| 5 | `FW-VPN-03` | REJECT | `10.56.3.0/24` | `10.56.2.30` | TCP 3306 | Block direct MySQL/MariaDB database access |
| 6 | `FW-VPN-04` | PASS | `10.56.3.0/24` | `10.56.2.0/24` | ANY | Allow access to remaining Internal network resources |
| 7 | `FW-VPN-05` | BLOCK | `10.56.3.0/24` | `10.56.1.0/24` | ANY | Block all other access to DMZ zone |
| 8 | `FW-VPN-06` | BLOCK | `10.56.3.0/24` | ANY | ANY | Block remaining traffic (prevent internet egress over VPN) |

## 7. Deployment and Operation
1. Initialize PKI: Generate CA, Server Certificate, and Client Certificates.
2. Configure OpenVPN Server: Set parameters under VPN > OpenVPN > Servers.
3. Open WAN Firewall Port: Create WAN rule allowing `UDP` traffic to port `1194`.
4. Configure OpenVPN Rules: Apply firewall rules on the OpenVPN tab.
5. Export Client Profile: Use OpenVPN Client Export package to generate `.ovpn` profiles.
6. Monitoring: Real-time connection status under Status > OpenVPN, forwarding logs to Wazuh SIEM (`10.56.2.20`).

