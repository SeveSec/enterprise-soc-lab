# Phase 4 - Group Policy and Security Auditing

**Status:** In Progress

## Objective

Configure Windows security auditing to establish endpoint and domain controller visibility in preparation for SIEM deployment, detection engineering, and centralized security monitoring.

## Group Policy Objects

| GPO | Linked OU |
|---|---|
| Workstation - Security Auditing | Workstations |
| Domain Controller - Security Auditing | Domain Controllers |

Dedicated GPOs were created instead of modifying the default domain policies to maintain separation between security configurations and simplify policy management and troubleshooting.

## Workstation Audit Configuration

| Audit Policy | Setting |
|---|---|
| Logon | Success and Failure |
| Logoff | Success |
| Special Logon | Success |
| Process Creation | Success |
| User Account Management | Success and Failure |
| Security Group Management | Success and Failure |
| Audit Policy Change | Success and Failure |
| Sensitive Privilege Use | Success and Failure |
| Security System Extension | Success and Failure |

Additional configurations:

- Advanced audit policy subcategory enforcement.
- Command-line logging for process creation events.

## Policy Verification

Used the following commands to apply and verify Group Policy:

```cmd
gpupdate /force
gpresult /r /scope computer
auditpol /get /category:*
```

| Command | Purpose |
|---|---|
| gpupdate /force | Forces Group Policy processing |
| gpresult /r /scope computer | Displays applied computer Group Policies |
| auditpol /get /category:* | Displays effective audit policy settings |

## Authentication Event Testing

Generated failed and successful authentication events on WS01 by intentionally entering an incorrect password before successfully logging in.

Reviewed the Windows Security log using Event Viewer.

| Timestamp | Event ID | Description |
|---|---|---|
| 19:38:03 | 4625 | Failed logon |
| 19:38:06 | 4625 | Failed logon |
| 19:38:11 | 4624 | Successful logon |

Test date: November 24, 2026.

This confirmed that workstation authentication auditing was functioning correctly.

Repeated authentication failures followed by a successful logon can be useful when investigating suspicious authentication activity. Additional context is required before classifying such activity as malicious.

## Domain Controller Audit Configuration

| Audit Policy | Setting |
|---|---|
| Credential Validation | Success and Failure |
| Kerberos Authentication Service | Success and Failure |
| Kerberos Service Ticket Operations | Success and Failure |
| User Account Management | Success and Failure |
| Security Group Management | Success and Failure |
| Directory Service Changes | Success and Failure |
| Logon | Success and Failure |
| Special Logon | Success |
| Process Creation | Success |
| Audit Policy Change | Success and Failure |

These policies were selected to establish visibility into domain authentication, account modifications, privilege usage, directory service changes, and security policy modifications.

## Troubleshooting

### Issue

The domain controller audit policies appeared in the Group Policy results report but were not reflected in the effective audit policy output.

Several configured subcategories continued to display "No Auditing" when queried using auditpol.

This created a potential security monitoring gap because a successfully applied GPO did not guarantee that the intended security events were being generated.

### Troubleshooting Performed

1. Verified that DC01 resides in the Domain Controllers OU.
2. Confirmed that the custom GPO appears under Applied Group Policy Objects.
3. Changed the custom GPO to Link Order 1.
4. Generated an HTML Group Policy results report.
5. Confirmed that the custom GPO was the winning policy.
6. Enabled advanced audit policy subcategory enforcement.
7. Verified the SCENoApplyLegacyAuditPolicy registry value was set to 0x1.
8. Reviewed the Group Policy Operational event log.
9. Found no visible critical events, errors, or warnings in the filtered operational log.
10. Restarted DC01.
11. Rechecked the effective audit policy configuration following the restart.
12. Confirmed that the Logon audit subcategory reflected the intended Success and Failure settings.

### Diagnostic Commands

```cmd
gpresult /h C:\gpo-report.html /f

reg query HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v SCENoApplyLegacyAuditPolicy

auditpol /get /category:*
```

### Troubleshooting Outcome

Following a restart of DC01, the Logon audit subcategory successfully reflected the configured Success and Failure settings.

Verification date: November 28, 2026.

This demonstrated that at least part of the intended audit configuration was successfully applied.

However, the exact root cause of the initial policy processing issue has not been definitively identified. Additional verification is required before marking the entire domain controller audit configuration as complete.

## Security Monitoring Integration

Following the initial audit policy implementation, additional security monitoring capabilities were introduced into the lab.

| Component | Status |
|---|---|
| Workstation authentication auditing | Verified |
| Domain controller audit policy | Partially Verified |
| Sysmon on WS01 | Deployed |
| Sysmon on DC01 | Deployed |
| Splunk Enterprise | Deployed |
| Universal Forwarder on WS01 | Deployed |
| Windows Event Log ingestion | Verified |
| Sysmon event ingestion | In Progress |
| Domain controller log forwarding | Pending |

Windows Event Logs from WS01 are now being forwarded to Splunk Enterprise for centralized security monitoring.

Sysmon provides additional endpoint telemetry to supplement native Windows security auditing.

## Current Status

Workstation security auditing has been successfully configured and validated through authentication event testing.

Domain controller security auditing has been partially verified following troubleshooting and a system restart.

The project has progressed to endpoint telemetry deployment and centralized SIEM implementation while remaining audit policy verification continues.

## Next Steps

- Verify all configured domain controller audit subcategories.
- Validate domain controller authentication and Kerberos event generation.
- Verify process creation and command-line auditing.
- Deploy the Splunk Universal Forwarder on DC01.
- Validate centralized domain controller security event ingestion.
- Develop SPL queries for authentication monitoring and suspicious account activity.
- Document any remaining audit policy discrepancies.

## Lessons Learned

- A GPO appearing as applied does not guarantee that every security setting is functioning as intended.
- Effective security controls must be independently verified.
- Group Policy reports, registry values, and event logs are useful troubleshooting resources.
- System restarts can help resolve policy application issues, but successful remediation does not necessarily establish the root cause.
- Security event generation should be validated before relying on SIEM-based detections.
- Native Windows security auditing and Sysmon provide complementary sources of endpoint visibility.
- Missing security telemetry can create monitoring blind spots.
- Troubleshooting findings should distinguish confirmed observations from assumptions and potential root causes.
