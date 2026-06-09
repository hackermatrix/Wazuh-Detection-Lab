# Playbook 02 — Scheduled Task Persistence (T1053.005)

**Trigger:** Wazuh rule **100200** (`schtasks.exe /create` via Sysmon E1) or
**100201** (Windows Security 4698, task created).

## Detection
- Primary signal: scheduled-task creation outside known change windows or by an
  unexpected parent process / user.
- Inspect the task action (`/tr`), trigger (`/sc`), and run-as context (`/ru`).
  SYSTEM-run logon/boot tasks pointing at script hosts or temp paths are high risk.

## Triage
1. Capture the full task definition: `schtasks /query /tn "<name>" /v /fo LIST`.
2. Resolve the target binary/script — known-good, signed, expected location?
3. Identify the creating process and user (Sysmon E1 parent image / user).
4. Check whether the action references LOLBins (mshta, powershell -enc, rundll32).

## Containment
- Disable the task: `schtasks /change /tn "<name>" /disable`.
- Isolate the host if the task payload looks malicious or unknown.

## Eradication
- Delete the task: `schtasks /delete /tn "<name>" /f`.
- Remove the dropped payload and any associated artifacts.
- Hunt for sibling persistence (Run keys, services, WMI subscriptions).

## Recovery
- Confirm no re-creation on next logon/boot.
- Restore the host once clean and monitored.

## Hardening
- Restrict scheduled-task creation to admins; audit 4698/4702.
- Alert on tasks that run as SYSTEM with non-standard binaries.
- Baseline legitimate tasks so anomalies stand out.
