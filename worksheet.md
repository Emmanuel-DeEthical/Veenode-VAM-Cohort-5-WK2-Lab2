### 2. `worksheet.md`

```markdown
# Week 2 · Lab 2: Trace a Suspicious Process

Learner name: Afunanya Emmanuel Chukwuebuka  
Date: 26 Dec 2026

## Reconstruct the parent-child chain

Evidence file and row ID: `processes.csv` (Rows P01, P02, P03)  
Observation: On host `AC-LT-8` at `10:00:00` WAT, `mail.exe` (PID `400`, parent PID `100`) executed `open mailbox`. At `10:01:00`, it spawned `document.exe` (PID `500`, parent PID `400`) with `open invoice.txt`. At `10:01:10`, `document.exe` spawned `powershell.exe` (PID `600`, parent PID `500`) with `run supplied-example.ps1`.  
Interpretation: A document viewer opened from an email client launched a PowerShell script. Per `notes.txt`, approved office software on `AC-LT-8` does not normally launch PowerShell from a document viewer, making this execution chain suspicious.  
Uncertainty: The attachment (`invoice.txt`) and script (`supplied-example.ps1`) are not supplied and must not be reconstructed or executed, so their exact contents and intent cannot be verified from this log alone.  
Recommended action and owner: Preserve telemetry, escalate, and request authorised endpoint triage (Incident Response / Endpoint Security team).

- What PID belongs to the script interpreter on AC-LT-8?  
  My answer and reasoning: `600`. Row `P03` in `processes.csv` records PID `600` for `powershell.exe` on host `AC-LT-8`.
- What is its parent PID?  
  My answer and reasoning: `500`. Row `P03` lists `parent_pid` `500`, which corresponds to `document.exe` (row `P02`), the document viewer that launched the interpreter.

## Join the right endpoint to its connection

Evidence file and row ID: `processes.csv` (Row P03) and `network.csv` (Row N01)  
Observation: Two network records share PID `600`: `N01` (`AC-LT-8`, `10:01:15`, destination `203.0.113.88:443`) and `N02` (`AC-LT-9`, `10:01:20`, destination `192.0.2.40:443`). On `AC-LT-9`, row `P04` shows PID `600` belongs to `browser.exe`.  
Interpretation: Because Process IDs are not globally unique across endpoints, correlating by both host and timestamp ties `P03` (`powershell.exe` on `AC-LT-8`) to `N01`. Five seconds after launching, the suspicious script interpreter attempted an outbound HTTPS connection to `203.0.113.88`.  
Uncertainty: Without DNS or full proxy/firewall logs, the exact purpose or payload of the attempted connection cannot be determined from `network.csv` alone.  
Recommended action and owner: Keep `203.0.113.88` flagged in threat-intel/monitoring logs and review related endpoint telemetry (SOC Analyst / Network Security team).

- Which network record belongs to the suspicious process?  
  My answer and reasoning: `N01`. It matches both the host (`AC-LT-8`) and PID (`600`) of row `P03` (`powershell.exe`). `N02` shares the same PID but occurred on a different host (`AC-LT-9`).
- What destination address was attempted?  
  My answer and reasoning: `203.0.113.88`. Row `N01` names `203.0.113.88` on port `443` (a documentation address used only as fictional evidence).

## Measure what the log actually shows

Evidence file and row ID: `network.csv` (Row N01)  
Observation: For `N01` (`AC-LT-8`, PID `600`, destination `203.0.113.88:443`), the recorded action is `blocked` and `bytes_sent` is `0`.  
Interpretation: The firewall blocked this particular outbound connection attempt, so this log does not establish a successful data transfer or confirm data theft.  
Uncertainty: This single blocked record does not rule out local file staging, persistence mechanisms, or other unlogged network activity.  
Recommended action and owner: Preserve firewall and endpoint logs as evidence and verify whether any other outbound attempts occurred on `AC-LT-8` (SOC / Endpoint Security team).

- What action was recorded for N01?  
  My answer and reasoning: `blocked`. The `action` column for row `N01` in `network.csv` shows the firewall blocked this particular attempt.
- How many bytes were sent according to N01?  
  My answer and reasoning: `0`. The `bytes_sent` column for `N01` reports zero bytes sent; it does not establish a successful transfer.

## Prepare the endpoint escalation

Evidence file and row ID: `notes.txt`  
Observation: `AC-LT-8` is assigned to the **Admissions** department. The notes explicitly state that the capture contains only these two connection records, not a complete history.  
Interpretation: Because the capture is partial, we cannot prove there were no other connections before or after `10:01:15`. Knowing the owning department (**Admissions**) helps route the incident and assess potential business impact.  
Uncertainty: Full endpoint telemetry, disk artifacts, and complete network history are not yet available.  
Recommended action and owner: Preserve telemetry, escalate the alert to the SOC/Incident Response team, notify the Admissions department lead, and request authorised endpoint triage for `AC-LT-8`.

- Which department owns the affected workstation?  
  My answer and reasoning: `Admissions`. `notes.txt` states that `AC-LT-8` is assigned to Admissions, which helps route the incident appropriately.
- Does this capture prove there were no other connections? Answer yes or no.  
  My answer and reasoning: `no`. Only two connection records are supplied; absence from a partial capture is not proof that other activity never occurred.