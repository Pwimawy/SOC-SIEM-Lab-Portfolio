# Detection and Investigation

## 1. Overview

This section documents security event detection and investigation activities conducted within the home SOC lab.

The objective is to develop practical experience identifying suspicious behavior, examining security events, interpreting alerts, and documenting investigation findings.

## 2. Investigation Areas

### Linux Security Events

Focus areas:

- Failed authentication attempts
- Sudo authentication failures
- Privilege-related activity
- Suspicious command execution
- Linux system security events

### Windows Security Events

Focus areas:

- Failed logon attempts
- Successful authentication
- User account creation and deletion
- Security group membership changes
- Windows security auditing

### Event Analysis

Focus areas:

- Understanding event descriptions
- Identifying relevant event IDs and Wazuh rule IDs
- Examining timestamps and affected accounts
- Correlating related events
- Assessing alert severity
- Distinguishing normal activity from suspicious behavior

## 3. Investigation Methodology

Each investigation will follow a consistent process:

1. Identify the security event.
2. Determine the affected endpoint and account.
3. Examine the available event evidence.
4. Establish the sequence of activity.
5. Identify potentially suspicious behavior.
6. Assess severity and potential impact.
7. Document findings and recommended actions.

## 4. Investigation Records

| Case ID | Investigation | Status |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | In progress |
| 002 | Windows Failed Logon — Event ID 4625 | In progress |
| 003 | Windows Account Management Events | Planned |
| 004 | Suspicious Authentication Activity | Planned |

## 5. Evidence Standards

Investigation records should include:

- Relevant Wazuh alerts
- Event IDs and rule IDs
- Timestamps
- Affected endpoint and account
- Relevant log evidence
- Screenshots where appropriate
- Analysis and conclusions

Sensitive information such as passwords, authentication tokens, and private credentials must never be published.

## 6. Completion Criteria

An investigation will only be marked complete when its evidence, analysis, severity assessment, and conclusions have been documented and reviewed.

---

**Status:** Investigation framework established. Individual case studies are being developed.
