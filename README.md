# Home SOC & SIEM Detection Lab

## Project Overview
A hands-on Security Operations Center (SOC) lab built to collect, monitor, search, and investigate security events using Splunk Enterprise.

The lab demonstrates Windows endpoint monitoring, Sysmon telemetry, Linux authentication log collection, and basic security detection using Splunk Search Processing Language (SPL).

## Tools & Technologies
- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- Windows Event Logs
- Ubuntu Linux
- Kali Linux
- VirtualBox
- SPL (Search Processing Language)

## Lab Architecture

Windows 11 → Splunk Universal Forwarder → Splunk Enterprise (Kali Linux)**

Ubuntu Linux → Authentication/System Logs → Splunk Enterprise**

## Data Sources Collected
- Windows Security Events
- Windows System Events
- Windows Application Events
- Sysmon Operational Events
- Ubuntu `/var/log/auth.log`
- Ubuntu `/var/log/syslog`

## Detection Use Case: Encoded PowerShell Execution

Objective: Identify PowerShell command execution using encoded-command indicators.

Search query:

```spl
index=soc_lab "Microsoft-Windows-Sysmon/Operational" "EncodedCommand"
```

**Validation:** Generated a harmless encoded PowerShell command that executes `Get-Date`. Confirmed that the event appeared in Splunk search results.

## Linux Authentication Log Investigation

Example search:

```spl
index=soc_lab host=ubuntu source="/var/log/auth.log"
```

Used to investigate authentication activity, including SSH and sudo-related events.

## Project Evidence
Screenshots will demonstrate:
- Splunk Enterprise dashboard
- Windows and Ubuntu log ingestion
- Sysmon event collection
- Encoded PowerShell test event
- Linux authentication events

## Skills Demonstrated
- SIEM configuration and log ingestion
- Windows endpoint monitoring
- Sysmon event analysis
- Linux authentication log investigation
- SPL search and filtering
- Basic security detection and validation
- Virtual lab deployment and troubleshooting

## Future Improvements
- Failed login and brute-force detection
- Additional MITRE ATT&CK mappings
- SOC monitoring dashboard
- Alert configuration
- Incident investigation reports

## Disclaimer
This project was developed in a personal virtual lab. All security testing was performed on systems under my control.

