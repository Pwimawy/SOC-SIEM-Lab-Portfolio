# Windows Security Event Investigations

## Overview

This directory contains investigations involving Windows security events collected by Wazuh.

## Investigation Scope

- Failed logon attempts
- Successful logons
- User account creation and deletion
- Security group membership changes
- Authentication patterns
- Windows security auditing

## Relevant Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | User account created |
| 4726 | User account deleted |
| 4732 | Member added to security-enabled local group |
| 4733 | Member removed from security-enabled local group |

## Investigation Records

| Case | Event | Status |
|---|---|---|
| 002 | Windows Failed Logon (4625) | In progress |
| 003 | Windows Account Management | Planned |

## Evidence Requirements

Document event details, affected accounts, timestamps, logon information, relevant Wazuh alerts, findings, and recommended actions.

**Status:** Investigation directory established. Additional cases planned.
