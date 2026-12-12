# Phase 1 — SPL Foundations

## Overview

This phase focuses on developing fundamental Splunk Processing Language (SPL) skills using real Windows security events generated within a controlled Windows virtual machine.

## Tasks Covered

| Task | Investigation | Key Skills |
|---|---|---|
| 1 | Windows Endpoint Event Analysis | Host filtering, event inventory |
| 2 | Basic SPL Filters | Boolean operators, EventCode filtering |
| 3 | Statistical Event Analysis | stats, count, sort |
| 4 | Time-Based Process Analysis | timechart, bin, dc |
| 5 | Process Classification | eval, case, like, strftime |

## Data Source

- Windows Security Event Logs
- Splunk Universal Forwarder
- Windows process-creation events (Event ID 4688)

## Learning Outcomes

- Identify and filter Windows security events.
- Use SPL to summarise event frequencies.
- Analyse process execution over time.
- Categorise processes based on executable names.
- Apply time-based classifications to endpoint activity.
