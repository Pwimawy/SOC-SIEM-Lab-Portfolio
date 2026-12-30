# Detection Rules and Event Reference

## Overview

This document tracks Wazuh detection rules and Windows Security Event IDs observed during the SOC-SIEM-Lab-Portfolio investigations.

It serves as a reference for identifying security events, understanding detection context, and supporting investigation workflows across Linux and Windows endpoints.

The identifiers and descriptions below are based on observed lab telemetry. They should not be interpreted as proof of malicious activity.

## Linux — Wazuh Detection Rules

| Wazuh Rule ID | Observed Activity | Investigation Focus | Case |
|---|---|---|---|
| 5401 | Failed sudo authentication | Review the authentication failure and surrounding activity | 001 |
| 5404 | Multiple failed sudo authentication attempts | Examine frequency, account context, and subsequent activity | 001 |
| 5503 | PAM user login failure | Investigate the affected account, authentication service, and context | 008, 010 |
| 5557 | Failed password check through unix_chkpwd | Review the authentication process and related system logs | 008 |
| 2501 | Lynis security audit recommendations | Review reported system security configuration findings | 008 |

## Windows — Security Event IDs

| Event ID | Activity | Investigation Focus | Case |
|---|---|---|---|
| 4624 | Successful logon | Identify the account, logon type, and authentication context | 003, 009, 010 |
| 4625 | Failed logon | Review the account, failure reason, and logon type | 002, 009, 010 |
| 4720 | User account created | Verify whether the account creation was authorized | 003, 004 |
| 4726 | User account deleted | Determine who deleted the account and whether the action was authorized | 007 |
| 4732 | Member added to a security-enabled local group | Investigate potential privilege changes and group membership | 005 |
| 4733 | Member removed from a security-enabled local group | Verify whether the membership removal was authorized | 006 |

## Windows — Wazuh Detection Rules

| Wazuh Rule ID | Observed Alert Description | Investigation Focus | Case |
|---|---|---|---|
| 60118 | Windows Workstation Logon Success | Review successful authentication context and account activity | 009, 010 |
| 60122 | Logon Failure - Unknown user or bad password | Investigate failed authentication and failure details | 002, 009, 010 |
| 60154 | Administrators Group Changed | Examine changes to local Administrators group membership | 005, 006 |
| 60111 | User account disabled or deleted | Investigate account deletion or disabling activity | 007 |

## Investigation Coverage

The detection references support the following investigation areas:

| Investigation Area | Relevant Cases |
|---|---|
| Linux sudo authentication | 001 |
| Linux PAM authentication and host security audit | 008 |
| Windows authentication failures | 002 |
| Windows account management | 003, 004, 007 |
| Windows local group membership changes | 005, 006 |
| Windows authentication patterns | 009 |
| Cross-platform authentication telemetry | 010 |

## Validation Notes

- Wazuh Rule IDs and Windows Security Event IDs are different identifiers.
- Windows Security Event IDs originate from Windows event logging, while Wazuh Rule IDs identify detection rules applied by the Wazuh analysis engine.
- A single Windows Security Event may generate a corresponding Wazuh alert.
- Rule descriptions and severity levels provide detection context, not definitive proof of compromise.
- MITRE ATT&CK mappings indicate associated techniques but do not independently establish attacker behavior.
- Record actual alert details, timestamps, endpoint information, and supporting evidence for each investigation.
- Confirm rule IDs and event descriptions against observed lab data before drawing conclusions.
- Custom rules and default Wazuh rules should be clearly distinguished when documenting future detections.

---

**Status:** Detection reference updated to cover observed Linux and Windows telemetry across all 10 investigations.
