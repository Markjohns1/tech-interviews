# SOC Analyst Interview Scenarios: Triage and Investigation

In a SOC interview, you will often be given a hypothetical alert and asked how you would investigate it. Here are three common scenarios with structured investigation steps.

## Scenario 1: Multiple Failed SSH Logins (Brute Force)

**Alert:** "Multiple failed SSH login attempts from an external IP (203.0.113.5) to a production web server."

**Investigation Steps:**
1.  **Check IP Reputation:** Use tools like VirusTotal, AbuseIPDB, or Cisco Talos to see if the IP is known for malicious activity.
2.  **Verify Success:** Check logs for a successful login from the same IP (Event ID 4624 in Windows or "Accepted password" in Linux /var/log/auth.log). If a success followed many failures, it's a high-priority incident.
3.  **Check Targeted Account:** Is it a common service account (e.g., 'root', 'admin') or a specific user?
4.  **Analyze Timing:** Are the attempts at a fixed interval (bot) or varying (human)?
5.  **Scope the Attack:** Check if this IP is hitting other servers in the environment.

**Recommendation:** Block the IP at the firewall and force a password reset for any targeted user accounts.

## Scenario 2: Suspicious PowerShell Execution (Living off the Land)

**Alert:** "PowerShell executed with an encoded command on a workstation."

**Investigation Steps:**
1.  **Decode the Command:** Use CyberChef to decode the Base64 string. Look for keywords like `DownloadString`, `WebClient`, or `IEX (Invoke-Expression)`.
2.  **Check Parent Process:** What started PowerShell? (e.g., `explorer.exe` is normal-ish, `excel.exe` or `winword.exe` is a major red flag indicating a macro-based malware).
3.  **Check Network Connections:** Did the PowerShell process make any external connections? (Check Sysmon Event ID 3).
4.  **Examine File System:** Did it drop any files in `\AppData\Local\` or `\Temp\`?

**Recommendation:** Isolate the workstation from the network immediately and capture a memory dump for forensic analysis.

## Scenario 3: Anomalous Port 445 (SMB) Traffic

**Alert:** "Internal host A is scanning multiple other internal hosts on port 445."

**Investigation Steps:**
1.  **Verify Host Function:** Is Host A a domain controller or a file server? If not, scanning 445 is highly suspicious (Lateral Movement).
2.  **Check for Known Exploits:** Look for traffic patterns matching EternalBlue (MS17-010).
3.  **Check Recent Alerts:** Has this host triggered any recent AV or EDR alerts?
4.  **User Context:** Is anyone logged into Host A? If so, who?

**Recommendation:** Isolate the scanning host and check for signs of a worm or ransomware.

## Triage Pro-Tip: The "Golden Questions"
Whenever you present an investigation in an interview, mention these:
- What is the impact?
- What is the scope?
- How did this move from 'Indicator' to 'Incident'?
- What can we do to prevent this in the future?
