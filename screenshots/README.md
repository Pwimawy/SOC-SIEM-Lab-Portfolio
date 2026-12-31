# SOC Lab Screenshots and Evidence

## Overview

This directory contains visual evidence supporting the SOC lab architecture, Wazuh configuration, endpoint monitoring, security alerts, and investigation activities.

The screenshots document practical work performed within the home SOC lab and provide supporting visual references for the technical documentation and SOC case studies.

All screenshots are maintained centrally in this directory and referenced by the relevant investigation reports.

## Evidence Categories

| Category | Screenshot Numbers | Description |
|---|---|---|
| Lab Architecture and Environment | 01 | Virtual machines and lab environment |
| Wazuh Management and Monitoring | 02–06 | Manager status, agent connectivity, dashboard, and endpoint management |
| Linux Endpoint Monitoring | 07–09 | Linux agent details and sudo authentication events |
| Windows Endpoint and Security Auditing | 10–16 | Windows system information, audit policy, and authentication monitoring |
| Windows Account and Group Management | 17–24 | Account creation, administrative group changes, and account deletion |
| Linux Authentication Investigation | 25 | Wazuh evidence for Linux authentication failure |
| Windows Authentication Investigation | 26–29 | Wazuh alert details and Windows authentication event evidence |

## Screenshot Naming Convention

All screenshots follow a sequential numbering convention with descriptive filenames.

**Format:**

`NN-description.jpeg`

Where:

- `NN` represents the sequential screenshot number.
- `description` identifies the system, event, or evidence being documented.
- `.jpeg` is the standard image file extension used throughout this repository.

### Examples

| Filename | Evidence |
|---|---|
| `01-lab-virtual-machines.jpeg` | SOC lab virtual machines |
| `02-wazuh-manager-status.jpeg` | Wazuh Manager service status |
| `08-linux-sudo-events.jpeg` | Linux sudo authentication events |
| `12-windows-failed-logon-event.jpeg` | Windows failed logon event |
| `18-windows-account-creation-wazuh-details.jpeg` | Wazuh account creation alert details |
| `29-windows-successful-logon-event.jpeg` | Windows successful logon event |

New screenshots should continue the existing numbering sequence and use descriptive filenames consistent with the established convention.

## Evidence Handling

- Capture screenshots from the actual lab environment.
- Ensure each screenshot supports the corresponding technical documentation or investigation.
- Sanitize passwords, tokens, personal information, and sensitive system details before publication.
- Avoid editing evidence in ways that alter its technical meaning.
- Preserve the original event context wherever possible.
- Reference relevant screenshots from their corresponding case-study README files.
- Keep JSON and XML event records in the appropriate case-study evidence directories rather than treating screenshots as replacements for original event data.

## Evidence Standard

Screenshots provide visual confirmation and supporting context for SOC investigations.

They supplement, but do not replace:

- Original Wazuh alert JSON records.
- Windows Security Event Log records.
- Linux authentication and system logs.
- Event timestamps and technical identifiers.
- Investigation analysis and conclusions.

All evidence should be reviewed for accuracy, relevance, and sensitive information before being published.

---

**Status:** 29 numbered JPEG evidence files documenting the SOC lab environment and security investigations.
