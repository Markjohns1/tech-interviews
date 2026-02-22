# Cybersecurity Tool Inventory: SIEM, EDR, and Forensics

This guide provides a comprehensive breakdown of the essential tools used in a modern Security Operations Center (SOC) and Incident Response (DFIR) environment.

## 1. SIEM (Security Information and Event Management)
SIEMs are the "brain" of the SOC. They aggregate logs from across the network, correlate events, and generate alerts.

| Tool Name | Type | Key Features | Use Case |
| :--- | :--- | :--- | :--- |
| **Splunk** | Commercial | High performance, powerful search language (SPL), massive app ecosystem. | Enterprise SOCs, complex log correlation. |
| **Microsoft Sentinel** | Cloud-Native | Deep integration with Azure/O365, built-in AI/ML, pay-as-you-go pricing. | Cloud-only or Hybrid environments. |
| **Elastic Stack (ELK)**| Open-Core | Highly customizable, fast indexing, great for building custom dashboards. | Large data volumes, custom hunting labs. |
| **IBM QRadar** | Commercial | Strong asset profiling, automated correlation, modular architecture. | Highly regulated industries (Banking, Gov). |

## 2. EDR / XDR (Endpoint Detection and Response)
EDR tools provide deep visibility into what is happening on individual workstations and servers.

| Tool Name | Best For | Notable Capability |
| :--- | :--- | :--- |
| **CrowdStrike Falcon**| Cloud Analysis | Extremely lightweight sensor, world-class threat intelligence. |
| **SentinelOne** | AI-Driven | One-click rollback (can revert changes made by ransomware). |
| **Microsoft Defender for Endpoint** | Integration | Built into Windows, excellent visibility into OS internals. |
| **Carbon Black** | Forensics | Provides a "flight recorder" of every process and network connection. |

## 3. Network Security and Analysis
Tools for visibility into traffic moving across the wire.

| Tool | Category | Function |
| :--- | :--- | :--- |
| **Wireshark** | Packet Analysis | Inspecting individual packets to troubleshoot or find malware C2. |
| **Nmap** | Scanning | Finding open ports, identifying services, and mapping the network. |
| **Zeek (Bro)** | Network Monitor | Generates high-level logs (HTTP, DNS, SSL) from raw traffic. |
| **Suricata** | IDS/IPS | Real-time intrusion detection based on signatures and rules. |

## 4. Digital Forensics (DFIR)
Tools used to collect evidence and perform deep post-mortem analysis.

| Tool | Category | Use Case |
| :--- | :--- | :--- |
| **Autopsy** | Disk Analysis | GUI-based tool for browsing file systems and finding artifacts. |
| **Volatility** | Memory Forensics | Extracting processes, passwords, and connections from RAM dumps. |
| **FTK Imager** | Evidence Acquisition | Creating forensically sound bit-for-bit images of drives. |
| **CyberChef** | Data Utility | The "Cyber Swiss Army Knife" for decoding, hashing, and converting. |

## 5. Ethical Hacking (Pentesting)
Tools for vulnerability assessment and exploitation.

| Tool | Function |
| :--- | :--- |
| **Burp Suite** | The industry standard for web application security testing. |
| **Metasploit** | A framework for developing, testing, and executing exploit code. |
| **Hashcat** | The world's fastest password recovery/cracking tool. |
| **John the Ripper** | Versatile password cracker supporting hundreds of hash types. |

---
*Reference this guide when asked about tool familiarity during technical interviews.*
