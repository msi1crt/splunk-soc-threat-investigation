## Project Overview

This project documents the design and implementation of a hands-on Security Information and Event Management (SIEM) lab using **Splunk Enterprise** and a Windows virtual machine.

The lab focuses on collecting real Windows security telemetry, generating controlled security events, developing detection rules using Splunk Processing Language (SPL), and investigating potentially suspicious activity.

The project progresses from fundamental log analysis to advanced endpoint monitoring, network threat detection, multi-event correlation, and risk-based alert prioritisation.

All simulated security activities were performed in a controlled lab environment.

## Lab Environment & Technologies

| Technology | Purpose |
|---|---|
| Splunk Enterprise | Centralised log analysis, searching, detections and alerts |
| Splunk Universal Forwarder | Windows event collection and forwarding |
| Windows Virtual Machine | Endpoint monitoring and controlled activity generation |
| UTM | Windows virtualisation on macOS |
| Windows Event Logs | Authentication, process, service and security monitoring |
| PowerShell | Generating controlled events and investigating endpoint activity |
| Wireshark & TShark | Packet capture and network telemetry extraction |
| Netcat | Controlled TCP transfer testing |
| SPL | Log searching, aggregation, correlation and detection engineering |

## Lab Architecture

```text
Mac Host
│
├── Splunk Enterprise
│   ├── Log ingestion
│   ├── SPL searches
│   ├── Detection rules
│   └── Alert monitoring
│
└── Windows Virtual Machine (UTM)
    │
    ├── Windows Security Logs
    ├── Windows System Logs
    ├── Windows Application Logs
    ├── PowerShell Operational Logs
    ├── Microsoft Defender Logs
    └── DNS Client Logs
         │
         ▼
    Splunk Universal Forwarder
         │
         ▼
    Splunk Enterprise
```

Additional network telemetry was collected using Windows Filtering Platform auditing and Wireshark/TShark.

## Project Objectives

- Configure centralised Windows security log collection.
- Develop proficiency in Splunk Processing Language.
- Investigate Windows authentication and process activity.
- Build and validate threshold-based security detections.
- Correlate events across different Windows log sources.
- Investigate suspicious PowerShell and persistence activity.
- Analyse network connections, DNS anomalies and beacon-like behaviour.
- Develop multi-stage detection and risk-based prioritisation logic.
- Document findings using a structured SOC investigation methodology.

## Project Phases

| Phase | Focus |
|---|---|
| 1 | SPL Foundations and Windows Event Analysis |
| 2 | Windows Telemetry Collection and Expansion |
| 3 | SOC Investigations and Triage |
| 4 | Authentication Detection Engineering |
| 5 | Advanced Endpoint and Persistence Detection |
| 6 | Network Monitoring and Threat Detection |
| 7 | Multi-Stage Correlation and Risk-Based Alerting |

## Featured Security Investigations

### 1. Brute-Force Authentication Detection

**Windows Event ID:** 4625

Developed a threshold-based detection identifying five or more failed authentication attempts against an account within a five-minute window.

The detection was tested using controlled authentication failures and converted into a scheduled Splunk alert.

**Skills demonstrated:** SPL aggregation, time-window analysis, detection thresholds, alert configuration and validation.

### 2. Account Creation and Privilege Escalation Monitoring

**Windows Event IDs:** 4720, 4732

Correlated account creation with subsequent membership changes to the local Administrators group.

A controlled test demonstrated administrative membership being assigned approximately 169 seconds after account creation.

**Skills demonstrated:** Identity-event correlation, SID analysis, Windows auditing and privilege-change monitoring.

### 3. Command-and-Control Beaconing Pattern Detection

**Windows Event ID:** 5156

Developed a behavioural detection for regularly spaced outbound connections.

A controlled simulation generated repeated TCP connections approximately every ten seconds. Splunk calculated an average interval of 10.03 seconds with a standard deviation of approximately 0.02 seconds.

**Skills demonstrated:** Network telemetry analysis, `streamstats`, time-gap calculations, standard deviation and false-positive analysis.

### 4. Multi-Stage Security Event Correlation

**Windows Event IDs:** 4625, 4624, 4688, 4698

Developed a correlation search combining authentication failures, successful login, suspicious PowerShell execution and scheduled-task creation within a 30-minute window.

The controlled test successfully produced a high-severity result.

**Skills demonstrated:** Multi-event correlation, event classification, SPL aggregation and attack-sequence investigation.

### 5. Risk-Based Threat Prioritisation

Developed a prototype risk-scoring model combining authentication failures, suspicious PowerShell activity, persistence indicators and administrator-group changes.

The model incorporates asset criticality using a Splunk CSV lookup and assigns Low, Medium, High or Critical severity based on cumulative risk.

**Skills demonstrated:** Risk-based alerting, asset enrichment, deduplication, severity classification and detection tuning.

## Investigation Methodology

The project follows a structured SOC investigation process:

1. Identify the suspicious event or detection.
2. Establish the affected user, host, source and timestamp.
3. Review surrounding security telemetry.
4. Correlate related events across available log sources.
5. Determine the scope and potential impact.
6. Evaluate benign explanations and false positives.
7. Document an evidence-based conclusion and appropriate next action.

## Limitations

This is a controlled, single-endpoint security monitoring lab rather than a production SOC deployment.

Detection thresholds and risk-scoring weights were selected for laboratory validation and would require additional baselining and tuning before production use.

Simulated suspicious behaviour does not necessarily indicate an actual compromise. Detection results are evaluated in their investigative context.

## Project Documentation

Individual investigation reports, SPL queries, screenshots and detection-validation notes will be organised into the corresponding project-phase folders.

## Skills Demonstrated

**SIEM:** Splunk Enterprise, log ingestion, searching and alerting.

**Detection Engineering:** SPL, thresholds, behavioural detections, multi-event correlation and risk scoring.

**Windows Security:** Authentication auditing, process creation, PowerShell telemetry, service monitoring and account-management events.

**Network Security:** Windows Filtering Platform, DNS analysis, outbound connection monitoring and traffic-volume analysis.

**SOC Operations:** Alert triage, timeline reconstruction, evidence correlation, false-positive analysis and incident documentation.

---

*This repository documents practical cybersecurity learning through independently operated laboratory exercises and controlled security simulations.*
