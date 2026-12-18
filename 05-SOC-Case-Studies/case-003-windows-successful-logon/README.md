# Case 003 — Windows Successful Logon Analysis

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 003 |
| Case Name | Windows Successful Logon Analysis |
| Category | Windows Authentication Monitoring |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4624 |
| Wazuh Rule ID | 60118 |
| Severity | Informational / Low |
| Status | Completed |
| Disposition | Successful Interactive Authentication Observed |

## 2. Executive Summary

This case study examines successful Windows authentication events (Event ID 4624) recorded on a Windows 11 endpoint and monitored through Wazuh.

The investigation identified a successful interactive logon (Logon Type 2) associated with the local account `Windows-SOC-Endpoint`.

Two separate records were examined:

- A Windows Security event recorded on December 17, 2026, with Event Record ID 53249.
- A Wazuh-collected Windows Security event recorded on November 4, 2026, with Event Record ID 32672 and Wazuh Rule ID 60118.

Both records show successful interactive authentication. However, they are separate events and cannot be treated as a direct event-to-alert correlation.

No evidence of unauthorized access or malicious activity was established from the available records.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4624 |
| Event Record ID | 53249 |
| Computer | Windows-SOC-EP |
| Target Account | Windows-SOC-Endpoint |
| Target Domain | Windows-SOC-EP |
| Logon Type | 2 — Interactive |
| Logon Process | User32 |
| Authentication Package | Negotiate |
| Source IP | 127.0.0.1 |
| Process | C:\Windows\System32\svchost.exe |
| Event Time | December 17, 2026, 10:03:19 PM (PHT) |

### Wazuh Detection

| Field | Value |
|---|---|
| Event ID | 4624 |
| Event Record ID | 32672 |
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Wazuh Rule ID | 60118 |
| Rule Description | Windows Workstation Logon Success |
| Rule Level | 3 |
| Logon Type | 2 — Interactive |
| Target Account | Windows-SOC-Endpoint |
| Source IP | 127.0.0.1 |
| Event Time | November 4, 2026, 11:16:55 PM (PHT) |
| Wazuh Alert Time | November 4, 2026, 11:16:58 PM (PHT) |
| Index | wazuh-alerts-4.x-2026.11.04 |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Nov 4, 2026, 11:16:55 PM | Windows Security | Successful interactive logon, Event Record ID 32672 |
| Nov 4, 2026, 11:16:58 PM | Wazuh | Corresponding Windows event ingested and evaluated under Rule 60118 |
| Dec 17, 2026, 10:03:19 PM | Windows Security | Separate successful interactive logon, Event Record ID 53249 |

The November 4 Wazuh alert timestamp follows the Windows event timestamp by approximately three seconds.

The December 17 event is a separate observation. No matching Wazuh record was established for that event during this investigation.

## 5. Investigation and Analysis

The investigation focused on verifying successful authentication activity and determining whether the available event details indicated suspicious behavior.

### Authentication Analysis

Both Windows records identified Event ID 4624, which indicates that a logon session was successfully created.

The recorded Logon Type was `2`, representing an interactive logon.

The target account was `Windows-SOC-Endpoint`, and the recorded workstation was `WINDOWS-SOC-EP`.

### Source Address Analysis

The recorded source address was `127.0.0.1`, the loopback address.

This indicates a local network context. It does not identify an external remote source or provide evidence of an external connection.

### Process Analysis

The recorded process was:

`C:\Windows\System32\svchost.exe`

The logon process was identified as `User32`, with `Negotiate` as the authentication package.

These details provide context for the authentication event but do not independently indicate malicious activity.

### SIEM Analysis

Wazuh successfully collected and evaluated the November 4 Windows authentication event.

The event triggered:

- Rule ID: `60118`
- Description: `Windows Workstation Logon Success`
- Rule Level: `3`
- Event Group: `authentication_success`

This demonstrates that Wazuh can ingest Windows Security authentication telemetry and generate a corresponding detection record.

The Wazuh rule level represents the detection rule's assigned level, not the final severity of an investigated security incident.

## 6. Severity Assessment

**Assigned Severity: Informational / Low**

The reviewed records show successful interactive authentication for the Windows lab account.

The available evidence does not establish unauthorized access, account compromise, or suspicious remote authentication.

A successful logon is not inherently malicious. Its security significance depends on additional context, including the user, source, timing, device, and surrounding authentication activity.

No incident escalation is warranted based solely on the available evidence.

## 7. Recommended Response

For successful authentication events, a SOC analyst should:

1. Verify that the account and authentication activity are expected.
2. Review the logon type and source address.
3. Examine surrounding failed and successful authentication events.
4. Correlate related Windows Security events when available.
5. Investigate unusual logon times, unexpected accounts, or unfamiliar source systems.
6. Escalate when additional evidence suggests unauthorized access or account compromise.

For this controlled lab investigation, no remediation was required based on the observed evidence.

## 8. Investigation Conclusion

The investigation successfully identified Windows Event ID 4624 and examined its authentication details.

The November 4 event was successfully collected and evaluated by Wazuh under Rule ID 60118. A separate December 17 event was also verified directly through Windows Event Viewer.

The evidence demonstrates successful interactive authentication monitoring across Windows Security Event Viewer and Wazuh.

No malicious activity or unauthorized access was established.

**Final Disposition: Informational — Successful Interactive Logon Observed.**

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-successful-logon.xml` | Sanitized Windows Event ID 4624 XML, Event Record ID 53249 |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) |
| `screenshots/11-windows-audit-policy.jpeg` | Windows audit policy configuration (shared evidence) |
| `screenshots/14-windows-successful-logon-event.jpeg` | Windows Event Viewer successful logon details |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-successful-logon-wazuh.json` | Sanitized Wazuh JSON record, Event Record ID 32672 |
| `screenshots/15-windows-successful-logon-wazuh-details.jpeg` | Wazuh event details showing successful authentication and detection metadata |

**Evidence Note:** The Windows XML and Wazuh JSON represent two separate successful logon events. Both are retained as independent observations and are not presented as a direct correlation.

Private agent IP addresses and the target account SID have been redacted from public evidence.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Valid Accounts | T1078 | Referenced by the Wazuh detection rule |

Wazuh Rule 60118 includes the MITRE ATT&CK mapping for Valid Accounts (T1078).

This mapping is retained as detection-rule metadata. The presence of a successful logon does not establish that an adversary used valid credentials.

No malicious ATT&CK technique was independently confirmed during this investigation.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows authentication monitoring
- Event ID 4624 investigation
- Interactive logon identification
- Logon type interpretation
- Authentication source analysis
- Wazuh SIEM event monitoring
- Security event correlation methodology
- JSON and XML evidence handling
- Security event documentation
- Severity assessment and incident disposition
