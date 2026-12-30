# Windows Security Event Investigations

## Overview

This directory documents Windows security event investigations conducted within the Wazuh home SOC lab.

The investigations demonstrate practical Windows endpoint monitoring, Security Event Log analysis, authentication investigation, account management auditing, and local group membership monitoring.

Windows telemetry is collected from the Windows 11 endpoint monitored by the Wazuh manager through the Wazuh agent.

## Investigation Scope

- Failed Windows logon attempts
- Successful Windows logon events
- Authentication patterns and anomalies
- User account creation and deletion
- Local group membership changes
- Privileged group membership monitoring
- Windows Security Event Log analysis
- Account and access management activity

## Investigation Records

| Case | Event | Status |
|---|---|---|
| 002 | Windows Failed Logon — Event ID 4625 | Finished |
| 003 | Windows Account Management Events | Finished |
| 004 | Windows User Account Creation | Finished |
| 005 | Windows Local Administrators Group — User Addition | Finished |
| 006 | Windows Local Administrators Group — User Removal | Finished |
| 007 | Windows User Account Deletion | Finished |
| 009 | Windows Authentication Pattern Investigation | Finished |

**Total Windows-focused investigations: 7**

## Cross-Platform Investigation Reference

Windows authentication telemetry is also examined as part of the following investigation:

| Case | Investigation | Windows Evidence | Status |
|---|---|---|---|
| 010 | Cross-Platform Suspicious Authentication Correlation | Failed and successful Windows logon events | Finished |

Case 010 compares Windows and Linux authentication telemetry. It is maintained in the cross-platform case study directory rather than duplicated as a Windows-only investigation.

## Windows Security Event IDs

The investigations include analysis of the following Windows Security Event IDs:

| Event ID | Description |
|---|---|
| 4624 | An account was successfully logged on |
| 4625 | An account failed to log on |
| 4720 | A user account was created |
| 4726 | A user account was deleted |
| 4732 | A member was added to a security-enabled local group |
| 4733 | A member was removed from a security-enabled local group |

These events provide visibility into authentication activity and changes to Windows user accounts and group membership.

## Investigation Methodology

Windows security investigations follow a consistent SOC workflow:

1. Identify and triage the security alert.
2. Determine the affected Windows endpoint and account.
3. Review the relevant Windows Security Event Log entry.
4. Correlate Windows event records with Wazuh alerts.
5. Examine event IDs, timestamps, account details, and logon information.
6. Assess potential security implications.
7. Determine severity and appropriate response.
8. Document evidence, findings, and lessons learned.

## Evidence Requirements

Each investigation includes relevant evidence where available:

- Wazuh alert JSON records
- Windows Security Event Log records
- Event IDs and record IDs
- Event timestamps and affected accounts
- Logon types and authentication details
- Account and group membership information
- Wazuh rule IDs and severity levels
- Supporting screenshots
- Investigation analysis and conclusions
- Recommended response actions

Sensitive information such as passwords, authentication tokens, private credentials, and unnecessary identifying information must never be published.

## Completion Criteria

An investigation is considered complete when its available evidence, technical analysis, severity assessment, and conclusions have been documented.

Windows security events must be interpreted within their context. A failed logon, successful authentication, or account management event does not independently establish malicious activity.

Findings must distinguish observed events from suspected behavior and unsupported assumptions.

---

**Status:** All planned Windows-focused investigation records documented and completed.
