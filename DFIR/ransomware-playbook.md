# Incident Response Playbook: Ransomware Outbreak

This playbook provides a structured response for a suspected ransomware incident.

## 1. Identification Phase
- **Signals:** Multiple users reporting "access denied" errors, files with unusual extensions (e.g., .locked, .crypt), or high disk activity/CPU usage.
- **Initial Verification:** Confirm the presence of a ransom note. Identify the encrypted file extensions.
- **Identify the Patient Zero:** Check EDR logs for the earliest instance of encryption or suspicious process execution.

## 2. Containment Phase
- **Short-term Isolation:** Disconnect the affected host(s) from the network (physically or via EDR isolation feature).
- **Disable Service Accounts:** If the ransomware is spreading via a specific account, disable it immediately.
- **Block External C2:** Identify the Command and Control (C2) IP/domain and block it at the perimeter firewall.
- **Snapshot Infrastructure:** If on virtual machines, take snapshots before taking any further action.

## 3. Eradication Phase
- **Malware Removal:** Scan and clean the affected systems using updated AV/EDR.
- **Root Cause Analysis:** Determine how the ransomware entered (e.g., Phishing, RDP brute force, Vulnerable Web App).
- **Patching:** Apply security patches to the vulnerability that allowed entry.

## 4. Recovery Phase
- **Restore from Backups:** Validate that backups are clean and untainted before restoration.
- **Password Reset:** Force a domain-wide password reset if credentials were compromised.
- **Monitor Behavior:** Closely monitor systems for several days for any signs of reinfection.

## 5. Lessons Learned
- **Incident Summary:** Document the timeline and impact.
- **Gap Analysis:** What did we miss? Was there a delay in detection?
- **Action Plan:** Update detection rules, improve backup frequency, or conduct user awareness training.

## Key Forensic Evidence to Collect
1.  **Memory Dumps:** To find encryption keys and running malicious processes.
2.  **MFT (Master File Table):** To see full file activity and deletion timings.
3.  **Event Logs:** Specifically 4688 (Process Creation) and 1102 (Log Cleared).
4.  **Registry Hives:** To check for persistence mechanisms.
