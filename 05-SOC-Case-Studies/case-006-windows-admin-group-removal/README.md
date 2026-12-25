# Case 006 — Windows Administrative Group Removal

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 006 |
| Case Name | Windows Administrative Group Removal |
| Category | Windows Privilege and Group Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4733 |
| Event Description | A member was removed from a security-enabled local group |
| Target Group | Administrators |
| Event Record ID | 32744 |
| Wazuh Rule ID | 60154 |
| Wazuh Rule Level | 12 |
| Investigation Type | Windows Security Event Analysis |
| Status | Historical Windows Telemetry and Wazuh Evidence Collected |
| Disposition | Historical Lab Activity — No Malicious Activity Established |

## 2. Executive Summary

This case study examines Windows administrative group membership removal using Windows Security Event ID 4733 and Wazuh SIEM monitoring.

A historical Windows Security event recorded the removal of a member from the built-in `Administrators` group on the Windows endpoint.

The event identified `Windows-SOC-Endpoint` as the initiating account and `Administrators` as the affected security-enabled local group.

The affected account was identified as `SOC-LabUser` through its Security Identifier (SID), which matched the account creation and group modification records examined in Cases 004 and 005.

Wazuh collected the event and evaluated it under Rule ID 60154, titled **Administrators Group Changed**, with a rule level of 12.

The historical November 4 group addition and removal events contain the same member SID, initiating account, target group, and subject Logon ID. They document a group membership addition followed by its removal approximately 3.4 seconds later.

This investigation demonstrates how a SOC analyst can monitor administrative group removal, examine privilege changes, and evaluate the relationship between multiple Windows security events.

## 3. Detection Details

### Windows Security Event

The following Windows Security event fields were preserved in the Wazuh-collected EventChannel record.

| Field | Value |
|---|---|
| Event ID | 4733 |
| Event Record ID | 32744 |
| Event Description | A member was removed from a security-enabled local group |
| Log Name | Security |
| Provider | Microsoft-Windows-Security-Auditing |
| Computer | Windows-SOC-EP |
| Subject Account | Windows-SOC-Endpoint |
| Removed Member | SOC-LabUser (identified by SID correlation) |
| Target Group | Administrators |
| Group Domain | Builtin |
| Group SID | S-1-5-32-544 |
| Subject Logon ID | 0xf41c7 |
| Event Time (UTC) | November 4, 2026, 15:23:23.513 |
| Event Time (PHT) | November 4, 2026, 11:23:23 PM |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Event ID | 4733 |
| Event Record ID | 32744 |
| Wazuh Rule ID | 60154 |
| Rule Description | Administrators Group Changed |
| Rule Level | 12 |
| Rule Groups | windows, windows_security, group_changed, win_group_changed |
| Event Timestamp (PHT) | November 4, 2026, 11:23:23 PM |
| Wazuh Alert Timestamp (PHT) | November 4, 2026, 11:23:25 PM |
| Index | wazuh-alerts-4.x-2026.11.04 |
| Wazuh Alert ID | TYsop6EBniZ1RC4Scw8y |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Nov 4, 2026, 11:23:20 PM | Windows Security telemetry | Event ID 4732 recorded under Event Record ID 32740 — member added |
| Nov 4, 2026, 11:23:22 PM | Wazuh | Group addition evaluated under Rule ID 60154 |
| Nov 4, 2026, 11:23:23 PM | Windows Security telemetry | Event ID 4733 recorded under Event Record ID 32744 — member removed |
| Nov 4, 2026, 11:23:25 PM | Wazuh | Group removal evaluated under Rule ID 60154 |

The Windows event timestamps show that the group addition and subsequent removal occurred approximately 3.4 seconds apart.

The Wazuh alert timestamps similarly show the two detections approximately 3.5 seconds apart.

Both events involved the same member SID, initiating account, target group, and subject Logon ID.

## 5. Investigation and Analysis

The investigation examined the removal of an account from the local Administrators group, the account responsible for the operation, and its relationship to the preceding group modification.

### Event Attribution

The Event ID 4733 record contained:

| Field | Value |
|---|---|
| Initiating Account | Windows-SOC-Endpoint |
| Removed Member | SOC-LabUser |
| Target Group | Administrators |
| Group Domain | Builtin |
| Computer | Windows-SOC-EP |
| Subject Logon ID | 0xf41c7 |

The event's `MemberName` field was recorded as `-`. However, its `MemberSid` matched the SID ending in `1002` recorded in the historical November 4 account creation event examined in Case 004.

This allowed the affected member to be identified as `SOC-LabUser` through cross-event SID correlation.

### Historical Group Modification Correlation

The preceding Event ID 4732 record, examined in Case 005, contained:

- Event Record ID: 32740
- Member SID suffix: 1002
- Subject Logon ID: 0xf41c7
- Target Group: Administrators
- Event Time: November 4, 2026, 11:23:20 PM

The subsequent Event ID 4733 record contained:

- Event Record ID: 32744
- Member SID suffix: 1002
- Subject Logon ID: 0xf41c7
- Target Group: Administrators
- Event Time: November 4, 2026, 11:23:23 PM

The shared account SID and Logon ID establish a consistent historical sequence:

1. `SOC-LabUser` was added to the Administrators group.
2. The same member was subsequently removed from the Administrators group.

This sequence demonstrates how an analyst can use multiple Windows Security events to reconstruct account privilege changes.

### Privilege Removal Analysis

Removing an account from the local Administrators group reduces its administrative privileges.

This can be an important security control because unnecessary administrative membership increases the potential impact of account compromise.

In this historical sequence, the removal occurred approximately 3.4 seconds after the addition. This indicates a short-lived group membership change in the recorded event sequence.

The timing alone does not establish why the membership was changed or whether the account performed any administrative operations during that interval.

### Wazuh Detection Analysis

Wazuh collected and evaluated the historical Event ID 4733 under:

- Rule ID: 60154
- Description: Administrators Group Changed
- Rule Level: 12
- Detection Groups: group_changed, win_group_changed

The rule included a MITRE ATT&CK mapping for T1484, Domain Policy Modification.

This mapping is retained as Wazuh rule metadata. It does not independently establish adversarial domain policy modification.

The Wazuh detection level represents the configured rule priority, not the final severity of the investigation.

## 6. Severity Assessment

**Assigned Severity: Informational / Low — Privilege Removal**

Removing an account from the local Administrators group generally reduces its local privileges and limits unnecessary administrative access.

The historical event is security-relevant because it records a change to privileged group membership.

The investigation found:

- A preceding group addition event.
- A subsequent group removal event.
- The same member SID in both events.
- The same initiating account and subject Logon ID.
- A short interval between the two changes.

The available evidence demonstrates a group modification sequence but does not establish malicious activity or unauthorized access.

## 7. Recommended Response

For unexpected administrative group removal events, a SOC analyst should:

1. Identify the account responsible for initiating the removal.
2. Identify the account removed from the security-enabled group.
3. Verify whether the removal was authorized.
4. Determine whether the account still requires administrative privileges.
5. Review preceding group modification and account management events.
6. Examine whether the removal was followed by suspicious authentication or account activity.
7. Investigate unauthorized removal of administrative or critical service accounts.
8. Document the change and update access records where appropriate.

For this historical investigation, the preceding Event ID 4732 provides the necessary context for understanding the group removal.

## 8. Investigation Conclusion

The investigation identified a historical Windows administrative group membership removal through Event ID 4733.

The event recorded `SOC-LabUser` being removed from the built-in `Administrators` group by `Windows-SOC-Endpoint`.

The affected account was identified through SID correlation with the historical November 4 account creation record from Case 004 and the preceding Event ID 4732 event from Case 005.

Wazuh successfully collected and evaluated the removal event under Rule ID 60154 with a detection level of 12.

The November 4 Events 4732 and 4733 document an addition followed by removal of the same member within the same recorded logon session.

The available evidence does not establish malicious intent or unauthorized activity.

**Final Disposition: Historical Lab Activity — No Malicious Activity Established.**

## 9. Evidence Collected

### Windows Security Telemetry

| Evidence | Description |
|---|---|
| Windows Security fields in Wazuh JSON | Event ID 4733, Event Record ID 32744, including original EventChannel data and embedded message |
| `evidence/windows-admin-group-removal.xml` | Original November 4 Windows XML to be retrieved during the next Windows evidence session |
| `screenshots/21-windows-admin-group-removal-event.jpeg` | Original November 4 Windows Event Viewer screenshot to be captured during the next Windows evidence session |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-admin-group-removal-wazuh.json` | Sanitized historical Wazuh JSON record, Event Record ID 32744 |
| `screenshots/22-windows-admin-group-removal-wazuh-details.jpeg` | Historical Wazuh administrative group removal details |

**Evidence Note:** The Wazuh JSON contains the Windows EventChannel fields, original Windows event timestamp, Event Record ID, and embedded event message. The standalone November 4 Windows XML and Event Viewer screenshot will be retrieved later for additional corroboration.

Private agent IP addresses and unique account SIDs have been redacted from public Wazuh evidence. The well-known Administrators group SID is retained.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Domain Policy Modification | T1484 | Mapping supplied by the historical Wazuh detection rule |

Wazuh Rule 60154 includes the MITRE ATT&CK mapping for T1484, associated with Defense Evasion and Privilege Escalation.

This mapping is retained as detection-rule metadata. The presence of the mapping does not independently establish adversarial domain policy modification or malicious activity.

The investigation focuses on the observed local Administrators group removal and its relationship to the preceding addition event.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows administrative group monitoring
- Event ID 4733 investigation
- Local Administrators group analysis
- Privilege removal monitoring
- Account attribution and SID correlation
- Windows Security EventChannel interpretation
- Historical SIEM event analysis
- Multi-event timeline reconstruction
- Wazuh rule and alert analysis
- JSON and XML evidence handling
- MITRE ATT&CK framework awareness
- Incident severity assessment
- SOC investigation documentation
