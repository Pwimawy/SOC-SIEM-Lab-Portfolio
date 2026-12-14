# SOC Analyst Case Studies

## Overview

This section presents ten individual security investigations conducted within a virtualized home Security Operations Center (SOC) lab using Wazuh SIEM.

Each case study documents a specific security event or activity observed across monitored Linux and Windows endpoints. Investigations follow a structured SOC workflow, covering alert identification, event analysis, evidence collection, timeline reconstruction, severity assessment, and recommended response.

The objective is to demonstrate practical skills in security monitoring, alert triage, log analysis, threat detection, and incident investigation.

## Case Study Index

| Case | Investigation | Platform | Primary Event / Focus |
|---|---|---|---|
| 001 | Linux Failed Sudo Attempts | Linux | Wazuh Rule 5404 — Failed sudo authentication |
| 002 | Windows Failed Logon | Windows | Event ID 4625 — Failed logon |
| 003 | Windows Successful Logon Analysis | Windows | Event ID 4624 — Successful logon |
| 004 | Windows Account Creation | Windows | Event ID 4720 — User account created |
| 005 | Windows Administrative Group Modification | Windows | Event ID 4732 — Member added to security-enabled local group |
| 006 | Windows Administrative Group Removal | Windows | Event ID 4733 — Member removed from security-enabled local group |
| 007 | Windows Account Deletion | Windows | Event ID 4726 — User account deleted |
| 008 | Linux Authentication Failure Analysis | Linux | Failed authentication activity and related system logs |
| 009 | Windows Authentication Pattern Investigation | Windows | Authentication patterns and related security events |
| 010 | Cross-Platform Suspicious Authentication Correlation | Linux / Windows | Correlation of authentication activity across endpoints |

## Investigation Methodology

Each case study follows a consistent investigation process:

1. **Alert Identification** – Identify the relevant security alert or event in Wazuh.
2. **Initial Triage** – Review the alert severity, event description, affected endpoint, and available context.
3. **Evidence Collection** – Retrieve relevant Wazuh alert data and supporting endpoint logs.
4. **Event Analysis** – Examine timestamps, usernames, source information, event IDs, and related activity.
5. **Timeline Reconstruction** – Establish the sequence of relevant events.
6. **Severity Assessment** – Evaluate the potential impact and determine whether the activity is benign, suspicious, or malicious.
7. **Recommended Response** – Document appropriate containment, investigation, or remediation actions.
8. **Conclusion** – Summarize findings and record relevant lessons learned.

## Evidence and Documentation

Each investigation contains its own documentation and supporting evidence.

```text
05-SOC-Case-Studies/
├── README.md
├── case-study-template.md
├── case-001-linux-failed-sudo/
│   ├── README.md
│   └── evidence/
├── case-002-windows-failed-logon/
│   ├── README.md
│   └── evidence/
├── case-003-windows-successful-logon/
│   ├── README.md
│   └── evidence/
├── case-004-windows-account-creation/
│   ├── README.md
│   └── evidence/
├── case-005-windows-admin-group-addition/
│   ├── README.md
│   └── evidence/
├── case-006-windows-admin-group-removal/
│   ├── README.md
│   └── evidence/
├── case-007-windows-account-deletion/
│   ├── README.md
│   └── evidence/
├── case-008-linux-authentication-failures/
│   ├── README.md
│   └── evidence/
├── case-009-windows-authentication-patterns/
│   ├── README.md
│   └── evidence/
└── case-010-cross-platform-auth-correlation/
    ├── README.md
    └── evidence/
```

Supporting visual documentation, including Wazuh dashboard screenshots, is maintained in the repository's central `screenshots/` directory.

Evidence files are stored separately from screenshots to preserve the underlying event data used during analysis.

## Skills Demonstrated

These investigations demonstrate practical experience with:

- SIEM monitoring and alert triage using Wazuh
- Linux and Windows security event analysis
- Authentication and authorization monitoring
- Privilege escalation detection
- Windows account and group management auditing
- Log analysis and event correlation
- Incident severity assessment
- Evidence collection and documentation
- Incident response recommendations
- Cross-platform security monitoring

## Investigation Scope

The ten case studies cover three primary areas of security monitoring:

**1. Authentication and Access Monitoring**
- Failed and successful logon activity
- Linux authentication failures
- Suspicious authentication patterns

**2. Privilege and Account Management**
- Failed sudo authentication
- Windows account creation and deletion
- Administrative group membership changes

**3. Security Event Correlation**
- Relationship between multiple authentication events
- Cross-platform activity analysis
- Investigation of suspicious patterns across monitored endpoints

## Disclaimer

All investigations are conducted within an isolated, authorized home
