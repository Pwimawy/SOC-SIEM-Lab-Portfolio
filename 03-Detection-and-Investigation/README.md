# Detection and Investigation

## 1. Overview

This section documents security event detection, monitoring, and investigation activities conducted within the Wazuh home SOC lab.

The objective is to demonstrate practical SOC analyst skills in identifying suspicious behavior, examining security events, interpreting SIEM alerts, analyzing endpoint telemetry, and documenting evidence-based investigation findings across Linux and Windows environments.

## 2. Investigation Areas

### Linux Security Events

Focus areas:

- Failed authentication attempts
- PAM authentication failures
- Sudo authentication failures
- Privilege-related activity
- Suspicious command execution
- Linux system security events

### Windows Security Events

Focus areas:

- Failed logon attempts (Event ID 4625)
- Successful authentication (Event ID 4624)
- User account creation and deletion
- Security group membership changes
- Windows security auditing
- Account and authentication activity

### Cross-Platform Event Analysis

Focus areas:

- Linux and Windows authentication telemetry
- Understanding event descriptions
- Identifying relevant Windows Event IDs and Wazuh rule IDs
- Examining timestamps and affected accounts
- Comparing authentication sources and contexts
- Evaluating potential relationships between events
- Assessing alert severity and potential impact
- Distinguishing normal activity from suspicious behavior

## 3. Investigation Methodology

Each investigation follows a consistent SOC workflow:

1. Identify and triage the security event.
2. Determine the affected endpoint and account.
3. Examine available event and SIEM evidence.
4. Establish the event timeline.
5. Analyze potentially suspicious behavior.
6. Assess severity and potential impact.
7. Determine appropriate response or recommendations.
8. Document findings, evidence, and lessons learned.

Investigations prioritize evidence-based conclusions and distinguish confirmed observations from assumptions or unverified interpretations.

## 4. Investigation Records

| Case ID | Investigation | Status |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | Finished |
| 002 | Windows Failed Logon — Event ID 4625 | Finished |
| 003 | Windows Account Management Events | Finished |
| 004 | Windows User Account Creation | Finished |
| 005 | Windows Local Administrators Group — User Addition | Finished |
| 006 | Windows Local Administrators Group — User Removal | Finished |
| 007 | Windows User Account Deletion | Finished |
| 008 | Linux Authentication Failure and Host Security Audit | Finished |
| 009 | Windows Authentication Pattern Investigation | Finished |
| 010 | Cross-Platform Suspicious Authentication Correlation | Finished |

**Total documented investigations: 10**

## 5. Evidence Standards

Investigation records include relevant evidence where available:

- Wazuh alert JSON records
- Windows Security Event XML records
- Windows Event IDs and Wazuh rule IDs
- Original event timestamps and alert timestamps
- Affected endpoints and account context
- Relevant authentication and process information
- Sanitized screenshots
- Investigation timelines
- Severity assessments and conclusions

Sensitive information such as passwords, authentication tokens, private credentials, and unnecessary identifying information must never be published.

Evidence is retained in structured formats where possible, with screenshots organized in the repository's root-level `screenshots/` directory.

## 6. Completion Criteria

An investigation is considered complete when:

- Relevant security events have been identified and examined.
- Available evidence has been collected and organized.
- The event timeline and affected systems have been documented.
- Severity and potential impact have been assessed.
- Findings and conclusions are supported by available evidence.
- Recommended response actions or lessons learned have been documented.

Not every investigation must establish malicious activity. A documented finding that no reliable correlation or evidence of compromise was established is also a valid investigation outcome.

---

**Status:** All 10 planned SOC case studies documented and completed.
