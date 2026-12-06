# Phase 5 - Sysmon Deployment

**Status:** Completed (Local Deployment and Validation)

## Objective

Deploy Microsoft Sysmon across the enterprise environment to enhance endpoint visibility and establish detailed security telemetry for detection engineering, threat hunting, and incident response.

Sysmon supplements native Windows security auditing by providing additional information about process execution, network connections, DNS queries, file activity, and other system operations, depending on its configuration.

## Deployment Environment

| Hostname | Operating System | Role | Status |
|---|---|---|---|
| WS01 | Windows 11 Pro | Enterprise Workstation | Deployed |
| DC01 | Windows Server 2019 | Domain Controller | Deployed |

## Tools and Resources

| Tool | Purpose |
|---|---|
| Microsoft Sysinternals Sysmon | Endpoint telemetry collection |
| SwiftOnSecurity Sysmon Configuration | Community-maintained monitoring configuration |
| Windows Event Viewer | Local event inspection and validation |
| PowerShell | Installation and administration |
| MITRE ATT&CK | Adversarial technique classification |

### Official Resources

- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [SwiftOnSecurity Sysmon Configuration](https://github.com/SwiftOnSecurity/sysmon-config)
- [MITRE ATT&CK](https://attack.mitre.org/)

## Installation Preparation

Downloaded the Sysmon installation files and SwiftOnSecurity configuration to the physical host machine.

VMware shared folders were temporarily used to transfer the required files into the Windows virtual machines.

The following directory was created on each endpoint:

```text
C:\Tools\Sysmon
```

Required files:

```text
C:\Tools\Sysmon\
├── Sysmon64.exe
└── sysmonconfig-export.xml
```

The shared folder was configured with read-only access to reduce unnecessary exposure of the host filesystem.

## Sysmon Installation

Opened PowerShell with administrative privileges and navigated to the installation directory.

```powershell
cd C:\Tools\Sysmon
```

Installed Sysmon using the SwiftOnSecurity configuration:

```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

### Command Breakdown

| Parameter | Purpose |
|---|---|
| Sysmon64.exe | Executes the 64-bit Sysmon utility |
| -accepteula | Accepts the software license agreement |
| -i | Installs the Sysmon service and driver |
| sysmonconfig-export.xml | Specifies the monitoring configuration |

The installation was performed on both WS01 and DC01.

## Configuration Strategy

The SwiftOnSecurity configuration was selected as an initial monitoring baseline to provide useful endpoint telemetry while filtering common sources of unnecessary event noise.

Rather than collecting every available system event, the configuration uses filtering rules to balance security visibility, event volume, and resource utilization.

Future configuration changes will be evaluated based on detection requirements and observed monitoring gaps.

## Event Log Location

Sysmon events were reviewed using Windows Event Viewer:

```text
Applications and Services Logs
└── Microsoft
    └── Windows
        └── Sysmon
            └── Operational
```

Event channel:

```text
Microsoft-Windows-Sysmon/Operational
```

This channel will serve as the Sysmon data source for centralized log collection through the Splunk Universal Forwarder.

## Event ID Reference

| Event ID | Description | Security Use Case |
|---|---|---|
| 1 | Process Creation | Suspicious command execution and process analysis |
| 3 | Network Connection | Suspicious outbound connections |
| 5 | Process Terminated | Process lifecycle analysis |
| 7 | Image Loaded | Suspicious DLL loading |
| 8 | CreateRemoteThread | Potential process injection |
| 10 | Process Access | Potential credential access |
| 11 | File Create | Suspicious file creation |
| 12 | Registry Object Added or Deleted | Registry modification monitoring |
| 13 | Registry Value Set | Potential persistence mechanisms |
| 22 | DNS Query | Suspicious domain resolution |
| 25 | Process Tampering | Potential process manipulation |

The table represents relevant Sysmon monitoring capabilities. Actual event collection depends on the active configuration, and not every listed event type has been independently validated.

## Event Validation

Reviewed locally generated Sysmon events on WS01 to confirm that the service was collecting endpoint telemetry.

| Event ID | Description | Validation Status |
|---|---|---|
| 1 | Process Creation | Verified |
| 5 | Process Terminated | Verified |
| 22 | DNS Query | Verified |

Sysmon deployment and local operation were also confirmed on DC01.

## Security Analysis Exercise

### Process Creation and Account Discovery

Executed the following command from Command Prompt on WS01:

```cmd
whoami /all
```

The command displays information about the current user, security identifiers, group memberships, privileges, and access token.

Reviewed the corresponding Sysmon Event ID 1 to examine process execution details.

### Observed Event Information

| Field | Observed Value |
|---|---|
| Hostname | WS01 |
| Event ID | 1 |
| Event Type | Process Creation |
| Process | whoami.exe |
| Command Line | whoami /all |
| Parent Process | cmd.exe |
| User | WS01\localadmin |
| Integrity Level | Medium |
| Process ID | 6836 |
| Parent Process ID | 9320 |

Test date: November 28, 2026.

### MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1033 | System Owner/User Discovery |
| T1069 | Permission Groups Discovery |

Although these techniques are commonly associated with adversarial discovery activity, the observed execution was intentionally generated within the lab for educational purposes.

The presence of a discovery command alone does not establish malicious intent.

## Process Relationship Analysis

Sysmon process creation events provide information that can help reconstruct parent-child process relationships.

Observed process relationship:

```text
cmd.exe
└── whoami.exe
```

In this exercise, the command was manually executed by an authorized lab user.

However, the same command launched through an unexpected parent process could warrant additional investigation.

### Hypothetical Suspicious Process Chain

```text
OUTLOOK.EXE
└── WINWORD.EXE
    └── powershell.exe
        └── whoami.exe
```

This hypothetical process chain was evaluated as a security investigation exercise.

Potential areas of investigation include:

- Email attachments and potential phishing activity.
- Unexpected Microsoft Office child processes.
- PowerShell command-line arguments.
- Account and permission discovery activity.
- Outbound network connections.
- File creation and persistence activity.
- User and process execution context.

The process chain could indicate suspicious behavior, but additional evidence would be required to confirm an attack.

This scenario was discussed analytically and was not executed as an actual attack simulation.

## Incident Response Considerations

During the hypothetical investigation, potential response actions included:

1. Reviewing the originating process and command-line arguments.
2. Examining parent-child process relationships.
3. Investigating associated network activity.
4. Identifying the affected user and endpoint.
5. Preserving relevant logs and volatile evidence.
6. Evaluating whether endpoint isolation is necessary.
7. Determining the scope and potential impact of the activity.

Response decisions should be based on available evidence, organizational procedures, and the severity of the suspected incident.

## SIEM Integration

Sysmon telemetry will be forwarded to Splunk Enterprise using the Splunk Universal Forwarder.

Intended log collection architecture:

```text
Windows Endpoint
       |
       v
Sysmon Service and Driver
       |
       v
Sysmon Operational Event Log
       |
       v
Splunk Universal Forwarder
       |
       | TCP 9997
       v
Splunk Enterprise (SIEM01)
       |
       v
Sysmon Index
```

A dedicated Splunk index named `sysmon` has been created to separate Sysmon telemetry from native Windows Event Logs.

## Current Status

| Implementation | Status |
|---|---|
| Sysmon installation on WS01 | Completed |
| Sysmon installation on DC01 | Completed |
| SwiftOnSecurity configuration | Implemented |
| Local event generation | Verified |
| Process creation analysis | Completed |
| MITRE ATT&CK mapping exercise | Completed |
| Splunk Sysmon index creation | Completed |
| WS01 Sysmon forwarding configuration | Configured |
| Centralized Sysmon ingestion | Troubleshooting |
| DC01 Sysmon forwarding | Pending |

Local Sysmon deployment has been successfully completed. Centralized Sysmon ingestion remains under investigation and will be documented separately during the SIEM integration phase.

## Lessons Learned

- Sysmon provides detailed endpoint telemetry that supplements native Windows security auditing.
- Parent-child process relationships provide valuable context during security investigations.
- Command-line arguments can reveal the purpose of process execution.
- Legitimate administrative commands can also be used by adversaries.
- MITRE ATT&CK mapping helps categorize observed behavior but does not independently establish malicious intent.
- Local event generation and centralized SIEM ingestion must be independently verified.
- Security monitoring configurations should balance visibility, event noise, and resource utilization.
- Confirmed evidence should be distinguished from investigative hypotheses.

## Next Steps

- Resolve Sysmon ingestion into Splunk Enterprise.
- Deploy the Splunk Universal Forwarder on DC01.
- Validate centralized endpoint telemetry.
- Develop SPL queries for process creation analysis.
- Create detections for suspicious PowerShell execution.
- Investigate abnormal parent-child process relationships.
- Perform controlled adversarial simulations.
- Map detection rules to MITRE ATT&CK techniques.
