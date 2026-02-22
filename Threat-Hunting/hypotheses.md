# Threat Hunting Hypotheses and Methodology

Threat hunting is the proactive search for cyber threats that are lurking undetected in a network.

## Hunting Models
1. **Hypothesis-Driven Hunting:** Starting with a theory (e.g., "The attacker is using rare ports for C2") and searching logs to prove/disprove it.
2. **Intel-Driven Hunting:** Using IoCs (IPs, hashes) from threat intelligence feeds to search historical data.
3. **Analytics-Driven Hunting:** Using machine learning or anomaly detection to find outliers in behavior.

## Common Hunting Hypotheses

### 1. Persistence via Registry Run Keys
*Hypothesis:* Attackers have modified the `Run` or `RunOnce` registry keys to ensure their malware starts after a reboot.
*Query Target:* Windows Event Log 4657 (Registry value modified) or EDR registry telemetry.

### 2. Living off the Land (LotL)
*Hypothesis:* Attackers are using native tools like PowerShell, WMI, or Certutil to download or execute malicious code.
*Query Target:* Process creation logs (Event ID 4688) with Command Line auditing enabled. Look for `powershell.exe` with `-EncodedCommand` or `certutil.exe` with `-urlcache`.

### 3. DNS Tunneling
*Hypothesis:* Attackers are exfiltrating data or receiving commands via highly frequent, unusual DNS Type TXT or NULL queries.
*Query Target:* DNS logs. Look for unusually long subdomains or high volume of queries to a single external domain.

## The MITRE ATT&CK Framework
The ATT&CK framework provides a common language for describing attacker tactics (the "why") and techniques (the "how").
*   **Tactics:** Persistence, Privilege Escalation, Defense Evasion, Exfiltration.
*   **Techniques:** Scheduled Task (T1053.005), Process Injection (T1055).

## Sigma Rules
Sigma is a generic signature format for SIEM systems. It allows you to write a detection once and use it in Splunk, ELK, or Sentinel.
- Use Sigma to share hunting logic across the community.
