# Common Technical Interview Scenarios: DFIR and Malware

When interviewing for DFIR or Threat Hunter roles, you are often tested on your ability to walk through a complex investigation of compromised systems.

## Scenario 1: The Lateral Movement Challenge

**Prompt:** "A low-privileged user account was compromised on a workstation. Two hours later, a Domain Admin logged into a server. How do you track if the attacker moved from the workstation to the server?"

**Investigation Process:**
1.  **Source Host Analysis (Workstation):** 
    *   Check for Event ID 4648 (Logon with explicit credentials).
    *   Look for `psexec`, `wmiexec`, or PowerShell remoting commands in the command line logs (Event ID 4688).
2.  **Target Host Analysis (Server):** 
    *   Check Event ID 4624 (Logon). Look for Logon Type 3 (Network) or Type 10 (Remote Interactive/RDP).
    *   Compare the Source IP in the logon event to the IP of the compromised workstation.
3.  **Credential Dumping Check:**
    *   Look for access to `lsass.exe` (Sysmon ID 10) on the workstation. If MimiKatz was run, that's how they got the DA credentials.

**Key Answer:** Focus on the correlation of timestamps and source/destination IP addresses.

## Scenario 2: Memory Forensics (Volatility)

**Prompt:** "You have a memory dump of a suspected compromised machine. What are the first three things you check using Volatility?"

**Structured Response:**
1.  **Process List (`pstree` or `pslist`):** Look for unusual parent-child relationships (e.g., `cmd.exe` spawned by `outlook.exe`) or misspelled process names (e.g., `svch0st.exe`).
2.  **Network Connections (`netscan`):** Identify any active connections to suspicious external IPs or listening ports that shouldn't be there.
3.  **Code Injection (`malfind` or `hollowfind`):** Look for injected code or process hollowing, where malicious code is running inside a legitimate process like `explorer.exe`.

## Scenario 3: Investigating Web Server Compromise

**Prompt:** "A Linux web server is showing signs of a web shell. How do you find it?"

**Step-by-Step Walkthrough:**
1.  **Access Log Analysis:** Search for HTTP 200 responses to unusual `.php`, `.jsp`, or `.asp` files that aren't part of the site architecture.
2.  **Search for Keywords:** Use `grep` to look for dangerous PHP functions like `eval()`, `exec()`, `system()`, or `base64_decode()` in the `/var/www/html` directory.
    *   Command: `grep -rnE "eval|system|passthru" /var/www/html`
3.  **Check Process Tree:** Look for the web server user (e.g., `www-data` or `apache`) running system commands like `whoami`, `ifconfig`, or `id`.
4.  **Modified Files:** Use the `find` command to look for files modified in the last 24 hours.
    *   Command: `find /var/www/html -mtime -1`

## Forensic Mindset: The "Order of Volatility"
In any forensics discussion, mention the importance of collecting data starting with the most volatile:
1.  **RAM (Memory)**
2.  **Network Connections / ARP Cache**
3.  **Process Information**
4.  **Temp Files / Paging Files**
5.  **Disk (Stable storage)**
