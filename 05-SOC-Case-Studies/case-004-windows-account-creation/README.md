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
| Severity | Informational / Low |
| Investigation Type | Controlled Lab Simulation |
| Status | Documented for Investigation |

## 2. Executive Summary

This case study examines Windows user account creation activity using Windows Security Event ID 4720 and Wazuh SIEM monitoring.

The investigation focuses on identifying newly created local user accounts, determining which account initiated the creation, and reviewing the associated event details.

Unexpected account creation can be a security concern because unauthorized accounts may provide persistent access to a system. However, account creation is also a normal administrative activity and must be evaluated in context.

A controlled account creation activity will be performed within the Windows lab environment to generate observable security telemetry.

The resulting Windows Security event and corresponding Wazuh record will be examined to determine whether the activity was successfully recorded, collected, and detected.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4720 |
| Event Description | A user account was created |
| Log Name | Security |
| Provider | Microsoft-Windows-Security-Auditing |
| Computer | Windows-SOC-EP |
| Account Created | To be verified from event |
| Account Domain | To be verified from event |
| Creating Account | To be verified from event |
| Event Record ID | To be collected |
| Timestamp | To be collected |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Manager | wazuhserver |
| Event ID | 4720 |
| Wazuh Rule ID | To be verified |
| Rule Description | To be verified |
| Rule Level | To be verified |
| Event Timestamp | To be collected |
| Wazuh Alert Timestamp | To be collected |

## 4. Event Timeline

| Date and Time | Source | Observation |
|---|---|---|
| To be collected | Windows Endpoint | Controlled local user account creation |
| To be collected | Windows Security | Event ID 4720 recorded |
| To be collected | Wazuh SIEM | Event ingestion and detection status verified |

The timeline will be updated using the timestamps recorded in the original Windows event and Wazuh evidence.

## 5. Investigation and Analysis

The investigation focuses on understanding how Windows records user account creation and how this activity can be monitored through a SIEM platform.

### Account Creation Analysis

Event ID 4720 is generated when a user account is created.

The investigation will examine:

- The account responsible for creating the new user.
- The name and domain of the newly created account.
- The account's Security Identifier (SID).
- The timestamp of the account creation.
- The destination computer where the event was recorded.

### Account Management Context

Creating a user account is a legitimate administrative function. However, unexpected account creation may indicate unauthorized access or an attempt to establish persistence.

The investigation must distinguish between authorized administrative activity and potentially suspicious account management behavior.

### SIEM Analysis

Wazuh will be used to determine whether the Windows Security Event ID 4720 is successfully collected and evaluated.

The investigation will examine:

- Windows endpoint reporting status.
- Event ID and account creation details.
- Wazuh rule ID and description, if generated.
- Detection level and associated metadata.
- Event ingestion and alert timestamps.

A Windows event being collected does not automatically mean that it generated a Wazuh alert. The actual collection and detection results will be documented separately.

## 6. Severity Assessment

**Initial Assessment: Informational / Low**

Account creation is not inherently malicious. The severity depends on the account's purpose, the identity of the creating user, authorization, and surrounding activity.

The following conditions may increase the significance of an account creation event:

- An account created by an unauthorized user.
- An unexpected account created outside approved administrative activity.
- An account created with unnecessary elevated privileges.
- Multiple unexpected account creation events.
- Account creation followed by suspicious authentication or privilege changes.

The final severity and disposition will be based on the collected evidence and investigation findings.

## 7. Recommended Response

For unexpected Windows account creation events, a SOC analyst should:

1. Identify the account that initiated the creation.
2. Verify whether the newly created account was authorized.
3. Review the new account's name, SID, and account properties.
4. Determine whether the account was granted administrative privileges.
5. Review subsequent authentication and account management events.
6. Escalate unauthorized account creation for further investigation.
7. Disable or remove unauthorized accounts through an approved administrative process when necessary.

For a confirmed authorized account creation, document the activity and retain the relevant event evidence.

## 8. Investigation Conclusion

This case study examines Windows user account creation monitoring through Event ID 4720 and Wazuh SIEM integration.

The investigation will demonstrate how a SOC analyst can identify a newly created Windows account, examine the account responsible for the activity, and determine whether the event was successfully collected by the SIEM.

The final conclusion and incident disposition will be based on the actual Windows Security event and Wazuh detection evidence.

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-account-creation.xml` | Sanitized Windows Event ID 4720 XML |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) |
| `screenshots/16-windows-account-management-audit-policy.jpeg` | Windows Account Management audit policy configuration |
| `screenshots/17-windows-account-creation-event.jpeg` | Windows Event Viewer account creation details |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `evidence/windows-account-creation-wazuh.json` | Sanitized Wazuh JSON record |
| `screenshots/18-windows-account-creation-wazuh-details.jpeg` | Wazuh account creation event details and detection metadata |

Private agent IP addresses and unique account identifiers will be reviewed and sanitized before publishing evidence.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Create Account: Local Account | T1136.001 | Adversaries may create local accounts to establish persistent access. |

This technique provides an investigative reference for unauthorized local account creation. A recorded Windows Event ID 4720 does not independently establish malicious activity or confirm that an adversary technique was used.

Any mapping supplied by the Wazuh detection rule will also be reviewed against the actual event and its context.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Windows account management monitoring
- Event ID 4720 investigation
- Local user account analysis
- Account creation attribution
- Windows audit policy configuration
- Wazuh SIEM monitoring
- Security event collection and detection verification
- JSON and XML evidence handling
- Security event timeline construction
- MITRE ATT&CK framework awareness
- Severity assessment and incident documentation
