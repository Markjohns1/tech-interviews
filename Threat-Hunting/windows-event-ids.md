# Threat Hunting: Windows Event ID Reference

For a threat hunter, knowing Windows Event IDs is essential for building queries in a SIEM (Splunk, ELK, etc.). Use this table as a quick reference for building hunting hypotheses.

## Authentication and Account Management

| Event ID | Description | Hunting Context |
| :--- | :--- | :--- |
| **4624** | Successful Logon | Look for logins at unusual times or from unusual IPs. |
| **4625** | Failed Logon | High volume indicates brute force or password spraying. |
| **4648** | Logon using explicit credentials | Use of `runas`. Potential lateral movement. |
| **4720** | A user account was created | Unauthorized account creation by an attacker. |
| **4728** | Member added to a security group | Look for additions to "Domain Admins". |

## Process Execution

| Event ID | Description | Hunting Context |
| :--- | :--- | :--- |
| **4688** | A new process has been created | Requires "Audit Process Creation". Check command lines for `whoami`, `net user`, `powershell`. |
| **4698** | A scheduled task was created | Common persistence mechanism. Check for unusual task names. |
| **1 (Sysmon)**| Process creation | Provides hashes and parent process info. Superior to 4688. |

## Network and File System

| Event ID | Description | Hunting Context |
| :--- | :--- | :--- |
| **4663** | An attempt was made to access an object | Accessing sensitive files (e.g., `ntds.dit`). |
| **5140** | A network share object was accessed | Hunting for lateral movement via SMB shares. |
| **3 (Sysmon)**| Network connection detected | Maps processes to outbound IPs. Look for traffic to known C2 IPs. |
| **11 (Sysmon)**| File created | Hunting for malware drops in `\Temp\` or `\Downloads\`. |

## Defense Evasion

| Event ID | Description | Hunting Context |
| :--- | :--- | :--- |
| **1102** | The audit log was cleared | A massive red flag. Attackers clear logs to hide tracks. |
| **4719** | System audit policy was changed | Attacker disabling logging for specific activities. |
| **7 (Sysmon)** | Image loaded | Check for DLL hijacking or unusual DLLs loaded into `lsass.exe`. |

## How to use this for Hunting
1.  **Select a Tactic:** e.g., Persistence.
2.  **Pick a Technique:** e.g., Scheduled Task.
3.  **Cross-reference Event IDs:** Search for Event ID 4698.
4.  **Baseline:** Filter out known-good tasks (e.g., Adobe updates, Windows Defender).
5.  **Investigate Outliers:** Look at the remaining tasks for suspicious script names or URLs.
