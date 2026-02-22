# Technical Interview Questions and Scenarios

Practice these common questions to prepare for cybersecurity roles.

## General Technical Questions
1. **Explain the OSI Model:** Know all 7 layers and which devices/protocols operate at each.
2. **What is the Difference Between TCP and UDP?** Focus on reliability, handshakes, and use cases.
3. **What is a 3-way Handshake?** SYN -> SYN-ACK -> ACK.
4. **How Does DNS Work?** Recursive vs Iterative queries.
5. **What is the Difference Between Symmetric and Asymmetric Encryption?** Speed vs key management.

## SOC Analyst Specific
1. **What is a SIEM?** Explain its role in log aggregation and correlation.
2. **How do you handle a False Positive?** Explain tuning the alert and documenting why it was benign.
3. **Describe how you would investigate a suspicious login from an unfamiliar IP.** (Triage steps).
4. **What is Port 445? 3389? 80/443?** (SMB, RDP, HTTP/HTTPS).

## DFIR / Threat Hunting Specific
1. **What is the life cycle of an incident?** (PICERL).
2. **What is the "Chain of Custody"?** Why is it critical for forensics?
3. **What are the "Indicators of Compromise" (IoCs)?** Give examples (IPs, hashes, domains).
4. **Explain what happens when a file is deleted in Windows.** (MFT, unallocated space).

## Scenario: The Suspicious PDF
*Question:* A user reports they received an email with a PDF titled "Invoice.pdf". They opened it, and now their computer is slow. What do you do?

*Expected Response Steps:*
1. **Isolate:** Disconnect the machine from the network.
2. **Analyze File:** Get the hash of the PDF; check VirusTotal.
3. **Check Processes:** Look for unusual child processes from Acrobat (e.g., cmd.exe or powershell.exe).
4. **Check Network:** Look for DNS queries or IP connections to unknown domains.
5. **Memory Capture:** Take a memory dump of the suspicious processes.

## Behavioral Tips
- **Be Honest:** If you don't know an answer, explain how you would find it.
- **Show Your Process:** Interviewers care more about *how* you think than just the final answer.
- **Stay Calm:** Technical interviews are often "stress tests".
