# Week 2 · Lab 2: Trace a Suspicious Process

**Author:** Afunanya Emmanuel Chukwuebuka  
**Track:** VAM-Cohort-5 · SOC Investigation  
**Result:** 80/80 (Passed — Attempt 1, Gold Medal)  
**Date:** 26 Dec 2026

## Overview
Offline evidence-based SOC investigation lab (fictional scenario). A workstation alert flagged a script interpreter on `AC-LT-8`. The goal was to correlate process tree records (`processes.csv`) with network connection logs (`network.csv`) and contextual notes (`notes.txt`), distinguishing suspicious activity from confirmed data exfiltration.

## What Was Covered
1. **Parent-Child Process Reconstruction:** Traced the execution chain on `AC-LT-8` from `mail.exe` (PID `400`) → `document.exe` (PID `500`) → `powershell.exe` (PID `600`).
2. **Host-Aware Log Correlation:** Correctly matched `P03` (`AC-LT-8`, PID `600`) to network record `N01`, avoiding a false positive with `N02` (which shared PID `600` on a different host, `AC-LT-9`).
3. **Evidence-Based Measurement:** Verified that the outbound HTTPS connection attempt to `203.0.113.88:443` was `blocked` with `0` bytes sent—confirming suspicious activity without proving data theft.
4. **Endpoint Escalation & Limitations:** Identified the affected department (**Admissions**) and documented that a two-record partial capture cannot prove the absence of other unlogged connections.

## Investigation Flow
```text
[P01] mail.exe (PID 400, AC-LT-8, 10:00:00)
  └── [P02] document.exe (PID 500, open invoice.txt, 10:01:00)
        └── [P03] powershell.exe (PID 600, run supplied-example.ps1, 10:01:10)
              └── [N01] Outbound 203.0.113.88:443 (10:01:15) | Action: blocked | Bytes Sent: 0
```

              ## Key Takeaways
- **PIDs are not globally unique:** Always correlate process and network logs by **host** and **timestamp**, not PID alone.
- **Absence of evidence is not evidence of absence:** A partial log capture showing zero bytes sent does not guarantee no other connections occurred.
- **Clear documentation matters:** Separating facts (`Observation`) from conclusions (`Interpretation`), gaps (`Uncertainty`), and ownership (`Recommended Action`) keeps incident escalations accurate and actionable.

## Files
- [`worksheet.md`](worksheet.md) — Full analyst notes, evidence mapping, and verified findings.

## Proof of Completion
![Week 2 Lab 2 Result — 80/80 Gold Medal](proof-80-80.png)
