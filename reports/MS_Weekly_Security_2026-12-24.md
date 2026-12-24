# 🔷 Microsoft Security — Weekly Threat Intel Briefing
**Report Date:** 2026-12-24
**Coverage Period:** 2026-12-17 → 2026-12-24

**Weekly Threat Score:** 86/100
*(Auditable Metrics - Threat Capability: 9/10 | Event Frequency: 8/10 | Business Impact: 9/10)*

---

## Incident Title: Storm-3429 Campaign Exploits Ivanti Cloud ITSM Credentials for Microsoft Entra ID Access — December 19–22, 2026

**Incident Metadata:**
- **Primary Category:** ENTRA ID
- **Timeline:** Event: December 19, 2026 | Disclosed: December 22, 2026
- **Impacted Products:** Microsoft Entra ID, Microsoft Graph API
- **Impacted Country:** Global
- **List of Companies Impacted:** Multiple enterprise customers (Ivanti users)

Microsoft has identified a sophisticated campaign, tracked as Storm-3429, where threat actors leveraged stolen credentials from Ivanti’s cloud-hosted IT Service Management (ITSM) platform to gain unauthorized access to Microsoft Entra ID tenants.

**Overview**
The threat actor Storm-3429 gained access to a database of customer-shared credentials stored within Ivanti’s cloud infrastructure. By harvesting these credentials, the attackers were able to authenticate into victim Microsoft Entra ID environments. Once inside, the actors performed reconnaissance via the Microsoft Graph API and, in a persistent move, created their own application secrets to maintain long-term access, effectively bypassing initial credential resets.

**Technical Details**
- **Credential Harvesting:** Attackers accessed Ivanti service principals and application integrations that were configured with excessive permissions within customer Entra ID tenants.
- **Persistence via App Secrets:** Rather than relying solely on the stolen credentials, the attackers proactively created new, attacker-controlled application secrets within the compromised tenants, ensuring continued access even after the primary Ivanti-linked credentials were revoked.

**Impact and Consequences**
- **Unauthorized Data Access:** Attackers gained the ability to search mailboxes and exfiltrate sensitive organizational data via Microsoft Graph.
- **Persistence:** The creation of rogue application secrets allows for "backdoor" access that persists beyond standard password rotation cycles.

**Recommended Actions**
- **I. Governance & Containment:** Audit all third-party application integrations in Entra ID; remove unused or over-privileged service principals.
- **II. Identity & Access Management:** Implement Conditional Access policies that restrict Graph API access based on device compliance and location.
- **III. Infrastructure Intelligence:** Review Entra ID audit logs for the creation of new application secrets or credentials by non-admin accounts.
- **IV. Operational Resilience:** Force a rotation of all secrets associated with third-party SaaS integrations.
- **V. Simulation & Testing:** Conduct a "Purple Team" exercise simulating a service principal compromise to test detection latency.

**Conclusion**
This incident highlights the critical risk of "shadow" supply chain access, where third-party SaaS platforms act as a gateway to an organization's core identity infrastructure.

**Further Reading**
[1. https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/]

---

## Incident Title: Unpatched SMB Signing Flaw in Windows 11 and Windows Server — December 22, 2026

**Incident Metadata:**
- **Primary Category:** WINDOWS SERVER
- **Timeline:** Event: December 22, 2026 | Disclosed: December 22, 2026
- **Impacted Products:** Windows 11, Windows Server
- **Impacted Country:** Global
- **List of Companies Impacted:** Unknown

Microsoft has issued a warning regarding an unpatched vulnerability in the Server Message Block (SMB) protocol that allows attackers to bypass signing protections, potentially leading to file tampering or unauthorized access.

**Overview**
The vulnerability exists in the implementation of SMB signing, specifically when using the AES-GMAC algorithm. An attacker capable of intercepting network traffic can forge session traffic, allowing them to read, modify, or delete files that the authenticated user has access to, without requiring a valid account on the target server.

**Technical Details**
- **Signing Bypass:** The flaw allows an attacker to manipulate the SMB negotiation process, effectively stripping or bypassing the integrity checks provided by SMB signing.
- **Protocol Weakness:** The issue is specific to how the AES-GMAC algorithm handles session traffic, making it susceptible to interception and injection attacks.

**Impact and Consequences**
- **Data Integrity Risk:** Attackers can alter sensitive files in transit or at rest on shared drives.
- **Unauthorized Access:** The lack of required authentication for the exploit significantly lowers the barrier to entry for attackers on the local network.

**Recommended Actions**
- **I. Governance & Containment:** Disable SMB signing if not strictly required, or enforce SMB encryption (SMB 3.1.1) as a compensating control.
- **II. Identity & Access Management:** Restrict SMB traffic to trusted subnets using host-based firewalls.
- **III. Infrastructure Intelligence:** Monitor for unusual SMB traffic patterns or unauthorized file modification events.
- **IV. Operational Resilience:** Monitor MSRC for the upcoming patch release and prioritize deployment on domain controllers and file servers.
- **V. Simulation & Testing:** Use network traffic analysis tools to verify if SMB signing is being correctly enforced across the environment.

**Conclusion**
This vulnerability underscores the danger of legacy protocol weaknesses and the necessity of moving toward encrypted-by-default communication standards.

**Further Reading**
[1. https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html]

---

## Incident Title: Dicker Data Microsoft Cloud Partner Environment Breach — Late December 2026

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **Timeline:** Event: Late December 2026 | Disclosed: December 22, 2026
- **Impacted Products:** Microsoft Cloud Solution Provider (CSP) management environments
- **Impacted Country:** Australia
- **List of Companies Impacted:** Dicker Data, multiple downstream clients

Dicker Data, a major technology distributor, confirmed a security breach affecting its Microsoft Cloud Solution Provider (CSP) management environments, leading to unauthorized access to several customer tenancies.

**Overview**
Threat actors successfully breached Dicker Data’s CSP management infrastructure. Because CSP partners hold elevated privileges over their clients' Microsoft 365 and Azure environments, the attackers were able to pivot into multiple downstream customer tenancies, potentially accessing sensitive data or deploying malicious configurations.

**Technical Details**
- **CSP Privilege Escalation:** The breach exploited the high-level access inherent in the CSP model, where distributors manage licenses and configurations for hundreds of smaller organizations.
- **Lateral Movement:** Once the CSP management portal was compromised, attackers utilized the existing trust relationship to move laterally into client environments.

**Impact and Consequences**
- **Downstream Exposure:** Multiple client organizations are now at risk of data exfiltration or account takeover.
- **Reputational Damage:** The incident highlights the systemic risk posed by managed service providers and distributors in the Microsoft ecosystem.

**Recommended Actions**
- **I. Governance & Containment:** Review all "Delegated Administrative Privileges" (DAP) or "Granular Delegated Administrative Privileges" (GDAP) granted to partners.
- **II. Identity & Access Management:** Enforce strict MFA for all partner-linked accounts and audit recent sign-in activity from partner portals.
- **III. Infrastructure Intelligence:** Utilize Microsoft Defender for Cloud to monitor for anomalous activity originating from partner-linked service principals.
- **IV. Operational Resilience:** Establish an incident response plan specifically for supply chain compromises involving CSPs.
- **V. Simulation & Testing:** Perform a review of the "Least Privilege" model for all third-party management access.

**Conclusion**
The Dicker Data breach serves as a stark reminder that the security of an organization is inextricably linked to the security posture of its managed service providers.

**Further Reading**
[1. https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/]

---

## Incident Title: Demon Cookies Phishing Campaign Targeting Microsoft 365 — December 11, 2026

**Incident Metadata:**
- **Primary Category:** M365
- **Timeline:** Event: December 11, 2026 | Disclosed: Late December 2026
- **Impacted Products:** Microsoft 365, Outlook
- **Impacted Country:** Global
- **List of Companies Impacted:** Unknown

A new Adversary-in-the-Middle (AitM) phishing kit, dubbed "Demon Cookies," has been identified targeting Microsoft 365 users by bypassing multi-factor authentication (MFA).

**Overview**
The Demon Cookies kit uses sophisticated social engineering, often disguised as Adobe Sign requests, to lure users to a malicious proxy page. This page captures session cookies in real-time, allowing attackers to hijack active sessions and bypass MFA protections entirely.

**Technical Details**
- **AitM Proxying:** The kit acts as a transparent proxy between the user and the legitimate Microsoft login portal, capturing credentials and session tokens as they are generated.
- **MFA Bypass:** By stealing the session cookie after the user has successfully completed the MFA challenge, the attacker gains authenticated access without needing to solve the MFA themselves.

**Impact and Consequences**
- **Account Takeover:** Attackers gain full access to the victim's M365 account, including email, SharePoint, and OneDrive.
- **Persistence:** Once the session is hijacked, attackers can set up forwarding rules or create additional persistence mechanisms.

**Recommended Actions**
- **I. Governance & Containment:** Deploy FIDO2-based hardware security keys, which are resistant to AitM phishing.
- **II. Identity & Access Management:** Implement Conditional Access policies that require "Compliant Devices" for access to M365.
- **III. Infrastructure Intelligence:** Monitor for logins from unusual user agents or IP addresses that do not match the user's typical profile.
- **IV. Operational Resilience:** Educate users on the risks of "Adobe Sign" or similar document-signing lures.
- **V. Simulation & Testing:** Conduct phishing simulations that specifically test for AitM/proxy-based credential harvesting.

**Conclusion**
Traditional MFA is no longer sufficient against modern AitM kits; organizations must transition to phishing-resistant authentication methods.

**Further Reading**
[1. https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html]