# Case 006 — Windows Administrative Group Removal

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 006 |
| Case Name | Windows Administrative Group Removal |
| Category | Windows Security Group Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4733 |
| Event Description | A member was removed from a security-enabled local group |
| Investigation Focus | Removal of a member from the local Administrators group |
| Status | Documentation Prepared — Evidence Collection Pending |

## 2. Executive Summary

This case study examines Windows local security-group membership removal, focusing on Event ID 4733. The event is generated when a member is removed from a security-enabled local group.

The investigation will identify the account that performed the removal, the member whose access was changed, and the affected group. The primary focus is the local Administrators group, where membership removal can represent routine access cleanup, an approved privilege reduction, or an unexpected change that affects system administration.

The event will be reviewed in Windows Security logs and, where available, in Wazuh. The final assessment will be based on the actual event details and the authorization context. No Wazuh rule ID or detection level will be assumed in advance.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4733 |
| Event Description | A member was removed from a security-enabled local group |
| Log Name | Security |
| Audit Subcategory | Security Group Management — Success |
| Computer | To be verified |
| Initiating Account | To be collected from Subject fields |
| Removed Member | To be collected from Member fields |
| Target Group | To be collected from Group fields |
| Event Record ID | To be collected |
| Timestamp | To be collected |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name / ID | To be verified |
| Manager | To be verified |
| Event ID | 4733 |
| Wazuh Rule ID | To be verified |
| Rule Description / Level | To be verified |
| Event and Alert Timestamps | To be collected |
| Alert Index / ID | To be collected |

## 4. Event Timeline

| Date and Time | Source | Observation |
|---|---|---|
| To be collected | Windows Endpoint | Controlled local group membership removal |
| To be collected | Windows Security | Event ID 4733 recorded |
| To be collected | Wazuh SIEM | Event collection and detection status verified |

The event and SIEM timestamps will be compared. A direct correlation will only be claimed when the event fields, endpoint, and timing support it.

## 5. Investigation and Analysis

### Initiating Account

Identify the Subject account responsible for the membership removal. Establish whether it was expected to perform this administrative action.

### Removed Member and Target Group

Review the Member and Group fields to identify exactly which account lost membership and which local group was affected. Confirm whether the event concerns the local Administrators group or another security-enabled local group.

### Security Significance

Removing an account from a privileged group can be a legitimate least-privilege or offboarding action. It can also be suspicious if performed without authorization, unexpectedly, or as part of an attempt to disrupt administration or conceal prior activity. Interpret the event in the context of related account and authentication activity.

### SIEM Analysis

Determine whether Wazuh ingested the event and whether it generated an alert. Record the actual Wazuh rule ID, description, level, timestamps, and alert identifier. Do not treat the absence of an alert as proof that the Windows event was not collected.

## 6. Severity Assessment

**Initial Assessment: Pending Evidence and Authorization Review**

A group membership removal is not inherently malicious. Severity depends on the target group, the removed member's role, the initiating account, authorization, and operational impact. Removal from a high-privilege group may be significant, but the context must be established before assigning incident severity.

## 7. Recommended Response

1. Identify the initiating account, removed member, and affected group.
2. Confirm whether the membership change was approved.
3. Review change records or administrative activity where available.
4. Determine whether the removal was part of routine access cleanup or incident response.
5. Investigate unexpected removals from critical groups.
6. Restore membership only through an approved process if the removal was unauthorized and access is required.
7. Preserve the event and associated SIEM evidence.

## 8. Investigation Conclusion

This investigation will assess a Windows local security-group membership removal using Event ID 4733. The event provides the account and group context needed to determine what membership changed and who initiated the operation.

The final disposition will be completed after examining the original Windows event and Wazuh collection results. The investigation will not infer malicious intent from the event ID alone.

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-admin-group-removal.xml` | Sanitized Event ID 4733 XML | Pending collection |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) | Existing |
| `screenshots/19-windows-security-group-management-audit-policy.jpeg` | Security Group Management success-audit setting (shared with Case 005) | Planned |
| `screenshots/22-windows-admin-group-removal-event.jpeg` | Event Viewer details for Event ID 4733 | Planned |

### Wazuh Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-admin-group-removal-wazuh.json` | Sanitized Wazuh event or alert JSON | Pending collection |
| `screenshots/23-windows-admin-group-removal-wazuh-details.jpeg` | Wazuh event and detection details | Planned |

Private endpoint IP addresses and unique account/group SIDs will be reviewed and sanitized before publication. Reuse the Case 005 audit-policy screenshot if the configuration has not changed.

## 10. MITRE ATT&CK Mapping

No adversary technique is confirmed by Event ID 4733 alone. Depending on context, unauthorized group changes may be relevant to account manipulation or impact-related activity, but any mapping must be justified by the evidence.

Any MITRE mapping included by a Wazuh rule will be recorded as rule metadata and assessed separately from the investigation's conclusion.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Security Group Management auditing
- Event ID 4733 investigation
- Local group membership analysis
- Privileged access review
- Administrative change attribution
- Wazuh SIEM monitoring
- Windows event and JSON evidence handling
- Event timeline construction
- Severity assessment and incident documentation

**Reference:** [Microsoft Learn — Event 4733](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4733) and [Audit Security Group Management](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-security-group-management).
