# Case 007 — Windows Account Deletion

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 007 |
| Case Name | Windows Account Deletion |
| Category | Windows User Account Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4726 |
| Event Description | A user account was deleted |
| Audit Subcategory | User Account Management — Success |
| Status | Documentation Prepared — Evidence Collection Pending |

## 2. Executive Summary

This case study examines Windows user account deletion activity using Security Event ID 4726 and Wazuh SIEM monitoring.

The investigation will identify the account that initiated the deletion and the user account that was deleted. Account deletion may be part of routine offboarding or lab cleanup, but unexpected deletion can disrupt operations, remove access, or be associated with attempts to alter or conceal account activity.

The event will be examined in Windows Security logs and Wazuh. The investigation will establish whether the event was collected, whether a detection was generated, and whether the deletion was consistent with the expected lab activity. The final disposition will be based on collected evidence rather than assumptions.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4726 |
| Event Description | A user account was deleted |
| Log Name | Security |
| Audit Subcategory | User Account Management — Success |
| Computer | To be verified |
| Deleting Account | To be collected from Subject fields |
| Deleted Account | To be collected from Target fields |
| Target Domain | To be collected |
| Event Record ID | To be collected |
| Timestamp | To be collected |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name / ID | To be verified |
| Manager | To be verified |
| Event ID | 4726 |
| Wazuh Rule ID | To be verified |
| Rule Description / Level | To be verified |
| Event and Alert Timestamps | To be collected |
| Alert Index / ID | To be collected |

## 4. Event Timeline

| Date and Time | Source | Observation |
|---|---|---|
| To be collected | Windows Endpoint | Controlled user account deletion or historical deletion event identified |
| To be collected | Windows Security | Event ID 4726 recorded |
| To be collected | Wazuh SIEM | Event collection and detection status verified |

The Windows event time and Wazuh alert time will be recorded separately and compared where a corresponding SIEM record exists.

## 5. Investigation and Analysis

### Deletion Attribution

Review the Subject fields to identify the account that requested the deletion. Review the Target fields to identify the account that was deleted. Distinguish the initiating administrator from the deleted user.

### Account and Endpoint Context

Confirm the computer and account domain recorded in the event. Determine whether the deleted account was a standard user, service account, or another account type based on available evidence. Do not infer account purpose from the name alone.

### Security Significance

Account deletion is a normal administrative action during offboarding or lab cleanup. It may be suspicious when it is unexpected, performed by an unauthorized account, or associated with other signs of account compromise or defense evasion. Review related events such as account creation, group membership changes, logons, and account changes when available.

### SIEM Analysis

Verify whether Wazuh collected Event ID 4726. Record the actual rule ID and level only if present. If the event was indexed without generating an alert, document it as collected telemetry rather than as a detection.

## 6. Severity Assessment

**Initial Assessment: Pending Evidence and Authorization Review**

The event alone does not establish malicious intent. Severity depends on which account was deleted, who initiated the action, whether the deletion was authorized, and its effect on users or services. Unexpected deletion of a privileged or operational account may require escalation.

## 7. Recommended Response

1. Identify the deleting account and deleted account from the event.
2. Verify whether the deletion was authorized and expected.
3. Determine the deleted account's purpose and privilege level.
4. Review preceding account creation, authentication, and group membership events.
5. Check for related deletions or other suspicious administrative activity.
6. Follow approved recovery procedures if an account was deleted without authorization.
7. Preserve the original event and related Wazuh evidence.

## 8. Investigation Conclusion

This case study will assess a Windows user account deletion using Event ID 4726. The investigation will document the initiating account, deleted account, endpoint, and the SIEM's collection and detection results.

The final conclusion will distinguish authorized account lifecycle management from unexplained or unauthorized deletion. No compromise or malicious intent will be claimed without supporting evidence.

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-account-deletion.xml` | Sanitized Event ID 4726 XML | Pending collection |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) | Existing |
| `screenshots/16-windows-account-management-audit-policy.jpeg` | User Account Management success-audit setting (shared with Case 004) | Planned / shared |
| `screenshots/24-windows-account-deletion-event.jpeg` | Event Viewer details for Event ID 4726 | Planned |

### Wazuh Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-account-deletion-wazuh.json` | Sanitized Wazuh event or alert JSON | Pending collection |
| `screenshots/25-windows-account-deletion-wazuh-details.jpeg` | Wazuh event and detection details | Planned |

Private endpoint IP addresses and unique account SIDs will be reviewed and sanitized before publication. Reuse the Case 004 audit-policy screenshot if it accurately shows the required User Account Management success setting.

## 10. MITRE ATT&CK Mapping

Event ID 4726 does not, by itself, prove adversary activity or map automatically to a specific ATT&CK technique. Account deletion may be relevant to defense evasion or impact in some situations, but a mapping will only be added if the surrounding evidence supports it.

Any MITRE metadata supplied by Wazuh will be documented separately and checked against the event context.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- User Account Management auditing
- Event ID 4726 investigation
- Account deletion attribution
- Account lifecycle monitoring
- Administrative activity review
- Wazuh SIEM monitoring
- Windows event and JSON evidence handling
- Event timeline construction
- Severity assessment and incident documentation

**Reference:** [Microsoft Learn — Event 4726](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4726).
