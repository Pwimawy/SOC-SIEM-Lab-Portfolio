# Case 004 — Windows Account Creation

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 004 |
| Case Name | Windows Account Creation |
| Category | Windows Account Management |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Event ID | 4720 |
| Event Description | A user account was created |
| Wazuh Rule ID | 60109 |
| Wazuh Rule Level | 8 |
| Status | Evidence Collected and Documented |
| Investigation Type | Account Management Event Analysis |
| Disposition | Benign — Controlled Lab Simulation |

## 2. Executive Summary

This case study examines Windows user account creation activity using Windows Security Event ID 4720 and Wazuh SIEM monitoring.

The investigation identified two separate account creation records involving the local account name `SOC-LabUser`.

The first record was collected by Wazuh on November 4, 2026. It identified `Windows-SOC-Endpoint` as the account responsible for creating the new user. Wazuh evaluated this event under Rule ID 60109, titled **User account enabled or created**, with a rule level of 8.

A second account creation was performed in the Windows lab environment on December 19, 2026. The resulting Windows Security event had Event Record ID 56520 and was independently verified through Event Viewer and XML evidence.

Although both records contain the same username, their underlying account SIDs are different. Therefore, they represent separate account creation instances and are not treated as a direct Windows-to-Wazuh event correlation.

The investigation also examined the account attributes recorded during creation and subsequently verified the account's current configuration using the Windows `net user` command.

The activity was conducted as part of a controlled home SOC lab exercise. No malicious activity or unauthorized account creation was established.

## 3. Detection Details

### Windows Security Event — December 19, 2026

| Field | Value |
|---|---|
| Event ID | 4720 |
| Event Record ID | 56520 |
| Event Description | A user account was created |
| Log Name | Security |
| Provider | Microsoft-Windows-Security-Auditing |
| Computer | Windows-SOC-EP |
| New Account | SOC-LabUser |
| Account Domain | Windows-SOC-EP |
| Creating Account | Windows-SOC-Endpoint |
| Primary Group ID | 513 |
| Old UAC Value | 0x0 |
| New UAC Value | 0x15 |
| Event Time (UTC) | December 19, 2026, 15:00:41.274 |
| Event Time (PHT) | December 19, 2026, 11:00:41 PM |

### Historical Wazuh Detection — November 4, 2026

| Field | Value |
|---|---|
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Event ID | 4720 |
| Event Record ID | 32734 |
| Wazuh Rule ID | 60109 |
| Rule Description | User account enabled or created |
| Rule Level | 8 |
| Rule Groups | windows, windows_security, adduser, account_changed |
| Created Account | SOC-LabUser |
| Creating Account | Windows-SOC-Endpoint |
| Event Timestamp (PHT) | November 4, 2026, 11:23:19 PM |
| Wazuh Alert Timestamp (PHT) | November 4, 2026, 11:23:21 PM |
| Index | wazuh-alerts-4.x-2026.11.04 |
| Wazuh Alert ID | Rosop6EBniZ1RC4SXw-r |

**Correlation Note:** The November 4 Wazuh record and December 19 Windows event are separate account creation instances. Their Event Record IDs and underlying account SIDs differ. No direct correlation between these two records is claimed.

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Nov 4, 2026, 11:23:19 PM | Historical Windows event data in Wazuh | Event ID 4720 recorded for SOC-LabUser |
| Nov 4, 2026, 11:23:21 PM | Wazuh | Event evaluated under Rule ID 60109 |
| Dec 19, 2026, 11:00:41 PM | Windows Security | New controlled account creation recorded under Event ID 4720, Record ID 56520 |
| Dec 19, 2026, after creation | Windows Command Prompt | Account properties verified using `net user SOC-LabUser` |

The historical Wazuh alert was generated approximately 1.66 seconds after its associated Windows event timestamp.

The December 19 account creation was separately verified through Windows Event Viewer. A corresponding Wazuh record for this newer event was not established.

## 5. Investigation and Analysis

The investigation examined account creation attribution, account configuration attributes, and the distinction between historical SIEM telemetry and newly collected Windows evidence.

### Account Creation Analysis

Both records identified:

| Field | Value |
|---|---|
| Creating Account | Windows-SOC-Endpoint |
| Created Account Name | SOC-LabUser |
| Account Domain | Windows-SOC-EP |
| Event ID | 4720 |

Event ID 4720 is generated when a user account is created.

The event records information about both the initiating account and the newly created account, allowing an analyst to identify the account responsible for the operation.

### Historical and Current Event Comparison

Although both events refer to `SOC-LabUser`, the original records contain different account SIDs.

This confirms that the November 4 and December 19 records represent separate account creation instances.

Matching account names alone are insufficient to establish that two Windows security events refer to the same account object.

For this reason, the historical Wazuh record is treated as independent detection evidence rather than as the SIEM counterpart of the December 19 Windows event.

### Account Configuration at Creation

The December 19 Windows event recorded the following attributes:

| Attribute | Recorded Value | Interpretation |
|---|---|---|
| Account Disabled | Enabled | Account was recorded as disabled at creation |
| Password Not Required | Enabled | Password Not Required flag was recorded as enabled |
| Normal Account | Enabled | Account identified as a normal user account |
| Primary Group ID | 513 | Domain Users group identifier |
| Password Last Set | Never | No password-set timestamp was recorded at the event |
| Account Expires | Never | No expiration was configured |

The event's New UAC Value was `0x15`.

These attributes describe the account configuration recorded by the audit event at creation time.

### Subsequent Account State Verification

After the December 19 account creation, the following command was executed:

`net user SOC-LabUser`

The returned account properties showed:

| Attribute | Verified Current Value |
|---|---|
| Account Active | Yes |
| Password Required | Yes |
| Password Last Set | December 19, 2026, 11:00:41 PM |
| Password Expires | January 30, 2027, 11:00:41 PM |
| Local Group Membership | Users |
| Global Group Membership | None |
| Last Logon | Never |

The command output indicates that the account was active and required a password when its current state was queried.

This differs from the disabled and Password Not Required attributes recorded in the creation event.

The available evidence confirms the difference between the creation-time event attributes and the subsequent account-state query. However, it does not establish the exact operation responsible for the change in those settings.

### SIEM Analysis

The historical November 4 account creation event was successfully collected and evaluated by Wazuh.

The detection produced:

- Rule ID: 60109
- Description: User account enabled or created
- Rule Level: 8
- Detection Groups: adduser, account_changed, windows_security

This demonstrates Wazuh's ability to collect Windows account management telemetry and generate a detection record.

The December 19 Windows event is documented separately because a matching Wazuh record was not established.

The Wazuh rule level represents the configured detection priority and is not automatically the severity of an investigated incident.

## 6. Severity Assessment

**Assigned Severity: Informational / Low**

The investigation confirmed successful user account creation within the controlled Windows lab environment.

The creation-time event recorded potentially insecure account configuration attributes, specifically Account Disabled and Password Not Required.

However, subsequent account-state verification showed that the account was active and required a password when queried.

No unauthorized account creation, malicious intent, or account compromise was established.

The security significance of account creation depends on the authorization of the initiating account, the purpose of the new account, and its subsequent configuration and use.

The Wazuh Rule Level 8 is detection metadata and should not be confused with the final severity assessment.

## 7. Recommended Response

For unexpected Windows account creation events, a SOC analyst should:

1. Identify the account responsible for creating the new user.
2. Verify whether the account creation was authorized.
3. Review the newly created account's properties and intended purpose.
4. Examine account status and password-related settings.
5. Compare creation-time attributes with subsequent account state changes.
6. Review related account enablement, modification, and privilege assignment events.
7. Investigate unexpected administrative group membership changes.
8. Disable or remove unauthorized accounts through an approved administrative process.
9. Document the event and preserve the original audit evidence.

For this controlled lab investigation, the account was created intentionally, and its subsequent properties were verified.

## 8. Investigation Conclusion

The investigation successfully examined Windows account creation activity through Event ID 4720 and Wazuh SIEM monitoring.

A historical November 4 account creation event was collected by Wazuh and evaluated under Rule ID 60109 with a detection level of 8.

A separate controlled account creation was recorded directly through Windows Security on December 19, 2026, under Event Record ID 56520.

Both events involved the account name `SOC-LabUser`, but their underlying SIDs differed, confirming that they were separate account creation instances.

The December 19 event recorded the account as initially disabled with Password Not Required enabled. Subsequent command-line verification showed the account as active and password-required.

The investigation demonstrates the importance of examining account creation attributes, verifying current account state, and correlating Windows and SIEM records using reliable event and account identifiers.

No malicious activity or unauthorized account creation was established.

**Final Disposition: Benign — Controlled Lab Simulation.**

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-account-creation.xml` | Sanitized Windows Event ID 4720 XML, Event Record ID 56520 |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) |
| `screenshots/16-windows-account-management-audit-policy.jpeg` | Windows account and security group management audit policies (shared evidence) |
| `screenshots/17-windows-account-creation-event.jpeg` | Windows Event Viewer account creation details from December 19 |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-account-creation-wazuh.json` | Sanitized historical Wazuh JSON record, Event Record ID 32734 |
| `screenshots/18-windows-account-creation-wazuh-details.jpeg` | Historical Wazuh account creation detection details |

**Evidence Note:** The Windows XML and Wazuh JSON represent separate account creation events. They are retained as independent observations and are not presented as a direct event-to-alert correlation.

Private agent IP addresses and unique account SIDs have been redacted from the public evidence.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Account Manipulation | T1098 | Referenced by the historical Wazuh detection rule |

Wazuh Rule 60109 includes the MITRE ATT&CK mapping for Account Manipulation (T1098), associated with the Persistence tactic.

This mapping is retained as detection-rule metadata. The presence of a technique mapping does not independently establish malicious activity.

No adversarial account manipulation was confirmed during this investigation.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows account management monitoring
- Event ID 4720 investigation
- Local user account creation analysis
- Account creation attribution
- Account SID comparison and correlation
- Windows User Account Control attribute interpretation
- Account security configuration review
- Windows command-line administration
- Wazuh SIEM event monitoring
- Security event collection and detection verification
- JSON and XML evidence handling
- Event timeline construction
- MITRE ATT&CK framework awareness
- Severity assessment and incident documentation
