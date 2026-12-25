# Case 005 — Windows Administrative Group Modification

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 005 |
| Case Name | Windows Administrative Group Modification |
| Category | Windows Privilege and Group Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4732 |
| Event Description | A member was added to a security-enabled local group |
| Target Group | Administrators |
| Event Record ID | 32740 |
| Wazuh Rule ID | 60154 |
| Wazuh Rule Level | 12 |
| Investigation Type | Windows Security Event Analysis |
| Status | Historical Windows Telemetry and Wazuh Evidence Collected |
| Disposition | Historical Lab Activity — No Malicious Activity Established |

## 2. Executive Summary

This case study examines Windows administrative group membership changes using Windows Security Event ID 4732 and Wazuh SIEM monitoring.

A historical Windows Security event recorded the addition of a member to the built-in `Administrators` group on the Windows endpoint.

The event identified `Windows-SOC-Endpoint` as the initiating account and the `Administrators` group as the target. The affected account was identified as `SOC-LabUser` through its Security Identifier (SID), which matched the account created in the November 4 account creation record examined in Case 004.

Wazuh collected the Windows event and evaluated it under Rule ID 60154, titled **Administrators Group Changed**, with a rule level of 12.

A subsequent historical Event ID 4733, examined in Case 006, recorded the removal of the same member from the same group under the same subject Logon ID.

Together, these records demonstrate how Windows account privilege changes can be monitored and investigated through endpoint security telemetry and SIEM detection.

## 3. Detection Details

### Windows Security Event

The following Windows Security event fields were preserved in the Wazuh-collected EventChannel record.

| Field | Value |
|---|---|
| Event ID | 4732 |
| Event Record ID | 32740 |
| Event Description | A member was added to a security-enabled local group |
| Log Name | Security |
| Provider | Microsoft-Windows-Security-Auditing |
| Computer | Windows-SOC-EP |
| Subject Account | Windows-SOC-Endpoint |
| Member Account | SOC-LabUser (identified by SID correlation) |
| Target Group | Administrators |
| Group Domain | Builtin |
| Group SID | S-1-5-32-544 |
| Subject Logon ID | 0xf41c7 |
| Event Time (UTC) | November 4, 2026, 15:23:20.112 |
| Event Time (PHT) | November 4, 2026, 11:23:20 PM |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Event ID | 4732 |
| Event Record ID | 32740 |
| Wazuh Rule ID | 60154 |
| Rule Description | Administrators Group Changed |
| Rule Level | 12 |
| Rule Groups | windows, windows_security, group_changed, win_group_changed |
| Event Timestamp (PHT) | November 4, 2026, 11:23:20 PM |
| Wazuh Alert Timestamp (PHT) | November 4, 2026, 11:23:22 PM |
| Index | wazuh-alerts-4.x-2026.11.04 |
| Wazuh Alert ID | Sosop6EBniZ1RC4SYw-N |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Nov 4, 2026, 11:23:19 PM | Windows account creation telemetry | Historical SOC-LabUser account creation recorded in Case 004 |
| Nov 4, 2026, 11:23:20 PM | Windows Security telemetry | Event ID 4732 recorded under Event Record ID 32740 |
| Nov 4, 2026, 11:23:22 PM | Wazuh | Event evaluated under Rule ID 60154 |
| Nov 4, 2026, 11:23:23 PM | Windows Security telemetry | Subsequent Event ID 4733 recorded under Event Record ID 32744 |

The Wazuh alert was generated approximately 2.31 seconds after the Windows event timestamp.

The sequence shows that the historical account creation, group addition, and subsequent group removal occurred within a short period.

## 5. Investigation and Analysis

The investigation examined the administrative group modification, initiating account, affected member, and security implications of adding a user to the local Administrators group.

### Event Attribution

The Event ID 4732 record contained the following information:

| Field | Value |
|---|---|
| Initiating Account | Windows-SOC-Endpoint |
| Affected Member | SOC-LabUser |
| Target Group | Administrators |
| Group Domain | Builtin |
| Computer | Windows-SOC-EP |
| Subject Logon ID | 0xf41c7 |

The event's `MemberName` field was recorded as `-`. However, its `MemberSid` matched the `SOC-LabUser` account SID ending in `1002` recorded in the November 4 account creation event examined in Case 004.

This cross-event SID comparison identifies the affected account without relying solely on the displayed account name.

### Privilege Modification Analysis

The built-in Administrators group provides elevated local privileges.

Adding an account to this group can grant it administrative access to the Windows endpoint.

Potential security implications include:

- Access to protected system resources.
- Ability to modify system and security configurations.
- Ability to install or remove software.
- Ability to manage other local accounts.
- Increased impact if the affected account becomes compromised.

Unexpected additions to privileged groups should therefore be investigated to establish authorization and business purpose.

### Related Group Removal Event

The historical Event ID 4733 record examined in Case 006 contained:

- Event Record ID: 32744
- Member SID suffix: 1002
- Subject Logon ID: 0xf41c7
- Target Group: Administrators
- Event Time: November 4, 2026, 11:23:23 PM

The same member SID, initiating account, target group, and subject Logon ID appear in both historical Wazuh event records.

This demonstrates a group addition followed by a subsequent removal within the same recorded logon session.

### Wazuh Detection Analysis

Wazuh evaluated the account addition under:

- Rule ID: 60154
- Description: Administrators Group Changed
- Rule Level: 12
- Detection Groups: group_changed, win_group_changed

The rule included a MITRE ATT&CK mapping for T1484, Domain Policy Modification.

This mapping is retained as Wazuh rule metadata. It does not independently establish adversarial domain policy modification or malicious activity.

The Wazuh rule level represents the configured detection priority, not the final severity of an investigated incident.

## 6. Severity Assessment

**Assigned Severity: Moderate — Privilege Modification**

Adding an account to the local Administrators group is security-relevant because it grants elevated local privileges.

The potential impact depends on:

- Whether the membership change was authorized.
- The identity and purpose of the affected account.
- Whether the account was subsequently used for administrative operations.
- Whether additional suspicious activity occurred.

The historical event was followed shortly by an Event ID 4733 removal involving the same member SID and logon session.

The available evidence demonstrates the group modification sequence but does not independently establish malicious intent or unauthorized access.

## 7. Recommended Response

For unexpected administrative group membership changes, a SOC analyst should:

1. Identify the account responsible for initiating the modification.
2. Identify the account added to the security-enabled group.
3. Verify whether the membership change was authorized.
4. Review the target group's privileges and potential security impact.
5. Examine related account creation and authentication events.
6. Investigate subsequent administrative activity by the affected account.
7. Remove unauthorized group membership through an approved administrative process.
8. Document the event, supporting evidence, and final disposition.

For this historical investigation, the subsequent Event ID 4733 provides evidence that the same member was later removed from the Administrators group.

## 8. Investigation Conclusion

The investigation identified a historical Windows administrative group membership addition through Event ID 4732.

The event recorded `SOC-LabUser` being added to the built-in `Administrators` group by `Windows-SOC-Endpoint`.

The affected account was identified through SID correlation with the November 4 account creation evidence in Case 004.

Wazuh successfully collected and evaluated the event under Rule ID 60154 with a detection level of 12.

The subsequent historical Event ID 4733, examined in Case 006, involved the same member SID, target group, initiating account, and Logon ID.

The two events demonstrate a historical privilege modification followed by removal. No malicious activity or unauthorized access was independently established.

**Final Disposition: Historical Lab Activity — No Malicious Activity Established.**

## 9. Evidence Collected

### Windows Security Telemetry

| Evidence | Description |
|---|---|
| Windows Security fields in Wazuh JSON | Event ID 4732, Event Record ID 32740, including the original EventChannel data and message |
| `evidence/windows-admin-group-modification.xml` | Original Windows XML to be retrieved during the next Windows evidence session |
| `screenshots/19-windows-admin-group-modification-event.jpeg` | Original November 4 Windows Event Viewer screenshot to be captured during the next Windows evidence session |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-admin-group-modification-wazuh.json` | Sanitized historical Wazuh JSON record, Event Record ID 32740 |
| `screenshots/20-windows-admin-group-modification-wazuh-details.jpeg` | Historical Wazuh administrative group modification details |

**Evidence Note:** The Wazuh JSON contains the Windows EventChannel fields, original Windows event timestamp, Event Record ID, and embedded event message. The standalone November 4 Windows XML and Event Viewer screenshot will be retrieved later for additional corroboration.

Private agent IP addresses and unique account SIDs have been redacted from public Wazuh evidence. The well-known Administrators group SID is retained.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Domain Policy Modification | T1484 | Mapping supplied by the historical Wazuh detection rule |

Wazuh Rule 60154 includes the MITRE ATT&CK mapping for T1484, associated with Defense Evasion and Privilege Escalation.

This mapping is retained as detection-rule metadata. It does not independently establish adversarial domain policy modification or malicious activity.

The investigation documents the observed local Administrators group modification and its subsequent removal.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows administrative group monitoring
- Event ID 4732 investigation
- Local Administrators group analysis
- Privilege modification monitoring
- Account attribution and SID correlation
- Windows Security EventChannel interpretation
- Historical SIEM event analysis
- Multi-event timeline construction
- Wazuh rule and alert analysis
- JSON and XML evidence handling
- MITRE ATT&CK framework awareness
- Incident severity assessment
- SOC investigation documentation
