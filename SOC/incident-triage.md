# Incident Triage and Analysis for SOC Analysts

Incident triage is the process of reviewing security alerts to determine if they are legitimate threats (True Positives) or False Positives.

## Core Concepts

### 1. Alert Classification
- **True Positive (TP):** An alert that correctly identifies a malicious activity.
- **False Positive (FP):** An alert that incorrectly flags benign activity as malicious.
- **True Negative (TN):** A situation where the system correctly identifies benign activity as not malicious (not usually seen as alerts).
- **False Negative (FN):** A malicious activity that the system fails to detect.

### 2. Triage Steps
1. **Verification:** Check the source of the alert. Is the IP known good? Is the user standard?
2. **Context Gathering:** Look for related logs. What happened 5 minutes before and after?
3. **Internal Correlation:** Check if other systems (EDR, Firewall, Proxy) saw similar traffic.
4. **Scoping:** How many systems are affected?

## Common Log Sources
- **Windows Event Logs:** Security (Logon/Logoff), System, Application.
- **Syslog:** Linux systems, network devices.
- **Web Server Logs:** Apache (access.log/error.log), Nginx, IIS.
- **Network Traffic:** PCAPs (Wireshark), NetFlow.

## Analysis Checklist
- [ ] Source IP reputation (VirusTotal, Cisco Talos, Joe Sandbox).
- [ ] File hash analysis (MD5/SHA256).
- [ ] User behavior patterns.
- [ ] Known system vulnerabilities (CVEs).

## Tools
- **SIEM:** Splunk, ELK Stack, Microsoft Sentinel.
- **EDR:** CrowdStrike, SentinelOne, Carbon Black.
- **Network:** Wireshark, Zeek, Suricata.
