# Network Security Fundamentals

A strong understanding of networking is the foundation of cybersecurity.

## OSI Model Deep Dive

| Layer | Name | Data Unit | Protocols/Devices |
| :--- | :--- | :--- | :--- |
| 7 | Application | Data | HTTP, DNS, FTP, SMTP |
| 6 | Presentation | Data | SSL, TLS, JPEG |
| 5 | Session | Data | NetBIOS, RPC |
| 4 | Transport | Segments | TCP, UDP |
| 3 | Network | Packets | IP, ICMP, Routers |
| 2 | Data Link | Frames | Ethernet, MAC, Switches |
| 1 | Physical | Bits | Cables, Hubs |

## Key Concepts

### 1. Firewall Types
- **Packet Filtering:** Compares headers (IP, Port) against a rule set.
- **Stateful Inspection:** Tracks the state of active connections.
- **Next-Generation (NGFW):** Deep Packet Inspection (DPI) and application-level awareness.

### 2. Common Ports to Know
- **21:** FTP
- **22:** SSH
- **23:** Telnet
- **25:** SMTP
- **53:** DNS
- **80:** HTTP
- **110:** POP3
- **443:** HTTPS
- **445:** SMB
- **3389:** RDP

### 3. Traffic Analysis
- **Wireshark:** Used to capture and inspect network packets.
- **nmap:** Used for port scanning and OS fingerprinting.
- **IDS/IPS:** Intrusion Detection/Prevention Systems (e.g., Snort, Suricata).

## Defense in Depth
The strategy of using multiple layers of security to protect data. If one layer fails, another is in place to thwart the attack.
- Endpoint Protection (EDR)
- Network Monitoring (IDS)
- Access Control (MFA)
- Encryption (TLS)
