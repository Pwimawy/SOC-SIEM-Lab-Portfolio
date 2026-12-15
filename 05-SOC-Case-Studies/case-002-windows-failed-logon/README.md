# Case 002 — Windows Failed Logon

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | SOC-002 |
| Investigation | Windows Failed Logon |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Endpoint | Windows-SOC-Endpoint |
| Computer Name | WINDOWS-SOC-EP |
| Log Source | Windows Security Event Log |
| Event ID | 4625 |
| Event Description | An account failed to log on |
| Logon Type | 2 — Interactive |
| Investigation Type | Authentication Failure Analysis |

## 2. Executive Summary

A failed interactive logon event was identified in the Windows Security Event Log of the monitored Windows endpoint.

Windows recorded Event ID 4625, indicating that an account failed to authenticate successfully. The event contained a failure reason indicating an unknown username or incorrect password.

The investigation focuses on examining the authentication failure, identifying the affected account, reviewing the associated event details, and evaluating the significance of the activity.

## 3. Detection Details

### Windows Security Event — Failed Logon

| Field | Value |
|---|---|
| Event ID | 4625 |
| Description | An account failed to log on |
| Event Level | Information |
| Keywords | Audit Failure |
| Account Name | Windows-SOC-Endpoint |
| Account Domain | WINDOWS-SOC-EP |
| Logon Type | 2 — Interactive |
| Failure Reason | Unknown user name or bad password |
| Status | 0xC000006D |
| Sub Status | 0xC000006A |
| Workstation Name | WINDOWS-SOC-EP |
| Source Network Address | 127.0.0.1 |
| Event Time | 2026-11-04 21:15:50 |

The event indicates an unsuccessful interactive authentication attempt. The substatus value `0xC000006A` is consistent with an incorrect password.

## 4. Event Timeline

| Timestamp | Event ID | Event | Observation |
|---|---:|---|---|
| 2026-11-04 21:15:50 | 4625 | Failed interactive logon | Windows recorded an authentication failure. |

Additional related events will be incorporated if identified during further investigation.

## 5. Investigation and Analysis

The Windows Security Event Log recorded an unsuccessful interactive logon attempt through Event ID 4625.

The event details established the following:

1. The authentication attempt was unsuccessful.
2. The logon type was 2, indicating an interactive logon.
3. Windows reported an unknown username or incorrect password as the failure reason.
4. The status and substatus values provide additional authentication failure context.
5. The recorded source network address was 127.0.0.1.

The event confirms an authentication failure but does not independently establish malicious activity or account compromise.

Further investigation should examine surrounding authentication events and determine whether the failed attempt was followed by a successful logon.

## 6. Severity Assessment

**Event Classification:** Authentication Failure

**Analyst Disposition:** Pending Contextual Review

A single failed logon event is not sufficient to establish malicious activity.

The event should be evaluated alongside authentication frequency, related successful logons, account activity, and other available endpoint telemetry.

The final analyst disposition and severity assessment will be documented after reviewing the complete supporting evidence.

## 7. Recommended Response

For a similar event in a production environment:

1. Identify the affected account and endpoint.
2. Review the failure reason and authentication details.
3. Check for repeated failed logon attempts involving the same account.
4. Correlate the event with surrounding successful and unsuccessful logons.
5. Investigate unusual source addresses or unexpected logon activity.
6. Escalate the investigation if repeated failures or other suspicious indicators are identified.

## 8. Investigation Conclusion

Windows Event ID 4625 successfully identified an unsuccessful interactive authentication attempt on the monitored Windows endpoint.

The recorded failure reason and status values provide evidence of an authentication failure consistent with an incorrect password.

The event requires contextual review before a final determination can be made regarding whether the activity was benign or suspicious.

Wazuh alert correlation and additional supporting evidence will be incorporated following the SIEM investigation.

## 9. Evidence

### Structured Evidence

- `evidence/windows-failed-logon.xml` — Original Windows Security Event ID 4625 XML record.
- `evidence/windows-failed-logon.json` — Corresponding Wazuh alert data, to be added after SIEM verification.

### Visual Evidence

Screenshots are maintained in the repository's central `screenshots/` directory.

- [10-windows-system-information.jpeg](../../screenshots/10-windows-system-information.jpeg) — Windows endpoint system information.
- [11-windows-audit-policy.jpeg](../../screenshots/11-windows-audit-policy.jpeg) — Windows logon audit policy configuration.
- [12-windows-failed-logon-event.jpeg](../../screenshots/12-windows-failed-logon-event.jpeg) — Event Viewer showing Event ID 4625 and its failure details.

## 10. MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1078 | Valid Accounts | No technique mapping assigned at this stage. A failed authentication event alone does not establish the use of valid accounts. |

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Authentication failure investigation
- Event ID interpretation
- Logon type identification
- Authentication status and substatus analysis
- Evidence collection and documentation
- Contextual severity assessment
- Security event investigation
