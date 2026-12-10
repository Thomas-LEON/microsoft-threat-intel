# 🔷 Microsoft Security — Weekly Threat Intel Briefing
**Report Date:** 2026-12-10
**Coverage Period:** 2026-12-03 → 2026-12-10

**Weekly Threat Score:** 93/100
*(Auditable Metrics - Threat Capability: 9/10 | Event Frequency: 10/10 | Business Impact: 9/10)*

---

## Incident Title: Critical ASP.NET "NemesIIS" Vulnerability (CVE-2026-142748) Under Widespread Exploitation — December 08, 2026

**Incident Metadata:**
- **Primary Category:** CVE
- **Timeline:** Event: December 08, 2026 | Disclosed: December 08, 2026
- **Impacted Products:** ASP.NET Framework, Internet Information Services (IIS)
- **Impacted Country:** Global
- **List of Companies Impacted:** Over 2,200 hosts identified globally

The "NemesIIS" vulnerability (CVE-2026-142748) is a critical remote code execution (RCE) flaw in the ASP.NET framework that allows unauthenticated attackers to execute arbitrary code on IIS servers. Exploitation began within hours of the December Patch Tuesday disclosure, with threat actors actively scanning and compromising thousands of servers.

**Overview**
Discovered by researcher Adam Kues, NemesIIS (CVSS 9.8) affects classic ASP.NET applications running on Windows IIS servers. The vulnerability allows an attacker to bypass authentication and execute code via a single, specially crafted HTTP request. Security telemetry indicates that threat actors are currently using automated tools to scan the internet for vulnerable endpoints, with over 2,200 hosts already confirmed as compromised.

**Technical Details**
- **Unauthenticated RCE:** The flaw resides in the request processing pipeline of the ASP.NET framework, where improper validation allows an attacker to inject malicious payloads that the server executes with the privileges of the IIS application pool.
- **Rapid Weaponization:** Because the vulnerability requires no user interaction and targets a ubiquitous web server component, exploit scripts were developed and deployed by threat actors within 24 hours of the official Microsoft patch release.

**Impact and Consequences**
- **Systemic Compromise:** Successful exploitation grants the attacker full control over the web server, enabling data exfiltration, lateral movement into the internal network, and the deployment of persistent backdoors.
- **Operational Disruption:** Organizations are forced into emergency patching cycles, causing potential downtime and resource strain on security operations teams.

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment:** Immediately audit all internet-facing IIS servers and verify the application of the December 2026 security updates.
- **II. Identity & Access Management:** Restrict the service account privileges of the IIS Application Pool to the absolute minimum required (Principle of Least Privilege).
- **III. Infrastructure Intelligence:** Deploy WAF rules to inspect and block suspicious HTTP requests targeting the ASP.NET request pipeline.
- **IV. Operational Resilience:** Isolate legacy ASP.NET applications in segmented VLANs to prevent lateral movement if a server is compromised.
- **V. Simulation & Testing:** Conduct immediate vulnerability scanning to identify unpatched IIS instances across the enterprise.

**Conclusion**
NemesIIS demonstrates the extreme velocity of modern exploitation, where critical vulnerabilities are weaponized almost immediately upon disclosure. Rapid patch deployment is the only effective defense against such high-severity, low-complexity RCE flaws.

**Further Reading**
[1. https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html]
[2. https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/]

---

## Incident Title: Microsoft Exchange Server Zero-Day (CVE-2026-145693) Under Active Attack — December 06, 2026

**Incident Metadata:**
- **Primary Category:** EXCHANGE
- **Timeline:** Event: December 06, 2026 | Disclosed: December 06, 2026
- **Impacted Products:** Microsoft Exchange Server Subscription Edition (SE)
- **Impacted Country:** Global
- **List of Companies Impacted:** Unknown

Microsoft has confirmed active exploitation of a critical zero-day vulnerability in on-premises Microsoft Exchange Server. The flaw allows attackers to hijack Outlook Web Access (OWA) sessions, posing a significant risk to organizational email security.

**Overview**
Tracked as CVE-2026-145693 (CVSS 9.3), this spoofing/RCE vulnerability affects the OWA interface. Attackers are sending specially crafted emails that, when opened by a user, execute malicious JavaScript within the victim's webmail session. This allows the attacker to read, send, or manipulate email communications without the user's knowledge.

**Technical Details**
- **Session Hijacking:** The vulnerability exploits the way OWA handles specific email content, leading to a cross-site scripting (XSS) or session-hijacking scenario that bypasses standard security controls.
- **Zero-Day Status:** At the time of reporting, no official patch was available, forcing organizations to rely on mitigation strategies to protect their mail infrastructure.

**Impact and Consequences**
- **Business Email Compromise (BEC):** The ability to read and send emails from a compromised account provides attackers with the perfect vector for financial fraud and internal phishing.
- **Espionage:** The vulnerability is highly attractive to state-sponsored actors looking to gain persistent access to sensitive corporate or government communications.

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment:** Disable OWA for external access if possible, or restrict access to known, trusted IP ranges via VPN/Conditional Access.
- **II. Identity & Access Management:** Enforce strict Multi-Factor Authentication (MFA) for all Exchange users to limit the impact of session hijacking.
- **III. Infrastructure Intelligence:** Monitor Exchange logs for anomalous OWA login patterns or suspicious script execution within email headers.
- **IV. Operational Resilience:** Prepare for an emergency patch deployment as soon as Microsoft releases the fix.
- **V. Simulation & Testing:** Conduct phishing awareness training specifically highlighting the risks of interacting with suspicious emails in OWA.

**Conclusion**
The exploitation of Exchange zero-days remains a top-tier threat to enterprise security. Organizations must prioritize the hardening of their on-premises mail infrastructure and move toward cloud-native solutions where security patching is managed by the provider.

**Further Reading**
[1. https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/]
[2. https://www.infosecurity-magazine.com/news/microsoft-exchange-server/]

---

## Incident Title: ClickFix Campaign Abuses AI Coding Agents to Steal Data — December 08, 2026

**Incident Metadata:**
- **Primary Category:** COPILOT
- **Timeline:** Event: December 08, 2026 | Disclosed: December 08, 2026
- **Impacted Products:** Windows, AI Coding Agents, PowerShell
- **Impacted Country:** Global
- **List of Companies Impacted:** Unknown

Microsoft Threat Intelligence has identified a sophisticated "ClickFix" campaign that leverages fake CAPTCHAs and legitimate AI coding agents to trick users into executing malicious PowerShell commands, leading to data theft.

**Overview**
The campaign targets cryptocurrency users by presenting a fake CAPTCHA that instructs the user to copy and paste a command into the Windows Run dialog. This command triggers the download of a malicious installer that deploys a browser extension and abuses an AI coding agent to exfiltrate sensitive data from the user's machine.

**Technical Details**
- **Social Engineering:** The use of a "fake CAPTCHA" is a clever social engineering tactic that exploits the user's desire to "fix" a perceived technical error.
- **Living-off-the-Land (LotL):** The attack uses native Windows utilities like PowerShell to download and execute the malicious payload, bypassing traditional signature-based antivirus detection.

**Impact and Consequences**
- **Credential Theft:** The malicious browser extension is designed to steal session tokens and cryptocurrency wallet keys.
- **AI Agent Abuse:** By manipulating the AI coding agent, attackers can automate the exfiltration process, making the stolen data more structured and easier to monetize.

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment:** Implement strict AppLocker or Windows Defender Application Control (WDAC) policies to prevent unauthorized PowerShell execution.
- **II. Identity & Access Management:** Restrict the ability of users to install browser extensions via Group Policy or Intune.
- **III. Infrastructure Intelligence:** Monitor for suspicious PowerShell command-line arguments, particularly those involving `Invoke-WebRequest` or `IEX`.
- **IV. Operational Resilience:** Educate users on the dangers of pasting commands from untrusted websites into system dialogs.
- **V. Simulation & Testing:** Perform red-team exercises simulating "ClickFix" style social engineering to test user awareness and endpoint detection capabilities.

**Conclusion**
This incident highlights the evolving threat landscape where attackers combine traditional social engineering with modern AI tools to bypass security controls. User awareness remains the primary defense against these "human-in-the-loop" attacks.

**Further Reading**
[1. https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/]
[2. https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html]