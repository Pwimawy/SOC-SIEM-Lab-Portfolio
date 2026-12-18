# Case 005 — Windows Administrative Group Modification

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 005 |
| Case Name | Windows Administrative Group Modification |
| Category | Windows Security Group Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4732 |
| Event Description | A member was added to a security-enabled local group |
| Investigation Focus | Local Administrators group membership change |
| Status | Documentation Prepared — Evidence Collection Pending |

## 2. Executive Summary

This case study examines changes to Windows local security-group membership, focusing on Event ID 4732. The event is generated when a member is added to a security-enabled local group.

The investigation will identify the account that performed the change, the member that was added, and the group that received the new member. Particular attention will be given to membership changes involving the local Administrators group because administrative membership can grant extensive system privileges.

A controlled lab membership change will be evaluated through Windows Security auditing and Wazuh. The final assessment will distinguish an authorized administrative action from an unexpected or unauthorized privilege change. No result, Wazuh rule ID, or detection level will be claimed until the actual evidence is collected.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4732 |
| Event Description | A member was added to a security-enabled local group |
| Log Name | Security |
| Audit Subcategory | Security Group Management — Success |
| Computer | To be verified |
| Initiating Account | To be collected from Subject fields |
| Added Member | To be collected from Member fields |
| Target Group | To be collected from Group fields |
| Event Record ID | To be collected |
| Timestamp | To be collected |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name / ID | To be verified |
| Manager | To be verified |
| Event ID | 4732 |
| Wazuh Rule ID | To be verified |
| Rule Description / Level | To be verified |
| Event and Alert Timestamps | To be collected |
| Alert Index / ID | To be collected |

## 4. Event Timeline

| Date and Time | Source | Observation |
|---|---|---|
| To be collected | Windows Endpoint | Controlled local group membership addition |
| To be collected | Windows Security | Event ID 4732 recorded |
| To be collected | Wazuh SIEM | Event collection and detection status verified |

The timeline will use the original Windows event timestamp and the Wazuh timestamp. The two records will only be described as a match if their event details and identifiers support that conclusion.

## 5. Investigation and Analysis

### Initiating Account

Identify the Subject account that requested the membership change. Determine whether the account was expected to perform administrative group management.

### Added Member and Target Group

Review the Member and Group fields. Confirm the exact account added and the local security group affected. For this case, the investigation will focus on the local Administrators group if that is the group recorded in the event. Do not assume the target group before inspecting the event.

### Security Significance

Adding an account to a privileged local group can increase its ability to change system settings, install software, access protected resources, or administer the endpoint. The significance depends on the target group, the member, the initiating account, and whether the change was authorized.

### SIEM Analysis

Verify whether Wazuh collected the Windows event and whether a rule generated an alert. Record the actual rule ID, description, level, event time, and alert time. An ingested event without an alert is still valid telemetry and must be documented accurately.

## 6. Severity Assessment

**Initial Assessment: Pending Evidence and Authorization Review**

A group membership addition is not automatically malicious. A change involving the local Administrators group has higher potential impact than a change to a less privileged group, but severity cannot be finalized without confirming the member, initiating account, business or lab purpose, and surrounding activity.

The Wazuh rule level, if present, is detection metadata and is not the incident severity by itself.

## 7. Recommended Response

1. Identify the account that initiated the membership change.
2. Confirm which member was added and to which group.
3. Verify that the change was authorized and documented.
4. Review recent authentication and administrative activity for the initiating account.
5. Check whether the new member subsequently used elevated privileges.
6. If unauthorized, follow the approved process to remove the membership and investigate related activity.
7. Preserve the Windows event and Wazuh record for the investigation.

## 8. Investigation Conclusion

The investigation will determine whether a Windows local security-group membership addition was expected or suspicious. Event ID 4732 provides the initiating account, member, and group context needed for that assessment.

The final disposition will be entered after the Windows event and corresponding Wazuh telemetry, if available, have been reviewed. No unauthorized privilege change will be claimed without supporting evidence.

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-admin-group-addition.xml` | Sanitized Event ID 4732 XML | Pending collection |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) | Existing |
| `screenshots/19-windows-security-group-management-audit-policy.jpeg` | Security Group Management success-audit setting | Planned |
| `screenshots/20-windows-admin-group-addition-event.jpeg` | Event Viewer details for Event ID 4732 | Planned |

### Wazuh Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-admin-group-addition-wazuh.json` | Sanitized Wazuh event or alert JSON | Pending collection |
| `screenshots/21-windows-admin-group-addition-wazuh-details.jpeg` | Wazuh event and detection details | Planned |

Private endpoint IP addresses and unique account/group SIDs will be reviewed and sanitized before publication. Keep useful lab hostnames and account names consistent with the portfolio's existing evidence policy.

## 10. MITRE ATT&CK Mapping

Potential investigative context includes **Account Manipulation (T1098)** when group membership is changed to maintain or expand access. This is not an automatic finding from Event ID 4732.

Any MITRE mapping supplied by Wazuh will be recorded separately and checked against the event context. The technique will not be presented as confirmed adversary behavior unless the investigation supports it.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Security Group Management auditing
- Event ID 4732 investigation
- Local group membership analysis
- Privileged account and group review
- Administrative change attribution
- Wazuh SIEM monitoring
- Windows event and JSON evidence handling
- Event timeline construction
- Severity assessment and incident documentation

**Reference:** [Microsoft Learn — Event 4732](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4732) and [Audit Security Group Management](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-security-group-management).
