# Case 007 — Windows Account Deletion

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 007 |
| Case Name | Windows Account Deletion |
| Category | Windows Account Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4726 |
| Event Description | A user account was deleted |
| Event Record ID | 32746 |
| Wazuh Rule ID | 60111 |
| Wazuh Rule Level | 8 |
| Investigation Type | Windows Account Lifecycle Analysis |
| Status | Historical Windows Telemetry and Wazuh Evidence Collected |
| Disposition | Historical Lab Activity — No Malicious Activity Established |

## 2. Executive Summary

This case study examines Windows user account deletion activity using Windows Security Event ID 4726 and Wazuh SIEM monitoring.

A historical Windows Security event recorded the deletion of a local user account named `SOC-LabUser` from the Windows endpoint.

The event identified `Windows-SOC-Endpoint` as the account responsible for performing the deletion.

Wazuh collected the event through its Windows EventChannel integration and evaluated it under Rule ID 60111, titled **User account disabled or deleted**, with a rule level of 8.

The investigation also examined preceding account management and administrative group modification events involving the same account.

The historical November 4 event sequence documented:

- Creation of `SOC-LabUser` under Event ID 4720.
- Addition to the local Administrators group under Event ID 4732.
- Removal from the Administrators group under Event ID 4733.
- Deletion of the account under Event ID 4726.

All four records contain the same affected account SID ending in `1002`, the same initiating account, and the same subject Logon ID `0xf41c7`.

This sequence demonstrates how a SOC analyst can reconstruct an account lifecycle by correlating multiple Windows Security events and examining their corresponding Wazuh detection records.

## 3. Detection Details

### Windows Security Event

The following Windows Security event fields were preserved in the Wazuh-collected EventChannel record.

| Field | Value |
|---|---|
| Event ID | 4726 |
| Event Record ID | 32746 |
| Event Description | A user account was deleted |
| Log Name | Security |
| Provider | Microsoft-Windows-Security-Auditing |
| Computer | Windows-SOC-EP |
| Subject Account | Windows-SOC-Endpoint |
| Deleted Account | SOC-LabUser |
| Account Domain | Windows-SOC-EP |
| Subject Logon ID | 0xf41c7 |
| Event Time (UTC) | November 4, 2026, 15:23:26.538 |
| Event Time (PHT) | November 4, 2026, 11:23:26 PM |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Event ID | 4726 |
| Event Record ID | 32746 |
| Wazuh Rule ID | 60111 |
| Rule Description | User account disabled or deleted |
| Rule Level | 8 |
| Rule Groups | windows, windows_security, adduser, account_changed |
| Event Timestamp (PHT) | November 4, 2026, 11:23:26 PM |
| Wazuh Alert Timestamp (PHT) | November 4, 2026, 11:23:28 PM |
| Index | wazuh-alerts-4.x-2026.11.04 |
| Wazuh Alert ID | T4sop6EBniZ1RC4Sfg_o |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Nov 4, 2026, 11:23:19 PM | Windows Security telemetry | Event ID 4720 — SOC-LabUser account created |
| Nov 4, 2026, 11:23:21 PM | Wazuh | Account creation evaluated under Rule ID 60109 |
| Nov 4, 2026, 11:23:20 PM | Windows Security telemetry | Event ID 4732 — Account added to Administrators |
| Nov 4, 2026, 11:23:22 PM | Wazuh | Group modification evaluated under Rule ID 60154 |
| Nov 4, 2026, 11:23:23 PM | Windows Security telemetry | Event ID 4733 — Account removed from Administrators |
| Nov 4, 2026, 11:23:25 PM | Wazuh | Group removal evaluated under Rule ID 60154 |
| Nov 4, 2026, 11:23:26 PM | Windows Security telemetry | Event ID 4726 — SOC-LabUser account deleted |
| Nov 4, 2026, 11:23:28 PM | Wazuh | Account deletion evaluated under Rule ID 60111 |

The historical records show a complete account lifecycle within approximately 6.6 seconds, from account creation to deletion.

The administrative group membership was added and subsequently removed before the account was deleted.

Wazuh evaluated each event shortly after its original Windows event timestamp.

## 5. Investigation and Analysis

The investigation focused on identifying the deleted account, determining which account initiated the deletion, and reconstructing the sequence of account management activities that preceded it.

### Account Deletion Analysis

The Event ID 4726 record contained:

| Field | Value |
|---|---|
| Initiating Account | Windows-SOC-Endpoint |
| Deleted Account | SOC-LabUser |
| Account Domain | Windows-SOC-EP |
| Subject Logon ID | 0xf41c7 |
| Computer | Windows-SOC-EP |
| Event Record ID | 32746 |

The event's `TargetUserName` field identified the deleted account as `SOC-LabUser`.

The `TargetSid` matched the account SID ending in `1002` from the preceding November 4 account creation and administrative group modification events.

This establishes a consistent identity across the historical account lifecycle.

### Account Lifecycle Correlation

The investigation identified four related historical Windows Security events:

| Event ID | Record ID | Activity |
|---|---:|---|
| 4720 | 32734 | Account creation |
| 4732 | 32740 | Added to Administrators |
| 4733 | 32744 | Removed from Administrators |
| 4726 | 32746 | Account deletion |

All four records involved:

- The same affected account SID ending in `1002`.
- The same initiating account: `Windows-SOC-Endpoint`.
- The same subject Logon ID: `0xf41c7`.
- The same computer: `Windows-SOC-EP`.

This correlation demonstrates that the events belong to the same historical account lifecycle rather than unrelated events involving similarly named accounts.

### Administrative Privilege Analysis

Before deletion, the historical account was added to the built-in Administrators group.

The subsequent Event ID 4733 documented its removal from that group.

This indicates that the account's administrative group membership was removed before the account itself was deleted.

The sequence is security-relevant because it demonstrates two distinct operations:

1. Modification of privileged group membership.
2. Removal of the user account from the endpoint.

Both operations should be monitored independently by a SOC analyst.

### Wazuh Detection Analysis

Wazuh evaluated the deletion event under:

- Rule ID: 60111
- Description: User account disabled or deleted
- Rule Level: 8
- Detection Groups: windows, windows_security, adduser, account_changed

The detection rule also contained the following MITRE ATT&CK mappings:

- T1098 — Account Manipulation.
- T1531 — Account Access Removal.

The rule level represents the configured detection priority and should not automatically be interpreted as the severity of a confirmed incident.

The MITRE mappings are retained as detection-rule metadata and do not independently establish adversarial activity.

### Account Deletion Security Implications

Unauthorized account deletion can affect system availability, access management, and administrative operations.

Potential concerns include:

- Removal of legitimate user access.
- Disruption of authorized administrative operations.
- Destruction of an account used for persistence.
- Removal of accounts associated with services or scheduled tasks.
- Attempts to disrupt incident investigation.

The significance of an account deletion depends on authorization, account purpose, surrounding activity, and the operational impact.

## 6. Severity Assessment

**Assigned Severity: Informational / Low — Account Lifecycle Modification**

The deletion event is security-relevant because it permanently removes a local user account.

However, the historical sequence demonstrates an account creation, temporary administrative group membership, privilege removal, and subsequent deletion.

The available evidence establishes the account lifecycle but does not establish malicious intent or unauthorized deletion.

The Wazuh Rule Level 8 is detection metadata and does not automatically determine the incident severity.

No evidence of malicious activity or unauthorized account removal was established.

## 7. Recommended Response

For unexpected Windows account deletion events, a SOC analyst should:

1. Identify the account responsible for initiating the deletion.
2. Identify the deleted account and its intended purpose.
3. Verify whether the deletion was authorized.
4. Review preceding account creation and modification events.
5. Examine administrative group membership changes associated with the account.
6. Check for unusual authentication or privilege activity before deletion.
7. Assess the operational impact of the account removal.
8. Escalate suspicious or unauthorized deletion activity for further investigation.
9. Document the event and preserve the relevant Windows Security and SIEM records.

For this historical investigation, the preceding Event ID 4720, 4732, and 4733 records provide additional context for understanding the account deletion.

## 8. Investigation Conclusion

The investigation identified a historical Windows account deletion through Event ID 4726.

The event recorded the deletion of `SOC-LabUser` by `Windows-SOC-Endpoint` on the Windows endpoint.

Wazuh successfully collected and evaluated the event under Rule ID 60111 with a detection level of 8.

The investigation correlated the deletion event with three preceding Windows Security events involving the same account SID, initiating account, and Logon ID.

The reconstructed sequence demonstrated account creation, addition to the Administrators group, removal from the Administrators group, and eventual account deletion.

This case demonstrates the importance of monitoring account deletion events and correlating them with preceding account management and privilege modification activity.

No malicious activity or unauthorized account deletion was established.

**Final Disposition: Historical Lab Activity — No Malicious Activity Established.**

## 9. Evidence Collected

### Windows Security Telemetry

| Evidence | Description |
|---|---|
| Windows Security fields in Wazuh JSON | Event ID 4726, Event Record ID 32746, including the original EventChannel data and embedded event message |
| `evidence/windows-account-deletion.xml` | Original November 4 Windows XML to be retrieved during the next Windows evidence session |
| `screenshots/23-windows-account-deletion-event.jpeg` | Original November 4 Windows Event Viewer screenshot to be captured during the next Windows evidence session |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-account-deletion-wazuh.json` | Sanitized historical Wazuh JSON record, Event Record ID 32746 |
| `screenshots/24-windows-account-deletion-wazuh-details.jpeg` | Historical Wazuh account deletion event details |

**Evidence Note:** The Wazuh JSON contains the Windows EventChannel fields, original Windows event timestamp, Event Record ID, and embedded event message. The standalone November 4 Windows XML and Event Viewer screenshot will be retrieved later for additional corroboration.

Private agent IP addresses and unique account SIDs have been redacted from public Wazuh evidence.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Account Manipulation | T1098 | Mapping supplied by the historical Wazuh detection rule |
| Account Access Removal | T1531 | Mapping supplied by the historical Wazuh detection rule |

Wazuh Rule 60111 includes the MITRE ATT&CK mappings for T1098 and T1531.

These mappings are retained as detection-rule metadata:

- T1098 is associated with the Persistence tactic.
- T1531 is associated with the Impact tactic.

The presence of these mappings does not independently establish adversarial account manipulation or account access removal.

The investigated sequence is documented as historical lab activity.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows account deletion investigation
- Event ID 4726 analysis
- Account lifecycle monitoring
- Account creation and deletion correlation
- Administrative group membership analysis
- Event Record ID comparison
- Logon ID correlation
- Wazuh SIEM event monitoring
- Wazuh rule and detection metadata analysis
- Historical event timeline reconstruction
- JSON and XML evidence handling
- MITRE ATT&CK framework awareness
- Incident severity assessment
- SOC investigation documentation
