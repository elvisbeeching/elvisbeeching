# Elvis Beeching

## Professional introduction

![Portrait of Elvis Beeching](assets/elvis-beeching.jpg){: .portfolio-portrait }

**Cybersecurity & Network Security** · Dallas–Fort Worth, TX

I’m a Dallas–Fort Worth cybersecurity professional with a master’s degree from EC-Council University and hands-on SOC training. In simulated investigations, I’ve correlated firewall and proxy logs, validated Entra ID alerts against sign-in history, and reviewed Microsoft Defender quarantine evidence. I use ServiceNow to document findings and explain when an alert can be closed or needs further review. My Cisco networking labs have given me practice configuring and troubleshooting simulated enterprise networks.

## Cybersecurity career interests

I’m pursuing entry-level roles in security operations and network engineering. I’m especially interested in investigating alerts, supporting incident response, and troubleshooting enterprise networks.

## Technical skills

- **Security operations** — Triage alerts, correlate firewall and proxy logs, validate identity alerts against sign-in history, and assess endpoint quarantine evidence.
- **Incident response** — Scope activity, assess severity, document decisions in ServiceNow, and identify the evidence needed for escalation.
- **Networking** — Configure and troubleshoot simulated Cisco networks using VLANs, STP, OSPF, EIGRP, ACLs, NAT, DHCP, and IPv6.

## Education and certifications

[View Credly profile](https://www.credly.com/users/elvisbeeching)
{: .credential-profile }

<div class="credential-badges" role="group" aria-label="Professional certification badges">
  <a href="https://www.credly.com/badges/1dbef19b-58e5-4d2f-aa87-fb6ac2ecb682/public_url"><img src="assets/badges/security-plus.webp" width="104" height="104" alt="CompTIA Security+ ce Certification badge" loading="lazy"></a>
  <a href="https://www.credly.com/badges/f8611606-9432-47ca-a0ac-72838c64b9eb/public_url"><img src="assets/badges/cysa-plus.webp" width="104" height="104" alt="CompTIA CySA+ ce Certification badge" loading="lazy"></a>
  <a href="https://www.credly.com/badges/a8948319-a096-4416-bc75-3df05cc5b305/public_url"><img src="assets/badges/network-plus.webp" width="104" height="104" alt="CompTIA Network+ ce Certification badge" loading="lazy"></a>
  <a href="https://elvis-beeching.elvisbeeching.chatgpt.site/#credentials"><img src="assets/badges/ceh.webp" width="104" height="104" alt="EC-Council Certified Ethical Hacker badge" loading="lazy"></a>
  <a href="https://elvis-beeching.elvisbeeching.chatgpt.site/#credentials"><img src="assets/badges/chfi.webp" width="104" height="104" alt="EC-Council Computer Hacking Forensic Investigator badge" loading="lazy"></a>
  <a href="https://elvis-beeching.elvisbeeching.chatgpt.site/#credentials"><img src="assets/badges/csa.webp" width="104" height="104" alt="EC-Council Certified SOC Analyst badge" loading="lazy"></a>
  <a href="https://elvis-beeching.elvisbeeching.chatgpt.site/#credentials"><img src="assets/badges/cnd.webp" width="104" height="104" alt="EC-Council Certified Network Defender badge" loading="lazy"></a>
</div>

**Master of Science in Cybersecurity**<br>
EC-Council University · [View degree](https://www.parchment.com/lp/award/7e8f78eb-91b7-4e2a-8d57-1b933fb5b6ff)
{: .credential-degree }

## Tools and technologies

- **Security operations** — Microsoft Sentinel, Splunk, Microsoft Defender AV, Entra ID, ServiceNow, LetsDefend, and MITRE ATT&CK.
- **Networking** — Cisco IOS, Packet Tracer, Wireshark, and TCP/IP.
- **Scripting and systems** — Python, PowerShell, Linux, SQL, and Git.

## Links to projects and LinkedIn

[Cybersecurity portfolio](https://elvis-beeching.elvisbeeching.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/elvisbeeching)

### SOC investigations

These cases come from simulated training environments. Open a case to see the findings and available evidence.

#### [Payroll phishing and cloud account compromise](projects/payroll-phishing-case.md)

Correlated a payroll phishing click with proxy, Entra ID, and mailbox audit activity. Scoped exposure and escalated the account compromise to Tier 2.

![Microsoft Defender for Office 365 email URL view](projects/images/defender-email.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view supporting screenshots](projects/payroll-phishing-case.md)

#### [Suspicious PowerShell execution](projects/suspicious-powershell-case.md)

Traced Excel launching encoded PowerShell on two Finance workstations, mapped the behavior to T1059.001, and escalated unexplained outbound activity.

![Microsoft Defender for Endpoint PowerShell process tree](projects/images/defender-powershell.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view supporting screenshots](projects/suspicious-powershell-case.md)

#### [Suspected phishing](projects/phishing-investigation.md)

Correlated firewall and proxy records by connection details and timing. The email appeared later in the timeline, so its connection to the traffic remained unverified.

![LetsDefend Log Search interface](projects/images/letsdefend-log-search.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view supporting screenshots](projects/phishing-investigation.md)

#### [PUA detection and quarantine](projects/pua-investigation.md)

Reviewed the Defender AV quarantine evidence, assessed the detection as a low-severity true positive, and documented remediation in ServiceNow.

![Resolved alert details in Microsoft Defender for Endpoint](projects/images/defender-alert.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view supporting screenshots](projects/pua-investigation.md)

#### [Guest sign-in baseline review](projects/guest-signin-case.md)

Compared an Entra ID alert with previous sign-ins from the same IP and device. Assessed the first-time condition as a false positive assuming a UTC rule window, and recommended validating the rule settings.

![Microsoft Entra ID sign-in details](projects/images/entra-sign-in.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view supporting screenshots](projects/guest-signin-case.md)

#### [Out-of-window internal port sweep](projects/port-sweep-case.md)

Triaged a reported scan affecting 160 internal hosts. Documented missing evidence and requested senior analyst review in ServiceNow.

![Microsoft Sentinel incident Logs panel](projects/images/sentinel-logs.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view supporting screenshots](projects/port-sweep-case.md)

#### [Local file inclusion alert](projects/local-file-inclusion.md)

Reviewed a suspicious web request and used the HTTP response and reported response size to assess whether file disclosure was supported by the available evidence.

![LetsDefend Log Search interface](projects/images/letsdefend-log-search.webp){: width="420" loading="lazy" }

*Product interface example.*

[Read the case and view the reference screenshot](projects/local-file-inclusion.md)

### Other hands-on training

| Project | What I practiced |
| --- | --- |
| [Enterprise network simulation with NexGenT](projects/nexgent-network-simulation.md) | Built and secured simulated enterprise networks and used Cisco troubleshooting commands to verify connectivity and diagnose configuration issues. |
| [Phishing email analysis workflow](projects/phishing-workflow.md) | Documented a workflow for reviewing sender details, headers, URLs, and attachment indicators, then recording findings and a recommended response. |
