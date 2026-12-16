# Case 002 — Windows Failed Logon

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | SOC-002 |
| Case Name | Windows Failed Logon |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Monitored Endpoint | Windows-SOC-Endpoint |
| Computer Name | WINDOWS-SOC-EP |
| Log Source | Windows Security Event Log |
| Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Wazuh Rule Level | 5 |
| Investigation Type | Authentication Failure Analysis |
| Analyst Disposition | Single Failed Authentication — Further Context Required |

## 2. Executive Summary

A failed interactive logon attempt was recorded on the Windows endpoint and successfully collected by the Wazuh SIEM.

Windows Security Event ID 4625 identified an unsuccessful authentication attempt involving the account `Windows-SOC-Endpoint`.

The event indicated an incorrect password, with status code `0xC000006D` and substatus `0xC000006A`. The source network address was `127.0.0.1`, indicating a local loopback address rather than a remote network source.

Wazuh generated Rule ID 60122, titled **Logon Failure - Unknown user or bad password**, with a rule level of 5.

The available evidence confirms one failed authentication event. It does not independently establish malicious activity, repeated password guessing, or successful account compromise.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4625 |
| Event Description | An account failed to log on |
| Audit Result | Audit Failure |
| Event Time (UTC) | 2026-11-04 13:15:50.513 |
| Event Time (Philippine Time) | 2026-11-04 21:15:50 |
| Logon Type | 2 — Interactive |
| Target Account | Windows-SOC-Endpoint |
| Failure Reason | Unknown user name or bad password |
| Status | 0xC000006D |
| SubStatus | 0xC000006A |
| Source Address | 127.0.0.1 |
| Workstation | WINDOWS-SOC-EP |
| Authentication Package | Negotiate |
| Logon Process | User32 |
| Process | C:\Windows\System32\svchost.exe |

### Wazuh Detection

| Field | Value |
|---|---|
| Rule ID | 60122 |
| Rule Description | Logon Failure - Unknown user or bad password |
| Rule Level | 5 |
| Agent | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Detection Group | windows, windows_security, authentication_failed |
| Fired Times | 1 |
| Wazuh Alert Time (UTC) | 2026-11-04 13:16:18.617 |

## 4. Event Timeline

| Time (UTC) | Event |
|---|---|
| 13:15:50.513 | Windows generated Security Event ID 4625 following a failed interactive logon attempt. |
| 13:16:18.617 | Wazuh generated Rule 60122 for the failed authentication event. |

The Wazuh alert timestamp is approximately 28 seconds after the original Windows event timestamp.

## 5. Investigation and Analysis

The investigation compared the original Windows Security event with the corresponding Wazuh alert.

### Authentication Analysis

The event recorded Logon Type 2, indicating an interactive logon attempt.

The failure status codes provide additional context:

- `0xC000006D` — Logon failure.
- `0xC000006A` — Incorrect password.

The event therefore indicates an unsuccessful authentication attempt associated with an incorrect password.

### Source Analysis

The recorded source address was `127.0.0.1`, the localhost loopback address.

This is consistent with a locally originated authentication request. It does not identify a remote external source.

### Process Analysis

The recorded caller process was:

`C:\Windows\System32\svchost.exe`

The event identifies the process involved in the authentication request. Its presence alone does not establish malicious process activity.

### SIEM Correlation

Wazuh successfully collected the Windows Security event and generated Rule ID 60122.

The Wazuh alert contained the same Event ID, account context, logon type, failure status codes, and source address as the original Windows event.

The `firedtimes` value was 1, indicating one occurrence for this alert rule in the supplied record.

No additional evidence in this case establishes a repeated authentication pattern or successful compromise.

## 6. Severity Assessment

**Analyst-Assessed Severity: Low**

| Assessment Factor | Finding |
|---|---|
| Authentication Result | Failed |
| Number of Observed Alerts | 1 |
| Source Address | Localhost (127.0.0.1) |
| Logon Type | Interactive |
| Successful Authentication | Not established by this event |
| Repeated Failure Pattern | Not established |
| Confirmed Compromise | No evidence |
| Overall Assessment | Low — Further Context Required |

Wazuh Rule Level 5 represents the detection rule's severity level. It should not be treated as the final incident severity.

A single failed authentication event is not sufficient to establish an attack.

## 7. Recommended Response

For a production environment, the following investigative steps would be appropriate:

1. Review surrounding Windows Security events for related Event ID 4625 failures.
2. Check for Event ID 4624 successful logons involving the same account.
3. Determine whether the attempted authentication was expected or associated with a legitimate local application or service.
4. Investigate additional authentication failures if they occur.
5. Review relevant process and account activity if suspicious behavior is identified.
6. Preserve the original Windows and Wazuh event records for further investigation.

No account lockout, endpoint isolation, or disruptive containment action is justified solely by the evidence in this case.

## 8. Investigation Conclusion

The investigation confirmed that Windows generated Event ID 4625 and that Wazuh successfully collected and classified the event under Rule ID 60122.

The event represented one unsuccessful interactive logon attempt involving an incorrect password. The recorded source address was localhost.

The available evidence does not establish malicious intent, repeated password guessing, or successful account compromise.

**Final Disposition:** Single Failed Authentication — Low Severity, Further Context Required.

Additional surrounding authentication events and endpoint activity would be required to determine whether this event was associated with normal system behavior or suspicious activity.

## 9. Evidence Collected

### Windows Endpoint Evidence

| Evidence | File |
|---|---|
| Windows System Information | `10-windows-system-information.jpeg` |
| Windows Audit Policy | `11-windows-audit-policy.jpeg` |
| Windows Event ID 4625 Details | `12-windows-failed-logon-event.jpeg` |
| Original Windows Event XML (Sanitized) | `evidence/windows-failed-logon.xml` |

### Wazuh SIEM Evidence

| Evidence | File |
|---|---|
| Wazuh Event Details | `13-windows-failed-logon-wazuh-details.jpeg` |
| Wazuh Alert JSON (Sanitized) | `evidence/windows-failed-logon-wazuh.json` |

### Screenshot References

- [Windows System Information](../../screenshots/10-windows-system-information.jpeg)
- [Windows Audit Policy](../../screenshots/11-windows-audit-policy.jpeg)
- [Windows Failed Logon Event](../../screenshots/12-windows-failed-logon-event.jpeg)
- [Wazuh Failed Logon Alert Details](../../screenshots/13-windows-failed-logon-wazuh-details.jpeg)

## 10. MITRE ATT&CK Mapping

The supplied Wazuh alert included a mapping to T1531 — Account Access Removal.

However, the observed event represents a failed interactive logon caused by an incorrect password. The evidence does not demonstrate account access removal.

Therefore, T1531 is not adopted as the ATT&CK classification for this investigation.

No MITRE ATT&CK technique is assigned to this case based solely on the available evidence.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Event ID 4625 investigation
- Authentication failure analysis
- Windows audit policy verification
- Wazuh SIEM monitoring and alert investigation
- Event correlation between endpoint and SIEM
- Timestamp comparison and timeline construction
- Authentication status and substatus interpretation
- Source address and logon type analysis
- Evidence preservation and documentation
- Analyst severity assessment
- MITRE ATT&CK mapping validation

---

**Environment:** Personal Home SOC Lab  
**Tools:** Wazuh SIEM, Windows 11, Parrot Security OS, KVM/QEMU  
**Case Status:** Investigation Documented  
**Disclaimer:** This investigation was conducted in an isolated home lab environment using controlled lab systems. Findings are based on the collected event records and available telemetry.
