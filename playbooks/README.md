# Incident Response Playbooks

Lightweight IR playbooks scoped to the five techniques detected in this lab.
Each follows the same shape: **Detection → Triage → Containment → Eradication →
Recovery → Hardening**. They are lab-grade references, not a substitute for an
org's formal IR plan.

| # | Playbook | Technique |
|---|----------|-----------|
| 01 | [SMB Brute Force](01-smb-brute-force.md) | T1110.001 |
| 02 | [Scheduled Task Persistence](02-scheduled-task-persistence.md) | T1053.005 |
| 03 | [Credential Dumping (Mimikatz)](03-credential-dumping-mimikatz.md) | T1003.001 |
| 04 | [LLMNR/NBT-NS Poisoning](04-llmnr-poisoning.md) | T1557.001 |
| 05 | [Pass the Hash](05-pass-the-hash.md) | T1550.002 *(reference only — not simulated)* |

> **Note:** Playbook 05 (Pass the Hash) is included as a reference but was **not
> simulated** in this lab. The Windows 10 Home test machine uses a Microsoft
> account which is not suitable for PtH in this lab setup.
