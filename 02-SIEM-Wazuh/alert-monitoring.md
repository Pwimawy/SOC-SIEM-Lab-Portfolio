# Wazuh Alert Monitoring

## 1. Overview

This document outlines the alert monitoring activities planned for the home SOC lab using Wazuh.

The objective is to monitor endpoint security events, identify potentially suspicious activity, and document findings for further investigation.

## 2. Monitoring Architecture

The lab uses a centralized Wazuh deployment.

- **Wazuh Manager:** Receives and analyzes security events from registered agents.
- **Wazuh Agents:** Collect security-related data from monitored endpoints.
- **Wazuh Dashboard:** Provides the interface for reviewing security information and alerts.
- **Wazuh Indexer:** Stores and indexes data for searching and analysis.

## 3. Monitoring Scope

The following security activities are included in the lab's monitoring objectives:

| Category | Events of Interest | Endpoint |
|---|---|---|
| Authentication | Failed login attempts | Linux / Windows |
| Privilege Activity | Failed sudo attempts | Linux |
| Account Management | Account creation and deletion | Windows |
| Group Management | Security group membership changes | Windows |
| File Integrity | File modifications | Linux / Windows |
| Suspicious Activity | Repeated or unusual authentication behavior | Linux / Windows |

## 4. Alert Investigation Workflow

The intended monitoring and investigation workflow is:

1. Review incoming security alerts.
2. Identify the affected endpoint.
3. Examine the event details and timestamps.
4. Determine the activity that triggered the alert.
5. Correlate related events when available.
6. Assess severity and potential impact.
7. Document findings and recommended actions.

## 5. Alert Prioritization

Alerts will be assessed using the following considerations:

- Severity assigned by the detection rule.
- Number and frequency of related events.
- Affected account and endpoint.
- Whether the activity was successful or unsuccessful.
- Presence of additional suspicious behavior.
- Potential impact on the monitored system.

Alert severity alone will not determine the final incident priority.

## 6. Investigation Documentation

Each completed investigation should record:

- Case identification number
- Date and time of the event
- Affected endpoint
- Alert description
- Wazuh rule ID and severity
- Relevant event evidence
- Investigation findings
- Severity assessment
- Recommended response
- Lessons learned

## 7. Current Implementation Status

The Wazuh Manager service has been verified as active and running.

The Linux endpoint was reported as Active, while the Windows endpoint was reported as Disconnected during the latest agent status check.

Actual alert monitoring and event collection will be documented through individual investigation case studies.

## 8. Planned Investigation Scenarios

- Linux failed sudo authentication
- Windows failed logon attempts
- Windows account creation and deletion
- Windows security group membership changes
- Repeated authentication failures
- Suspicious endpoint activity

---

**Status:** Monitoring scope and investigation workflow documented. Further alert validation and investigation evidence pending.
