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
| Severity | Moderate — Privilege Modification |
| Investigation Type | Controlled Lab Simulation |
| Investigation Status | Windows Evidence Collected |

## 2. Executive Summary

This case study examines Windows administrative group membership changes using Windows Security Event ID 4732.

A controlled lab activity was performed by adding the local account `SOC-LabUser` to the built-in `Administrators` group on the Windows endpoint.

The membership change was verified using the Windows command-line utility `net localgroup` before and after the operation.

Windows Security recorded the modification under Event ID 4732, identifying `Windows-SOC-Endpoint` as the account responsible for the change and `Administrators` as the target security-enabled local group.

The member's account SID was correlated with the account SID recorded during its creation in Case 004, identifying the affected account as `SOC-LabUser`.

Adding an account to the local Administrators group grants it elevated privileges and unrestricted administrative access to the local computer.

The investigation demonstrates how a SOC analyst can monitor administrative group changes, attribute the operation to an initiating account, and identify potentially unauthorized privilege escalation.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4732 |
| Event Record ID | 62292 |
| Event Description | A member was added to a security-enabled local group |
| Log Name | Security |
| Provider | Microsoft-Windows-Security-Auditing |
| Computer | Windows-SOC-EP |
| Subject Account | Windows-SOC-Endpoint |
| Member Account | SOC-LabUser |
| Target Group | Administrators |
| Group Domain | Builtin |
| Group SID | S-1-5-32-544 |
| Subject Logon ID | 0xb446c |
| Event Time (UTC) | December 21, 2026, 03:54:51.753 |
| Event Time (PHT) | December 21, 2026, 11:54:51 AM |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Event ID | 4732 |
| Wazuh Rule ID | To be verified |
| Rule Description | To be verified |
| Rule Level | To be verified |
| Event Timestamp | To be collected |
| Wazuh Alert Timestamp | To be collected |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| December 21, 2026, before 11:54 AM | Windows Command Prompt | Verified that SOC-LabUser was not a member of Administrators |
| December 21, 2026, before 11:54 AM | Windows Command Prompt | Executed the controlled group membership addition |
| December 21, 2026, 11:54:51 AM | Windows Security | Event ID 4732 recorded the successful group modification |
| December 21, 2026, after the operation | Windows Command Prompt | Verified that SOC-LabUser appeared in Administrators |

The event was recorded as an Audit Success, confirming that Windows successfully audited the group membership modification.

## 5. Investigation and Analysis

The investigation examined the administrative group modification, the initiating account, and the affected user account.

### Pre-Modification Verification

Before performing the controlled test, the local Administrators group was inspected using:

`net localgroup Administrators`

The output showed the following existing members:

- Administrator
- Windows-SOC-Endpoint

`SOC-LabUser` was not present in the group before the operation.

### Controlled Group Modification

The following command was executed in an elevated Command Prompt:

`net localgroup Administrators SOC-LabUser /add`

Windows returned:

`The command completed successfully.`

A second membership check confirmed that `SOC-LabUser` had been added to the Administrators group.

### Event Attribution

Windows Security Event ID 4732 recorded the following information:

| Field | Value |
|---|---|
| Initiating Account | Windows-SOC-Endpoint |
| Affected Member | SOC-LabUser |
| Target Group | Administrators |
| Group Domain | Builtin |
| Computer | Windows-SOC-EP |

The event recorded the member name as `-`, but the Member SID matched the SID of `SOC-LabUser` recorded in the Event ID 4720 account creation evidence from Case 004.

This cross-case SID comparison allowed the affected account to be identified without relying solely on the displayed account name.

### Privilege Modification Analysis

The built-in Administrators group provides elevated local privileges.

Adding `SOC-LabUser` to this group increased the account's privilege level and granted it administrative access to the Windows endpoint.

Unexpected modifications to administrative group membership can indicate privilege escalation, unauthorized access, or attempts to establish privileged persistence.

In this investigation, the change was intentionally performed as a controlled lab simulation.

### SIEM Analysis

The Windows event provides the primary evidence of the group modification.

Wazuh collection and detection results will be reviewed separately to determine whether Event ID 4732 was successfully received, indexed, and evaluated by the SIEM.

A Windows audit event does not automatically establish that a corresponding Wazuh alert was generated.

## 6. Severity Assessment

**Assigned Severity: Moderate — Privilege Modification**

Adding a user account to the local Administrators group is a security-relevant change because it grants elevated privileges.

The potential impact includes:

- Access to protected system resources.
- Ability to modify security configurations.
- Ability to install or remove software.
- Ability to manage other local accounts.
- Increased potential for system compromise if the account is unauthorized or compromised.

The activity was intentionally performed within the controlled home SOC lab.

The event therefore represents a legitimate administrative test rather than a confirmed malicious privilege escalation.

## 7. Recommended Response

For unexpected administrative group membership changes, a SOC analyst should:

1. Identify the account responsible for initiating the modification.
2. Identify the account added to the security-enabled group.
3. Verify whether the membership change was authorized.
4. Review the target group's privileges and potential security impact.
5. Examine related account creation and authentication events.
6. Check for subsequent privilege use or suspicious administrative activity.
7. Remove unauthorized group membership through an approved administrative process.
8. Document the event, supporting evidence, and final disposition.

For this controlled lab activity, the membership change was later reversed during Case 006.

## 8. Investigation Conclusion

The investigation successfully identified and verified a Windows administrative group membership modification through Event ID 4732.

The local account `SOC-LabUser` was added to the built-in `Administrators` group by `Windows-SOC-Endpoint`.

The change was independently verified through command-line membership checks and Windows Security auditing.

The investigation also correlated the affected member's SID with the account creation evidence collected in Case 004.

This case demonstrates the importance of monitoring privileged group modifications and identifying changes that can increase an account's access to critical system resources.

**Final Disposition: Benign — Controlled Lab Simulation.**

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-admin-group-modification.xml` | Sanitized Windows Event ID 4732 XML |
| `screenshots/16-windows-account-management-audit-policy.jpeg` | Windows account and security group management audit policies (shared evidence) |
| `screenshots/19-windows-admin-group-modification-event.jpeg` | Windows Event Viewer administrative group modification details |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-admin-group-modification-wazuh.json` | Sanitized Wazuh JSON record |
| `screenshots/20-windows-admin-group-modification-wazuh-details.jpeg` | Wazuh administrative group modification details |

Wazuh evidence and detection metadata are pending verification.

Private agent IP addresses and unique account SIDs will be redacted from public evidence while preserving useful laboratory identifiers and event details.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Account Manipulation | To be verified | Potential relationship to unauthorized changes in account privileges or group membership |

Unauthorized administrative group membership changes can support adversarial privilege escalation or persistence.

Any MITRE ATT&CK mapping supplied by the Wazuh detection rule will be verified against the actual event and investigation context before final publication.

The controlled lab activity itself does not establish malicious use of an ATT&CK technique.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows administrative group monitoring
- Event ID 4732 investigation
- Local Administrators group analysis
- Privilege modification monitoring
- Account attribution and SID correlation
- Windows command-line administration
- Security group membership verification
- Windows audit policy configuration
- Security event timeline construction
- Wazuh SIEM monitoring
- JSON and XML evidence handling
- Incident severity assessment
- MITRE ATT&CK framework awareness
- SOC investigation documentation
