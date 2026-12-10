# 🔷 Microsoft Security — Weekly Threat Intel Briefing
**Report Date:** 2026-12-10
**Coverage Period:** 2026-12-03 → 2026-12-10

**Weekly Threat Score:** 89/100
*(Auditable Metrics - Threat Capability: 9/10 | Event Frequency: 9/10 | Business Impact: 9/10)*

## Incident Title: Active Exploitation of Microsoft Exchange Server Zero-Day (CVE-2026-145693) — Early December 2026

**Incident Metadata:**
- **Primary Category:** EXCHANGE
- **Timeline:** Event: Early December 2026 | Disclosed: December 07, 2026
- **Impacted Products:** Microsoft Exchange Server (On-Premises, Subscription Edition / SE), Outlook Web Access (OWA)
- **Impacted Country:** Global
- **List of Companies Impacted:** On-premises Microsoft Exchange enterprise deployment targets worldwide

Microsoft has disclosed active, zero-day exploitation targeting Outlook Web Access (OWA) on on-premises Microsoft Exchange Servers under CVE-2026-145693 on December 07, 2026.¹

**Overview**
Threat actors are actively weaponizing a previously unknown vulnerability in on-premises Microsoft Exchange Server instances, including Exchange Server Subscription Edition (SE). Disclosed by Microsoft and added to the U.S. Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities (KEV) catalog, this flaw allows unauthenticated remote attackers to execute arbitrary JavaScript within the webmail sessions of victim users.¹ ² Driven by malicious emails opened via Outlook Web Access (OWA), attackers can hijack victim sessions, exfiltrate sensitive messages, and send unauthorized communications from targeted enterprise mailboxes without requiring direct credential theft.² ³

**Technical Details**
- **OWA Input Sanitization Flaw:** CVE-2026-145693 (CVSS 9.3) is an cross-site scripting (XSS) and session spoofing flaw located within the body rendering and sanitization engine of Outlook Web Access (OWA).¹
- **Session Hijacking Vector:** When a user opens a specially crafted HTML email in OWA, the malicious payload bypasses OWA's content filters and executes within the context of the user's active session web application context.³
- **Automated Mailbox Exploitation:** The injected client-side script retrieves the victim's session tokens and anti-forgery headers (such as `msExchEcpCanary`), enabling background REST/EWS API calls to read, steal, or distribute messages autonomously without alerting the user.³

**Impact and Consequences**
- **Session Compromise & Mailbox Exposure:** Complete unauthorized takeover of active webmail sessions, granting attackers read/write access to emails, calendars, and enterprise address books.³
- **On-Premises Infrastructure Risk:** Highly critical for government, defense, and strictly regulated industries remaining on-premises with Exchange Server SE or legacy configurations.¹
- **Immediate Exploitation in the Wild:** CISA's KEV addition confirms active threat actor exploitation prior to the availability of an official security update.²

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment (Prevention):** Enforce strict administrative policy limiting access to Outlook Web Access (OWA) to trusted IP ranges or corporate VPNs.
- **II. Identity & Access Management (Containment):** Mandatory multi-factor authentication (MFA) enforcement and session cookie binding for all Exchange web applications.
- **III. Infrastructure Intelligence (Detection):** Audit Exchange Server IIS W3C logs for anomalous HTTP requests to OWA resources containing embedded script tags or atypical user-agent behaviors.
- **IV. Operational Resilience:** Prepare emergency patch deployment procedures as soon as Microsoft releases the out-of-band security patch for Exchange Server.
- **V. Simulation & Testing:** Conduct web application scanning and simulated spear-phishing reviews against on-premises OWA endpoints.

**Conclusion**
CVE-2026-145693 highlights the persistent vulnerability surface presented by on-premises webmail endpoints. Until formal patches are applied, robust network access control and strict session monitoring remain vital to preventing unauthorized session hijacking.

**Further Reading**
- [Microsoft Exchange Security Advisory & CISA KEV Guidance](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)

**Footnotes**
¹ https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html
² https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html
³ https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day

---

## Incident Title: Critical ASP.NET "NemesIIS" Flaw (CVE-2026-142748) Widely Exploited Hours After Disclosure — December 08, 2026

**Incident Metadata:**
- **Primary Category:** WINDOWS SERVER
- **Timeline:** Event: December 08, 2026 | Disclosed: December 08, 2026
- **Impacted Products:** Microsoft Internet Information Services (IIS), ASP.NET Framework (.NET Framework classic)
- **Impacted Country:** Global
- **List of Companies Impacted:** Global enterprise IIS deployments hosting classic ASP.NET applications

Threat actors initiated automated, mass exploitation of a critical unauthenticated Remote Code Execution (RCE) flaw dubbed "NemesIIS" in Microsoft ASP.NET on IIS web servers on December 08, 2026.¹

**Overview**
On December 08, 2026, Microsoft patched CVE-2026-142748 (CVSS 9.8), a critical vulnerability in classic ASP.NET running on Internet Information Services (IIS). Within hours of public disclosure and technical write-up releases, global honeypots and security operations centers observed aggressive, automated internet-wide scanning and exploitation attempts.¹ ² Dubbed "NemesIIS," the flaw enables unauthenticated attackers to execute arbitrary system-level code on targeted IIS servers using a single, specially crafted HTTP request.¹ ³

**Technical Details**
- **Unauthenticated Single-Request RCE:** CVE-2026-142748 stems from insecure deserialization and parameter parsing within legacy ASP.NET request handlers integrated into IIS web server workers.²
- **Zero-Interaction Trigger:** An attacker submits a custom HTTP payload containing malicious serialized state objects to an IIS server with ASP.NET enabled. The server processes the request prior to authentication checks.³
- **SYSTEM-Level Privilege:** Exploitation grants execution within the context of the IIS worker process (`w3wp.exe`), which often operates under elevated service accounts or `NT AUTHORITY\SYSTEM` depending on application pool configuration.²

**Impact and Consequences**
- **Widespread Perimeter Compromise:** Affects thousands of public-facing enterprise application portals, including Remote Desktop Web Access (RD Web Access), Exchange OWA instances, and proprietary business applications.¹
- **Fastest Time-to-Exploit On Record:** Mass exploitation occurred in under 24 hours from patch release, leaving organizations with a microscopic remediation window.²
- **Full Server & Domain Takeover:** Remote command execution opens direct pathways for lateral movement, domain controller targeting, and enterprise-wide credential dumping.³

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment (Prevention):** Emergency patching of the December 2026 Security Update across all Windows Server IIS host pools immediately.
- **II. Identity & Access Management (Containment):** Restrict Application Pool identities (`w3wp.exe`) in IIS to minimum privileges using Virtual Accounts or Managed Service Accounts (gMSA).
- **III. Infrastructure Intelligence (Detection):** Deploy Web Application Firewall (WAF) signature rules detecting anomalous serialized parameters in HTTP POST payloads targeting ASP.NET handlers.
- **IV. Operational Resilience:** Disconnect non-essential external-facing IIS endpoints or isolate them behind strict network reverse proxies with inspection capabilities.
- **V. Simulation & Testing:** Perform immediate vulnerability scans using CVE-2026-142748 detection signatures across all corporate external subnet ranges.

**Conclusion**
NemesIIS illustrates the extreme speed at which modern threat actors weaponize critical deserialization bugs in legacy enterprise frameworks. Rapid patching and strict network perimeter controls are critical for IIS defense.

**Further Reading**
- [CyberScoop: NemesIIS Flaw Triggers Internet-Wide Exploitation](https://cyberscoop.com/nemesiis-cve-2026-142748-microsoft-aspnet-vulnerability-exploited/)

**Footnotes**
¹ https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html
² https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/
³ https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/

---

## Incident Title: "IIS2Bleed" Flaw (CVE-2026-145705) Exposes ASP.NET Application Cryptographic Keys via HTTP.sys — December 08, 2026

**Incident Metadata:**
- **Primary Category:** WINDOWS SERVER
- **Timeline:** Event: Early December 2026 | Disclosed: December 08, 2026
- **Impacted Products:** Microsoft Windows HTTP.sys driver, Microsoft IIS, ASP.NET Framework
- **Impacted Country:** Global
- **List of Companies Impacted:** Web applications and corporate portals built on IIS and ASP.NET

Security researchers revealed "IIS2Bleed" (CVE-2026-145705), a memory leak vulnerability in Microsoft's HTTP.sys kernel driver that exposes ASP.NET cryptographic keys to remote attackers, disclosed on December 08, 2026.¹

**Overview**
Disclosed alongside the December 2026 security updates, CVE-2026-145705 (dubbed "IIS2Bleed") is a severe vulnerability in `HTTP.sys`, the core Windows kernel driver that handles HTTP requests for IIS web servers.¹ Security researchers at HWG Sababa and Equixly demonstrated that an unauthenticated remote attacker can force `HTTP.sys` to leak uninitialized kernel/process memory back over the network.² This leaked memory contains sensitive runtime data, including ASP.NET MachineKeys and session state tokens, enabling full remote code execution under common configurations.1 ²

**Technical Details**
- **HTTP.sys Memory Disclosure:** CVE-2026-145705 exists due to improper buffer management in `HTTP.sys` when handling malformed range headers or HTTP request chunks.²
- **Key Extraction Mechanism:** Attackers issue malformed HTTP requests to leak arbitrary memory chunks from the web server process space. Repeated requests reveal ASP.NET `MachineKey` values (`validationKey` and `decryptionKey`).¹
- **Escalation to Unauthenticated RCE:** Armed with the server's `MachineKey`, an attacker can forge valid `ViewState` objects, session cookies, or ASP.NET state parameters, executing arbitrary commands via standard ASP.NET deserialization vectors.²

**Impact and Consequences**
- **Cryptographic Breakdown:** Complete compromise of ASP.NET application cryptography, bypassing authentication, viewstate validation, and encrypted forms tokens.¹
- **Zero-Authentication Arbitrary Code Execution:** Allows unauthenticated attackers who can reach the web port to achieve full code execution on affected IIS servers.²
- **Broad Application Exposure:** Affects any web server utilizing `HTTP.sys` and ASP.NET state management, including enterprise management applications and remote gateways.1

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment (Prevention):** Apply Microsoft's December 2026 security patch for Windows Server and `HTTP.sys` immediately.
- **II. Identity & Access Management (Containment):** Rotate all ASP.NET `MachineKey` configurations and application secrets across web farms following patch deployment.
- **III. Infrastructure Intelligence (Detection):** Monitor web server memory access patterns and inspect inbound HTTP headers for malformed range or chunked transfer payloads.
- **IV. Operational Resilience:** Disable legacy ASP.NET ViewState encryption fallback modes and mandate strict cryptographic signing validation.
- **V. Simulation & Testing:** Validate web server resistance against memory disclosure payloads using authorized vulnerability scanning tools.

**Conclusion**
IIS2Bleed demonstrates how low-level kernel driver memory flaws can break high-level application framework security models. Organizations hosting web portals on Windows IIS must prioritize patching HTTP.sys driver components.

**Further Reading**
- [BleepingComputer: IIS2Bleed Flaw Allows Key Theft and RCE](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)

**Footnotes**
¹ https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html
² https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/

---

## Incident Title: Microsoft Patch Tuesday Fixes Record 1,329 Flaws and Zero-Days — December 08, 2026

**Incident Metadata:**
- **Primary Category:** CVE
- **Timeline:** Event: December 08, 2026 | Disclosed: December 08, 2026
- **Impacted Products:** Windows OS, Microsoft Office, SQL Server, SharePoint Server, Developer Tools (.NET/ASP.NET)
- **Impacted Country:** Global
- **List of Companies Impacted:** Global Microsoft enterprise ecosystem customers

Microsoft released its final security update of 2026 on December 08, 2026, resolving a record-breaking 1,329 vulnerabilities, including multiple actively exploited zero-days.¹

**Overview**
Microsoft closed out 2026 with an unprecedented Patch Tuesday update addressing 1,329 security vulnerabilities across its product landscape.¹ The massive update package contains fixes for critical infrastructure components, including Windows Server (811 flaws), Microsoft Office (220 flaws), SQL Server (104 flaws), SharePoint Server (43 flaws), and Developer Tools (78 flaws).² The release was highlighted by two zero-day vulnerabilities actively exploited in the wild, alongside the critical NemesIIS and IIS2Bleed flaws, bringing Microsoft's total security patches for 2026 past 6,600 CVEs.¹ ³

**Technical Details**
- **Record Volume Distribution:** The December release covers vulnerabilities across kernel drivers, remote procedure calls (RPC), graphics subsystems, web server components, and database engines.²
- **Active Exploitation Coverage:** Addressed actively exploited zero-days including Exchange Server OWA session hijacking (CVE-2026-145693) and classic ASP.NET RCE (CVE-2026-142748).¹ ³
- **SQL Server Stability Fixes:** Included rollups resolving post-patch performance degrade bugs and stability issues caused by prior October/November Windows security updates on SQL Server installations.⁴

**Impact and Consequences**
- **Unprecedented Remediation Overhead:** Security operations and IT patching teams face massive operational strain evaluating and deploying fixes for over 1,300 CVEs simultaneously.¹
- **Critical Infrastructure Coverage:** Failure to update leaves servers exposed to zero-click RCEs, memory corruption bugs, and privilege escalation vulnerabilities across database and productivity stacks.²
- **Interoperability Management:** High volume updates risk introducing operational side-effects (such as known printing or Bluetooth issues resolved in concurrent rollups).⁴

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment (Prevention):** Prioritize deployment based on threat intelligence, patching active zero-days and CVSS 9.0+ remote execution flaws first.
- **II. Identity & Access Management (Containment):** Re-verify service account permissions and domain controller update state to protect active authentication boundaries.
- **III. Infrastructure Intelligence (Detection):** Audit endpoint patch compliance status through Microsoft Intune, WSUS, or Defender Vulnerability Management dashboards.
- **IV. Operational Resilience:** Establish staged deployment rings to balance emergency threat mitigation against potential service disruption on critical workloads like SQL Server.
- **V. Simulation & Testing:** Conduct automated regression testing across mission-critical line-of-business applications following patch application.

**Conclusion**
The record December 2026 update underscores the increasing velocity and volume of vulnerability disclosures across legacy and modern platforms. Enterprise security teams must adopt automated vulnerability risk management to handle this patch scale.

**Further Reading**
- [CyberScoop: Microsoft December Patch Tuesday Covers 1,329 Vulnerabilities](https://cyberscoop.com/microsoft-december-2026-patch-tuesday-1329-vulnerabilities/)

**Footnotes**
¹ https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html
² https://cyberscoop.com/microsoft-december-2026-patch-tuesday-1329-vulnerabilities/
³ https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/
⁴ https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/

---

## Incident Title: Emperador Ransomware Abuses Microsoft-Signed "SystemKiller" Driver — Early December 2026

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **Timeline:** Event: Early December 2026 | Disclosed: December 08, 2026
- **Impacted Products:** Windows Driver Signature Enforcement (DSE), Windows OS, Microsoft Defender for Endpoint
- **Impacted Country:** Global
- **List of Companies Impacted:** Enterprise networks targeted by Emperador ransomware

Cybersecurity researchers discovered that the Emperador ransomware group is deploying "SystemKiller," a custom security-disabling tool bearing a valid Microsoft digital signature, disclosed on December 08, 2026.¹

**Overview**
Threat actors behind the emerging Emperador ransomware strain have been observed deploying a sophisticated BYOVD (Bring Your Own Vulnerable Driver) / signed-driver abuse tool called "SystemKiller." Disclosed on December 08, 2026, the utility is signed directly through Microsoft's developer portal signature process, allowing it to bypass Windows Driver Signature Enforcement (DSE). Once executed with administrative privileges, SystemKiller systematically terminates and disables security services and kernel filters from over 30 cybersecurity vendors, including Microsoft Defender, prior to launching file encryption.¹

**Technical Details**
- **Microsoft Hardware Dev Portal Abuse:** The threat actor obtained or forged developer credentials to submit a malicious kernel-mode driver module to Microsoft's Hardware Security Program, successfully obtaining a valid Microsoft WHQL digital signature.¹
- **Kernel-Level Defense Evasion:** Because the driver is signed by Microsoft, Windows loads it without triggering integrity warnings. SystemKiller operates in Ring 0, allowing it to forcibly unhook endpoint detection agents and kill protected process structures (`PPL`).¹
- **Pre-Encryption Neutralization:** SystemKiller enumerates processes, services, and filesystem minifilter drivers belonging to 30 AV/EDR vendors, forcibly unloading them before launching ransomware payloads.¹

**Impact and Consequences**
- **Complete Endpoint Blindness:** Completely neutralizes native (Microsoft Defender) and third-party EDR/AV security controls on targeted Windows endpoints.¹
- **Bypass of Trust Boundaries:** Weaponizes Microsoft's own code-signing trust chain against enterprise networks.
- **Unchecked Ransomware Deployment:** Facilitates rapid, unhindered network-wide file encryption once security agents are disabled.¹

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment (Prevention):** Enable Vulnerable Driver Blocklist in Windows Defender Application Control (WDAC) and HVCI (Hypervisor-Protected Code Integrity).
- **II. Identity & Access Management (Containment):** Restrict local administrative privileges to prevent malicious driver installation attempts.
- **III. Infrastructure Intelligence (Detection):** Monitor event logs for new kernel driver registrations (`Event ID 7045`) and unusual service termination commands.
- **IV. Operational Resilience:** Maintain out-of-band immutable backups that cannot be wiped or encrypted even if domain endpoints are compromised.
- **V. Simulation & Testing:** Test EDR tamper-protection capabilities against authorized driver-loading emulation tools.

**Conclusion**
The SystemKiller campaign highlights the severe risk posed by compromised driver signing pipelines. Enforcing strict Driver Blocklists and HVCI is essential to neutralize signed kernel-mode threats.

**Further Reading**
- [BleepingComputer: Emperador Ransomware Uses SystemKiller Tool](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/)

**Footnotes**
¹ https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/

---

## Incident Title: ClickFix Campaign Abuses AI Coding Agents and Browser Extensions to Target Enterprise Endpoints — December 08, 2026

**Incident Metadata:**
- **Primary Category:** M365
- **Timeline:** Event: Early December 2026 | Disclosed: December 08, 2026
- **Impacted Products:** Microsoft Edge, Microsoft 365, PowerShell, AI Coding Agents
- **Impacted Country:** Global
- **List of Companies Impacted:** Cryptocurrency organizations, enterprise users, financial institutions

Microsoft Threat Intelligence exposed an advanced ClickFix social engineering campaign that leverages malicious browser extensions and abuses legitimate AI coding agents to steal sensitive data, published December 08, 2026.¹

**Overview**
On December 08, 2026, Microsoft Threat Intelligence published details regarding a novel ClickFix campaign targeting cryptocurrency and corporate users.¹ The attack combines social engineering prompts (fake error dialogs prompting victims to copy-paste PowerShell code) with malicious browser extensions. Crucially, the threat actors abuse legitimate local AI coding assistant tools installed on victim machines to automatically parse, execute, and exfiltrate credential and wallet data, avoiding standard behavioral detection mechanisms.¹

**Technical Details**
- **ClickFix Social Engineering Pattern:** Victims encounter compromised or malicious websites displaying a fake browser error message instructing them to press `Win + R` or open Windows Terminal and execute a copied script block.¹
- **PowerShell Payload Delivery:** The pasted command runs a background PowerShell script that installs a persistence mechanism and sideloads a rogue web browser extension.¹
- **AI Coding Agent Exploitation:** The campaign interacts with locally running AI coding agents (such as developer assistants integrated into local environments) via local API endpoints. The script feeds instructions to the AI agent to search local directories for secrets, keys, and session tokens, leveraging the agent's trusted execution status.¹

**Impact and Consequences**
- **Data & Credential Theft:** Exfiltration of web credentials, API tokens, local file secrets, and cryptocurrency wallet keys.¹
- **Bypass of Traditional Security Tools:** Utilizing trusted AI coding agents to perform local search and exfiltration tasks bypasses conventional heuristic file scanners.¹
- **Risks to Developer Subnets:** Highly dangerous for software engineering teams and organizations where AI coding assistants operate with high privileges on workstations.¹

**Recommended Actions**
To mitigate the risks exposed by this incident:
- **I. Governance & Containment (Prevention):** Implement Attack Surface Reduction (ASR) rules in Microsoft Defender to block PowerShell from launching child processes initiated by web browsers or clipboards.
- **II. Identity & Access Management (Containment):** Enforce strict extension installation policies in Microsoft Edge via Group Policy or Intune Administrative Templates.
- **III. Infrastructure Intelligence (Detection):** Create detection queries in Microsoft Defender for Endpoint monitoring unusual localhost API calls targeting AI coding tool ports.
- **IV. Operational Resilience:** Conduct user awareness training focusing on the risks of copying and pasting command strings into Windows Run or Terminal prompts.
- **V. Simulation & Testing:** Emulate ClickFix vectors in controlled phishing simulations to measure user response and technical containment.

**Conclusion**
As enterprise adoption of AI coding assistants grows, threat actors are pivoting to abuse their local capabilities. Strict endpoint containment and user awareness are critical to stopping ClickFix attack chains.

**Further Reading**
- [Microsoft Security Blog: ClickFix Campaign Targets Crypto Users with AI Coding Agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)

**Footnotes**
¹ https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/