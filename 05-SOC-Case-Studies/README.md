# SOC Analyst Case Studies

## Overview

This section presents structured security investigations conducted within the home SOC lab using Wazuh.

Each case study follows a consistent SOC investigation workflow, from initial alert identification to evidence collection, event analysis, severity assessment, and recommended response.

Individual investigations are maintained in dedicated directories containing the investigation report and supporting evidence.

## Case Study Index

| Case ID | Investigation | Platform |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | Linux / Wazuh |
| 002 | Windows Failed Logon — Event ID 4625 | Windows / Wazuh |
| 003 | Windows Account Management Events | Windows / Wazuh |
| 004 | Suspicious Authentication Activity | Linux / Windows |

Each case study includes an investigation report, relevant technical evidence, event analysis, severity assessment, and recommended response.

## Repository Organization

```text
05-SOC-Case-Studies/
├── README.md
├── case-study-template.md
│
├── case-001-linux-failed-sudo/
│   ├── README.md
│   └── evidence/
│       ├── sudo-failed-attempt.json
│       └── screenshots/
│
├── case-002-windows-failed-logon/
│   ├── README.md
│   └── evidence/
│
├── case-003-windows-account-management/
│   ├── README.md
│   └── evidence/
│
└── case-004-suspicious-authentication/
    ├── README.md
    └── evidence/
```

## Investigation Methodology

Each investigation follows these stages:

1. Alert identification and initial triage
2. Endpoint and event identification
3. Evidence collection
4. Event analysis and timeline reconstruction
5. Assessment of potential security impact
6. Severity classification
7. Recommended containment or remediation
8. Investigation conclusion and lessons learned

## Evidence and Reporting Standards

- Findings are based on observable lab evidence.
- Original event details and timestamps are preserved where available.
- JSON artifacts provide structured technical evidence.
- Screenshots provide visual evidence of monitoring and investigation activity.
- Confirmed observations are distinguished from assumptions.
- Severity assessments include supporting justification.
- Sensitive information is excluded from published evidence.
- Controlled lab simulations are identified as such.

## Case Study Outcomes

The case studies demonstrate practical SOC Analyst capabilities in security alert interpretation, endpoint monitoring, event investigation, risk assessment, evidence handling, and technical reporting.

Each completed investigation includes its supporting evidence and documented findings.
