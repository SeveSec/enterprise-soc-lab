# Phase 7 - Windows Log Forwarding

**Status:** In Progress

## Objective

Configure centralized Windows event collection using the Splunk Universal Forwarder to establish security visibility across the enterprise environment.

## Deployment Configuration

| Component | Configuration |
|---|---|
| Source Endpoint | WS01 |
| Destination | SIEM01 |
| SIEM Address | 192.168.213.40 |
| Receiving Port | TCP 9997 |
| Forwarding Agent | Splunk Universal Forwarder |

## Universal Forwarder Installation

Installed the Splunk Universal Forwarder on WS01 and configured SIEM01 as the receiving indexer.

Verified that the forwarding service was running:

```powershell
Get-Service -Name SplunkForwarder
```

Verified the active forwarding connection:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk.exe list forward-server
```

Confirmed an active connection to 192.168.213.40:9997.

## Log Collection Configuration

Configured the following file:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

```ini
[WinEventLog://Security]
disabled = 0
index = wineventlog
renderXml = true

[WinEventLog://System]
disabled = 0
index = wineventlog
renderXml = true

[WinEventLog://Application]
disabled = 0
index = wineventlog
renderXml = true

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon
renderXml = true
```

Restarted the forwarding service to apply the configuration:

```powershell
Restart-Service SplunkForwarder
```

## Ingestion Validation

Used Splunk Search Processing Language (SPL) to validate incoming telemetry:

```spl
(index=wineventlog OR index=sysmon)
| stats count by index, host, sourcetype
```

Verified forwarder communication through Splunk internal logs:

```spl
index=_internal host=WS01
```

Initial validation confirmed approximately 6,470 indexed Windows events.

## Current Status

| Component | Status |
|---|---|
| WS01 Universal Forwarder | Operational |
| Forwarder Connectivity | Verified |
| Windows Event Log Ingestion | Verified |
| Sysmon Ingestion | In Progress |
| Domain Controller Forwarding | Pending |

## Next Steps

- Validate Sysmon ingestion.
- Deploy the Universal Forwarder on DC01.
- Generate authentication and account activity using Active Directory users.
- Perform controlled security testing using Kali Linux.
- Analyze security telemetry using SPL.
- Develop detection rules mapped to MITRE ATT&CK.
