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
| Status | Wazuh Evidence Collected |
| Investigation Type | Account Management Event Analysis |
| Initial Disposition | Account Creation Detected — Configuration Review Required |

## 2. Executive Summary

This case study examines Windows user account creation activity using Windows Security Event ID 4720 and Wazuh SIEM monitoring.

An existing Windows Security event collected by Wazuh recorded the creation of a local user account named `SOC-LabUser` on the Windows endpoint.

The event identified `Windows-SOC-Endpoint` as the account responsible for creating the new user.

Wazuh evaluated the event under Rule ID 60109, titled **User account enabled or created**, with a rule level of 8.

Additional account attributes revealed that the new account was initially disabled, while the Password Not Required setting was enabled.

These attributes are important from a security perspective and warrant review. However, the available event alone does not establish unauthorized activity or malicious intent.

The investigation demonstrates how a SOC analyst can monitor account creation, examine account attributes, interpret SIEM detections, and identify potentially insecure account configurations.

## 3. Detection Details

### Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4720 |
| Event Record ID | 32734 |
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
| Event Time (UTC) | November 4, 2026, 15:23:19.946 |
| Event Time (PHT) | November 4, 2026, 11:23:19 PM |

### Wazuh Detection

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
| Event Timestamp (PHT) | November 4, 2026, 11:23:19 PM |
| Wazuh Alert Timestamp (PHT) | November 4, 2026, 11:23:21 PM |
| Index | wazuh-alerts-4.x-2026.11.04 |
| Wazuh Alert ID | Rosop6EBniZ1RC4SXw-r |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Nov 4, 2026, 11:23:19 PM | Windows Security | Event ID 4720 recorded; account SOC-LabUser created |
| Nov 4, 2026, 11:23:21 PM | Wazuh | Event evaluated under Rule ID 60109 |

Wazuh recorded the alert approximately 1.66 seconds after the original Windows event timestamp.

This demonstrates successful collection and evaluation of Windows account creation telemetry by the SIEM.

## 5. Investigation and Analysis

The investigation examined the newly created account, the account responsible for its creation, and the account configuration attributes recorded in the Windows Security event.

### Account Creation Analysis

The event identified the following:

| Field | Value |
|---|---|
| Creating Account | Windows-SOC-Endpoint |
| Created Account | SOC-LabUser |
| Account Domain | Windows-SOC-EP |
| Primary Group ID | 513 |
| Event ID | 4720 |

Event ID 4720 is generated when a user account is created.

The event records both the initiating account and the newly created account, allowing an analyst to establish who performed the account creation operation.

### Account Configuration Analysis

The event contained the following account attributes:

| Attribute | Recorded Value | Interpretation |
|---|---|---|
| Account Disabled | Enabled |
