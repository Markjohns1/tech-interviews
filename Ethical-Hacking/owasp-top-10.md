# Ethical Hacking and Penetration Testing Methodology

Ethical hacking involves authorized attempts to gain unauthorized access to a computer system, application, or data.

## OWASP Top 10 (2021)
1. **Broken Access Control:** Users can access data outside their permissions.
2. **Cryptographic Failures:** Sensitive data is exposed due to poor encryption.
3. **Injection:** SQL, NoSQL, or Command injection vulnerabilities.
4. **Insecure Design:** Flaws in how the application was architecture.
5. **Security Misconfiguration:** Default settings or poorly configured permissions.
6. **Vulnerable and Outdated Components:** Using old libraries or frameworks.
7. **Identification and Authentication Failures:** Poor password policies or session management.
8. **Software and Data Integrity Failures:** Insecure updates or CI/CD pipelines.
9. **Security Logging and Monitoring Failures:** Lack of visibility into attacks.
10. **Server-Side Request Forgery (SSRF):** Forcing the server to make requests to internal/external systems.

## Pentesting Phases
1. **Reconnaissance:** Gathering information (passive and active).
2. **Scanning:** Identifying open ports and services (Nmap).
3. **Exploitation:** Gaining access using vulnerabilities (Metasploit).
4. **Post-Exploitation:** Maintaining access and pivoting.
5. **Reporting:** Documenting findings and remediation steps.

## Essential Tool Cheat Sheet
- **Nmap:** Network discovery and service enumeration.
- **Burp Suite:** Web application testing and proxying.
- **Metasploit Framework:** Exploit development and execution.
- **John the Ripper / Hashcat:** Password cracking.
- **Hydra:** Brute-force network logins.
