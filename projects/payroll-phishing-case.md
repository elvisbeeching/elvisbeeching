# Payroll phishing and cloud account compromise

[Back to portfolio](../README.md)

**Simulated Tier 1 SOC investigation · November 29, 2026 · INC-2026-1129-002**

I correlated an email link click, proxy traffic, Entra ID sign-ins, and mailbox audit events to scope unauthorized cloud access and prepare a Tier 2 handoff.

## Findings

- **Alert.** At 14:12:36 UTC, Microsoft Sentinel surfaced the Defender for Office 365 alert “Suspicious URL Clicked in Email” for an HR user on HR-WS-023.

- **Email and proxy evidence.** The user opened a link in a fake payroll email at 14:12:31 UTC. The proxy logged an HTTP POST to the destination at 14:13:02 UTC. In the exercise, 18 of 96 VirusTotal vendors flagged the URL as malicious. The POST supported suspected credential submission. Its contents were unavailable.

- **Identity and mailbox evidence.** Entra ID showed failed sign-ins followed by a successful password-and-MFA sign-in at 14:20:14 UTC from an unmanaged, noncompliant device. Purview Audit showed remote mailbox access and search activity, plus a new inbox rule that hid payroll messages.

- **Verdict and scope.** True positive for phishing and unauthorized cloud access in the simulation. Six employees were targeted, two received the email, and one was observed clicking the link. The identified account showed subsequent mailbox activity.

- **MITRE ATT&CK.** [T1566.002 Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/), [T1078.004 Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/), and [T1564.008 Email Hiding Rules](https://attack.mitre.org/techniques/T1564/008/). Remote mailbox access and search were consistent with [T1114.002 Remote Email Collection](https://attack.mitre.org/techniques/T1114/002/). Credential capture remained suspected.

- **Disposition.** Escalated to Tier 2 in the exercise. Recommended disabling the account, revoking sessions and tokens, resetting the password, reviewing MFA methods, preserving mailbox audit evidence before removing the rule, and searching for and purging the phishing email.

## MITRE ATT&CK mapping

![ATT&CK Navigator matrix highlighting Spearphishing Link, Cloud Accounts, Email Hiding Rules, and Remote Email Collection](images/payroll-attack-navigator.svg)

Exported from MITRE ATT&CK Navigator for this simulated investigation. [Explore the interactive layer](https://mitre-attack.github.io/attack-navigator/#layerURL=https%3A%2F%2Fraw.githubusercontent.com%2Felvisbeeching%2Felvisbeeching%2Fmain%2Fprojects%2Fimages%2Fpayroll-attack-layer.json).

## Microsoft product screenshots

Microsoft Learn examples using sample data.

![Microsoft Sentinel incident overview](images/sentinel-incident.webp)

Microsoft Sentinel incident overview · [Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/investigate-incidents)

![Microsoft Defender for Office 365 email URL view](images/defender-email.webp)

Microsoft Defender for Office 365 email URL view · [Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/mdo-email-entity-page)

![Microsoft Entra ID sign-in authentication details](images/entra-authentication.webp)

Microsoft Entra ID sign-in authentication details · [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details)

![Microsoft Purview Audit search results](images/purview-audit.webp)

Microsoft Purview Audit search results · [Microsoft Learn](https://learn.microsoft.com/en-us/purview/audit-search)
