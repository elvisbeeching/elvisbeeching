# Suspicious PowerShell execution

[Back to portfolio](../README.md)

**Simulated Tier 1 SOC investigation · November 28, 2026 · INC-2026-1128-001**

I linked an encoded PowerShell launch to its Excel parent process, validated the decoded command, and scoped the same pattern across two Finance workstations.

## Findings

- **Alert.** At 09:42 CST, EDR flagged PowerShell launching with `-EncodedCommand` on `FIN-WS-047` under `CORP\mreyes`.

- **Evidence.** Sysmon Event ID 1 identified Excel as the parent of PowerShell PID 6840. Event ID 4104 recorded `Get-Date`. EDR linked PID 6840 to `203.0.113.84:443`, and the proxy recorded `updates.finops.example` in the TLS handshake. A matching server log recorded `GET /api/v1/version`, `200 OK`, and a 42-byte response body with unavailable contents.

- **Hypothesis.** EDR recorded the workbook macro running before the launch, and static analysis found the matching PowerShell invocation in `Workbook_Open`. The recorded `Get-Date` command leaves the outbound connection unexplained.

- **Verdict.** True positive for encoded PowerShell execution. Malicious activity and data exfiltration remained unconfirmed.

- **Scope.** `FIN-WS-052` had the same workbook hash and a similar execution and connection sequence. The internal network search found no direct traffic between the two hosts from 09:30 to 10:00 CST. Lateral movement remained unconfirmed.

- **MITRE ATT&CK.** Execution, T1059.001 (PowerShell), supported by the process creation and script block events.

- **Disposition.** Escalated in the simulation for Tier 2 to verify the workbook’s source and whether the connections matched an approved Finance workflow.

## MITRE ATT&CK mapping

![Execution → Command and Scripting Interpreter → T1059.001 PowerShell. Supported by Sysmon Event ID 1 and PowerShell Event ID 4104.](images/powershell-mitre-mapping.webp)

Execution → Command and Scripting Interpreter → T1059.001 PowerShell. Supported by Sysmon Event ID 1 and PowerShell Event ID 4104. · [MITRE ATT&CK](https://attack.mitre.org/techniques/T1059/001/)

## Product screenshots

Microsoft documentation examples using sample data. The proxy, HTTP server, and macro-analysis products were unspecified in the exercise. The Azure Firewall, Azure Monitor, and Excel controls show related reference workflows.

![Microsoft Defender for Endpoint PowerShell process tree](images/defender-powershell.webp)

Microsoft Defender for Endpoint PowerShell process tree · [Microsoft Learn](https://learn.microsoft.com/en-us/defender-xdr/pilot-deploy-investigate-respond)

![Sysmon in Windows Event Viewer](images/sysmon-event-viewer.webp)

Sysmon in Windows Event Viewer · [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

![PowerShell Event ID 4104 in Microsoft Sentinel Logs](images/powershell-script-block-logs.webp)

PowerShell Event ID 4104 in Microsoft Sentinel Logs · [Microsoft Security Community](https://techcommunity.microsoft.com/blog/MicrosoftSentinelBlog/the-power-of-data-collection-rules-monitoring-powershell-usage/4236527)

![Microsoft Defender for Endpoint network-event timeline](images/endpoint-network-events.webp)

Microsoft Defender for Endpoint network-event timeline · [Microsoft Learn](https://learn.microsoft.com/en-us/defender-cloud-apps/mde-investigation)

![Azure Firewall log queries for DNS and network review](images/proxy-query-interface.webp)

Azure Firewall log queries for DNS and network review · [Microsoft Learn](https://learn.microsoft.com/en-us/azure/firewall/monitor-firewall)

![HTTP request log analysis grouped by URL in Azure Monitor](images/http-request-logs.webp)

HTTP request log analysis grouped by URL in Azure Monitor · [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-tutorial)

![Excel Developer tab and Visual Basic controls](images/excel-macro-interface.webp)

Excel Developer tab and Visual Basic controls · [Microsoft Support](https://support.microsoft.com/en-us/excel/edit-a-macro)

## Training case evidence

![Simulated evidence reconstruction: Alert and process execution](images/powershell-execution-evidence.webp)

Simulated evidence reconstruction: Alert and process execution

![Simulated evidence reconstruction: Network and server correlation](images/powershell-network-evidence.webp)

Simulated evidence reconstruction: Network and server correlation

![Simulated evidence reconstruction: Workbook activity and scope](images/powershell-scope-evidence.webp)

Simulated evidence reconstruction: Workbook activity and scope
