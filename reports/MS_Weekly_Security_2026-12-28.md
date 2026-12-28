# 🔷 Microsoft Security — Weekly Threat Intel Briefing
**Report Date:** 2026-12-28
**Coverage Period:** 2026-12-21 → 2026-12-28

**Weekly Threat Score:** 86/100
*(Auditable Metrics - Threat Capability: 9/10 | Event Frequency: 8/10 | Business Impact: 9/10)*

---

## Incident Title: Storm-3429 Campaign Exploits Ivanti Cloud ITSM Credentials for Microsoft Entra ID Access — December 19–22, 2026

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **Timeline:** Event: December 19–22, 2026 | Disclosed: December 22, 2026
- **Impacted Products:** Microsoft Entra ID, Microsoft Graph
- **Impacted Country:** Global
- **List of Companies Impacted:** Multiple Ivanti customers (including Nomios UK)

Microsoft has identified a sophisticated campaign, tracked as Storm-3429, where threat actors leveraged stolen credentials from Ivanti’s cloud-hosted IT Service Management (ITSM) platform to gain unauthorized access to customer Microsoft Entra ID environments.

**Overview**
Between December 19 and December 22, 2026, attackers compromised Ivanti’s cloud ITSM service, harvesting application secrets and service principal credentials that customers had integrated into the platform. By utilizing these valid credentials, the actors successfully authenticated into Microsoft Entra tenants, performed reconnaissance via Microsoft Graph, and accessed sensitive mailbox data.

**Technical Details**
- **Credential Harvesting via Integration:** Attackers exploited the trust relationship between Ivanti’s ITSM and customer Entra ID tenants, specifically targeting stored application secrets.
- **Persistence via App Secret Creation:** Once inside the target environments, the actors created new, unauthorized application secrets to ensure persistent access, rendering simple password rotations of the original compromised credentials insufficient.

**Impact and Consequences**
- **Unauthorized Data Access:** Attackers gained the ability to read and exfiltrate corporate email communications.
- **Persistence Risks:** The creation of new application secrets allows attackers to maintain a "backdoor" into the environment even after the initial compromised credentials are revoked.

**Recommended Actions**
- **I. Governance & Containment:** Audit all third-party application integrations in Entra ID; remove unused or suspicious service principals.
- **II. Identity & Access Management:** Implement Conditional Access policies that restrict service principal sign-ins to known, trusted IP ranges.
- **III. Infrastructure Intelligence:** Review Entra ID sign-in logs for anomalous activity originating from Ivanti-linked application IDs.
- **IV. Operational Resilience:** Rotate all secrets associated with third-party SaaS integrations immediately.
- **V. Simulation & Testing:** Conduct a "Purple Team" exercise focusing on the detection of unauthorized OAuth app consent and secret creation.

**Conclusion**
This incident highlights the critical risk of "chained trust" in SaaS ecosystems, where a compromise in a third-party management tool provides a direct gateway into the core identity provider.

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

Microsoft has issued a warning regarding an unpatched vulnerability in the Server Message Block (SMB) protocol that undermines the integrity of file-sharing traffic.

**Overview**
On December 22, 2026, Microsoft disclosed a flaw in the SMB signing mechanism, specifically affecting the AES-GMAC algorithm. This vulnerability allows an attacker capable of intercepting network traffic to forge session data, enabling them to read, modify, or delete files on a shared drive without requiring valid user credentials.

**Technical Details**
- **SMB Signing Bypass:** The flaw allows attackers to bypass the protection intended to prevent tampering in transit.
- **Session Interception:** By intercepting a session signed with AES-GMAC, an attacker can perform man-in-the-middle (MitM) attacks to manipulate file operations.

**Impact and Consequences**
- **Data Integrity Loss:** Attackers can alter sensitive documents or inject malicious content into shared network folders.
- **Unauthorized Data Exfiltration:** The ability to read files without authentication poses a massive risk to intellectual property stored on file servers.

**Recommended Actions**
- **I. Governance & Containment:** Disable SMBv1 and enforce SMB signing/encryption via Group Policy.
- **II. Identity & Access Management:** Restrict access to file shares using the principle of least privilege.
- **III. Infrastructure Intelligence:** Monitor network traffic for unusual SMB traffic patterns or unauthorized interception attempts.
- **IV. Operational Resilience:** Monitor MSRC for the upcoming patch release and prioritize deployment to domain controllers and file servers.
- **V. Simulation & Testing:** Use network segmentation to isolate sensitive file shares from untrusted network segments.

**Conclusion**
Until a patch is released, organizations must rely on network-level controls and strict SMB configuration to mitigate the risk of session forgery.

**Further Reading**
[1. https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html]

---

## Incident Title: ClickDimensions Platform Offline Following Abuse of App Secrets — Late December 2026

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **Timeline:** Event: Late December 2026 | Disclosed: Late December 2026
- **Impacted Products:** Microsoft Dynamics 365 (via ClickDimensions integration)
- **Impacted Country:** Global
- **List of Companies Impacted:** 18+ Microsoft Entra ID tenants

The marketing automation platform ClickDimensions has suspended its services following the discovery of unauthorized abuse of customer application secrets.

**Overview**
In late December 2026, ClickDimensions took its platform offline as a precautionary measure after detecting that threat actors were abusing application secrets across at least 18 customer tenants. This incident mirrors the Storm-3429 campaign, emphasizing the vulnerability of third-party marketing and management tools connected to Microsoft environments.

**Technical Details**
- **App Secret Abuse:** Attackers utilized the elevated permissions granted to the ClickDimensions application to perform unauthorized actions within the connected Dynamics 365 and Entra ID environments.
- **Platform Suspension:** The vendor proactively disabled the platform to prevent further unauthorized access while conducting a forensic investigation.

**Impact and Consequences**
- **Operational Disruption:** Customers relying on ClickDimensions for marketing automation faced immediate service outages.
- **Tenant Compromise:** The abuse of secrets potentially allowed attackers to access customer data stored within Dynamics 365.

**Recommended Actions**
- **I. Governance & Containment:** Immediately audit permissions granted to the ClickDimensions app in Entra ID.
- **II. Identity & Access Management:** Revoke and rotate all secrets associated with the ClickDimensions integration.
- **III. Infrastructure Intelligence:** Review audit logs for any unauthorized API calls made by the ClickDimensions service principal.
- **IV. Operational Resilience:** Ensure that third-party integrations are limited to the minimum necessary scope (Least Privilege).
- **V. Simulation & Testing:** Review incident response playbooks for third-party SaaS provider breaches.

**Conclusion**
This incident reinforces the necessity of treating third-party SaaS integrations as high-risk entry points that require continuous monitoring and strict permission scoping.

**Further Reading**
[1. https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html]