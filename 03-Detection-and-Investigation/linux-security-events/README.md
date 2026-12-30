# Linux Security Event Investigations

## Overview

This directory documents Linux security event investigations conducted within the Wazuh home SOC lab.

The investigations demonstrate practical Linux endpoint monitoring, authentication analysis, privilege-related event investigation, and evidence-based security assessment.

Linux telemetry is collected from the Parrot Security OS endpoint monitored by the Wazuh manager.

## Investigation Scope

- Failed sudo authentication attempts
- Linux PAM authentication failures
- Failed user authentication
- Privilege-related activity
- Suspicious command execution
- Linux system security events
- Authentication patterns and anomalies

## Investigation Records

| Case | Event | Status |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | Finished |
| 008 | Linux Authentication Failure and Host Security Audit | Finished |

**Total Linux-focused investigations: 2**

## Cross-Platform Investigation Reference

Linux authentication telemetry is also examined as part of the following investigation:

| Case | Investigation | Linux Evidence | Status |
|---|---|---|---|
| 010 | Cross-Platform Suspicious Authentication Correlation | PAM Authentication Failure | Finished |

Case 010 compares Linux and Windows authentication telemetry. It is maintained in the cross-platform case study directory rather than duplicated as a Linux-only investigation.

## Investigation Methodology

Linux security investigations follow a consistent SOC workflow:

1. Identify and triage the security event.
2. Determine the affected endpoint and account.
3. Examine relevant Wazuh alerts and Linux logs.
4. Review timestamps, processes, and authentication context.
5. Assess potential security implications.
6. Determine severity and appropriate response.
7. Document evidence, findings, and lessons learned.

## Evidence Requirements

Each investigation includes relevant evidence where available:

- Wazuh alert JSON records
- Linux authentication and system logs
- Wazuh rule IDs and severity levels
- Event timestamps and affected accounts
- Relevant process and authentication details
- Supporting screenshots
- Investigation analysis and conclusions
- Recommended response actions

Sensitive information such as passwords, authentication tokens, private credentials, and unnecessary identifying information must never be published.

## Completion Criteria

An investigation is considered complete when its available evidence, technical analysis, severity assessment, and conclusions have been documented.

Not every authentication failure indicates malicious activity. Findings must distinguish observed events from suspected behavior and unsupported assumptions.

---

**Status:** All planned Linux-focused investigation records documented and completed.
