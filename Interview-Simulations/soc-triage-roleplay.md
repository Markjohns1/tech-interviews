# SOC Analyst Tier 1 Simulation: The "Impossible" Alert

**Characters:**
- **Interviewer (Int):** Senior SOC Manager (Strict but fair).
- **Candidate (Can):** YOU (Applying for a SOC Tier 1 role).

---

### Phase 1: The Initial Alert

**Int:** "It's 2 AM. You're the only one on shift. A high-severity alert pops up: 'Massive Outbound Data Transfer' from the HR Server to an IP in a high-risk country. What is your first, immediate action?"

**Can:** "First, I won't panic. I will acknowledge the alert in the SIEM to let the system know it's being handled. Then, I'll immediately check the destination IP reputation on VirusTotal and check the volume of data transferred." 

**Interviewer's Next Move (The Drill Down):**
*   *If your answer was good:* "VirusTotal says 0/70 detections. It's a clean IP, but the data transfer is 50GB. Now what?"
*   *If your answer was bad:* "The SIEM is lagging. You can't see the IP. What else can you look at?"

**Can (Winning Response):** "If the IP is clean but the volume is suspicious, I will check the 'User-Agent' in the logs. If it's `powershell.exe` or `curl`, that's a red flag. I'll also lookup who the owner of the HR server is and check if there are any scheduled backups or data migrations happening tonight."

---

### Phase 2: The Escalation Decision

**Int:** "You've confirmed it's not a backup. It's a rogue process named `win_update.exe` sending the data. You have 10 minutes before the transfer finishes. Do you isolate the server now, or call your manager first?"

**Can:** "According to the Standard Operating Procedure (SOP), if I have high confidence of data exfiltration, I will isolate the host via the EDR immediately to stop the bleeding. *Then* I will call my manager and document the action. Stopping the threat comes before the phone call."

**Interviewer's Next Move (The "Why"):**
*   "Why not call first? You might break a critical business process by isolating that server."

**Can (The Defense):** "I understand the business impact, but the impact of 50GB of sensitive HR data (PII) being leaked is far greater. I am following the 'Containment' phase of the IR lifecycle. I will document exactly when and why I isolated it so we can defend the decision during the Lessons Learned phase."

---

### Phase 3: The Technical Trap

**Int:** "Okay, the server is isolated. You look at the logs and see the attacker used a 'Pass-the-Hash' attack. Can you explain to me, simply, what that is?"

**Can:** "Certainly. Pass-the-Hash is when an attacker steals a hashed credential from a system's memory and uses it to authenticate to another system without ever needing the clear-text password. It's like finding someone's keycard on the floor and using it to open doors instead of trying to guess their PIN."

---

### Key Takeaways for this Simulation:
- **Prioritize Containment:** Don't be afraid to act if the evidence is clear.
- **Know your Lifecycle:** Reference PICERL whenever possible.
- **Simplicity Wins:** Explaining complex concepts like PtH with an analogy shows you truly understand it.
