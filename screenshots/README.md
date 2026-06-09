# Screenshots

Documentation screenshots captured during the lab build and attack runs. Names
follow `NN-short-description.png` (zero-padded, kebab-case, `.png`). This
manifest lists the images that actually exist in the repo.

## Setup & architecture
| File | Shows |
|------|-------|
| `01-wazuh-dashboard-login.png` | Wazuh dashboard login page |
| `02-wazuh-dashboard-overview.png` | Wazuh dashboard landing overview |
| `03-windows-agent-deploy.png` | "Deploy new agent" wizard (server IP + agent name) |
| `04-windows-agent-enrolled.png` | Agents page — `Windows_SYS_1` **Active** (Windows 10 Home) |
| `05-sysmon-swiftonsecurity.png` | Sysmon64 service running with the SwiftOnSecurity config |
| `06-wazuh-logtest.png` | `wazuh-logtest` decoding a sample event |

## Attack 1 — SMB brute force (T1110.001)
| File | Shows |
|------|-------|
| `07-crackmapexec-smb-bruteforce.png` | CrackMapExec SMB password guessing vs the target |
| `08-crackmapexec-smb-failures.png` | Full sweep of `STATUS_LOGON_FAILURE` results |
| `09-event-4625-smb-failures.png` | Windows Event Viewer — burst of 4625 (LogonType 3) failures |
| `10-alert-smb-bruteforce.png` | Wazuh alert — rule 100100 ("SMB logon failure, LogonType 3") |

## Attack 2 — Scheduled-task persistence (T1053.005)
| File | Shows |
|------|-------|
| `11-schtasks-create.png` | `schtasks /create` success in PowerShell |
| `12-sysmon-event1-schtasks.png` | Sysmon Event ID 1 process-create for `schtasks.exe` |
| `13-alert-scheduled-task.png` | Wazuh alert — rule 100200 |

## Attack 3 — Credential dumping / Mimikatz (T1003.001)
| File | Shows |
|------|-------|
| `14-mimikatz-logonpasswords.png` | Mimikatz `sekurlsa::logonpasswords` output |
| `15-alert-credential-dumping.png` | Wazuh alert — rule 100301 (Mimikatz command-line indicator) |

## Attack 4 — LLMNR/NBT-NS poisoning / Responder (T1557.001)
| File | Shows |
|------|-------|
| `16-responder-capture.png` | Responder capturing an NTLMv2 hash |

> **Not captured:** Wazuh raised no alert for the LLMNR poisoning. This lab had
> no network sensor (Suricata/Zeek) or canary deployed, so rules 100400/100401
> had no data source — see [`mitre/attack-mapping.md`](../mitre/attack-mapping.md).

## Attack 5 — Pass the Hash (T1550.002) — skipped
Not simulated. The Windows 10 Home target is signed in with a Microsoft account,
which is not suitable for the NTLM Pass-the-Hash workflow in this lab setup. No
screenshots exist for this technique; the rules and playbook are reference only.
