# 🔷 Microsoft Security — Weekly Threat Intel Briefing
**Report Date:** 2026-12-04
**Coverage Period:** 2026-11-27 → 2026-12-04

**Weekly Threat Score:** 86/100
*(Auditable Metrics - Threat Capability: 9/10 | Event Frequency: 8/10 | Business Impact: 9/10)*

---

## Incident Title: Zero-Click "ReLeak" Attacks in Microsoft 365 Copilot — Early December 2026

**Incident Metadata:**
- **Primary Category:** COPILOT
- **Timeline:** Disclosed: Early December 2026
- **Impacted Products:** Microsoft 365 Copilot
- **Impacted Country:** Global
- **List of Companies Impacted:** Unknown

Researchers have identified a series of three zero-click vulnerabilities, collectively dubbed "ReLeak," which bypass existing prompt injection protections within Microsoft 365 Copilot. These flaws allow unauthorized actors to exfiltrate sensitive information from internal emails and documents without requiring any user interaction.

**Overview**
The ReLeak vulnerability set represents a significant escalation in AI-native threats. By exploiting the way Microsoft 365 Copilot processes and retrieves data from the M365 graph, attackers can craft malicious inputs that force the AI to leak confidential data from a user's mailbox or connected SharePoint/OneDrive repositories. Because these are "zero-click" attacks, the compromise occurs silently, bypassing the traditional human-in-the-loop security verification expected in enterprise AI deployments.

**Technical Details**
- **Prompt Injection Bypass:** The ReLeak attacks utilize sophisticated adversarial prompting techniques that circumvent the safety guardrails implemented by Microsoft to prevent unauthorized data access.
- **M365 Graph Exploitation:** The attack leverages the deep integration between Copilot and the Microsoft 365 Graph API, allowing the AI to act as a proxy to retrieve data that the user has access to, but which the attacker should not be able to view directly.

**Impact and Consequences**
- **Confidentiality Breach:** Unauthorized access to sensitive internal communications, intellectual property, and PII stored within the M365 ecosystem.
- **Silent Exfiltration:** The lack of user interaction makes these attacks extremely difficult to detect using standard endpoint or network monitoring tools.

**Recommended Actions**
- **I. Governance & Containment:** Review and restrict the data sources and permissions granted to Copilot via the Microsoft 365 Admin Center.
- **II. Identity & Access Management:** Implement strict Conditional Access policies and ensure that "Least Privilege" is applied to all M365 user accounts to limit the blast radius of a potential Copilot compromise.
- **III. Infrastructure Intelligence:** Monitor M365 audit logs for anomalous Copilot activity, specifically looking for unusual data retrieval patterns or high-volume queries.
- **IV. Operational Resilience:** Disable Copilot plugins or connectors that are not strictly necessary for business operations until further patches are verified.
- **V. Simulation & Testing:** Conduct internal red-teaming exercises focused on AI-agent behavior to identify potential data leakage paths.

**Conclusion**
The ReLeak incident highlights that AI-integrated platforms require a paradigm shift in security, moving from traditional perimeter defense to data-centric governance and AI-specific behavioral monitoring.

**Further Reading**
[1. BleepingComputer: Zero-Click attacks in Microsoft 365 Copilot enabled data theft](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)

---

## Incident Title: Device-Code Phishing Campaign Compromises 305 Entra ID Tenants — Early December 2026

**Incident Metadata:**
- **Primary Category:** ENTRA ID
- **Timeline:** Disclosed: Early December 2026
- **Impacted Products:** Microsoft Entra ID (Azure AD)
- **Impacted Country:** Global
- **List of Companies Impacted:** 305 Organizations

A sophisticated device-code phishing campaign has successfully registered over 400 rogue Windows devices across 305 separate Microsoft Entra ID environments, granting attackers persistent access to enterprise resources.

**Overview**
The campaign exploits the "device code" authentication flow, a legitimate feature designed for devices without browsers (like IoT devices or smart TVs). Attackers trick users into entering a device code on a malicious site, which then authorizes the attacker's device to join the victim's Entra ID tenant. Once the rogue device is registered, the attacker gains a foothold within the organization's identity infrastructure, bypassing traditional MFA requirements.

**Technical Details**
- **Device Code Flow Abuse:** Attackers leverage the OAuth 2.0 Device Authorization Grant. By convincing a user to authenticate a "new device" via a phishing link, the attacker receives the access token for the user's session.
- **Rogue Device Registration:** The attacker uses the stolen token to register a rogue device as a "managed" or "compliant" device within the victim's Entra ID tenant, effectively bypassing device-based Conditional Access policies.

**Impact and Consequences**
- **Persistent Access:** Once a device is registered, the attacker maintains persistent access to the tenant, often remaining undetected for extended periods.
- **Lateral Movement:** The rogue device can be used to access internal applications, SharePoint sites, and email, facilitating further data theft or BEC (Business Email Compromise) operations.

**Recommended Actions**
- **I. Governance & Containment:** Disable the device code flow for users who do not require it, or restrict it to specific, known device types.
- **II. Identity & Access Management:** Enforce strict Conditional Access policies that require compliant, managed devices for all sensitive applications.
- **III. Infrastructure Intelligence:** Audit Entra ID logs for "Device Registration" events and investigate any devices that were registered outside of standard IT provisioning workflows.
- **IV. Operational Resilience:** Conduct a tenant-wide audit to identify and remove unauthorized or unknown devices from the Entra ID device list.
- **V. Simulation & Testing:** Run phishing simulations specifically targeting the device code flow to educate users on the risks of authorizing unknown devices.

**Conclusion**
This incident underscores the danger of abusing legitimate authentication features. Organizations must treat device registration as a high-risk activity and implement rigorous monitoring for identity-based anomalies.

**Further Reading**
[1. BleepingComputer: Device-code phishing campaign plants rogue devices in 305 Entra tenants](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/)