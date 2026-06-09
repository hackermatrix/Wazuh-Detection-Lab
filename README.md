# Detection Engineering & SIEM Lab

A hands-on detection engineering lab built around **Wazuh SIEM** across Windows
and Linux endpoints. It simulates real adversary techniques and validates
detection coverage with custom rules mapped to **MITRE ATT&CK**.

![Platform](https://img.shields.io/badge/SIEM-Wazuh-blue)
![EDR](https://img.shields.io/badge/Telemetry-Sysmon-lightgrey)
![Mapped](https://img.shields.io/badge/MITRE%20ATT%26CK-5%20techniques-red)
![License](https://img.shields.io/badge/License-MIT-green)

> **Goal:** prove, not assume, detection. Every rule in this repo was exercised
> by running the matching attack in an isolated lab and confirming the alert
> fired in Wazuh.

---

## Lab architecture

```
                 Host-only / internal network (VirtualBox)
   ┌─────────────────────┐   ┌──────────────────────┐   ┌────────────────────┐
   │   Kali Linux        │   │  Windows 10 Home      │   │  Ubuntu 22.04       │
   │   (attacker)        │──▶│  Sysmon + Wazuh agent │──▶│  Wazuh manager +    │
   │   CrackMapExec,     │   │  (SwiftOnSecurity cfg)│   │  dashboard          │
   │   Mimikatz,Responder│   │                       │   │                     │
   └─────────────────────┘   └──────────────────────┘   └────────────────────┘
        attack traffic            enriched telemetry          detection + alerts
```

- **Wazuh manager + dashboard** — Ubuntu 22.04
- **Endpoint** — Windows 10 Home with the Wazuh agent
- **Telemetry enrichment** — Sysmon with the SwiftOnSecurity configuration
- **Attacker** — Kali Linux

## What's in this repo

| Path | Contents |
|------|----------|
| [`LAB-GUIDE.md`](LAB-GUIDE.md) | Step-by-step build → attack → capture, with screenshot markers |
| [`detection-rules/`](detection-rules/) | Custom Wazuh `local_rules.xml` + deploy/validation guide |
| [`simulations/`](simulations/) | Step-by-step attack-validation guides (one per technique) |
| [`playbooks/`](playbooks/) | Incident response playbooks, one per technique |
| [`mitre/`](mitre/) | ATT&CK coverage map |
| [`screenshots/`](screenshots/) | Documentation screenshots (setup, attacks, alerts) |

## Detection coverage

| Technique | ATT&CK | Detection signal | Rule(s) |
|-----------|--------|------------------|---------|
| SMB brute force | T1110.001 | 4625 / LogonType 3 burst | 100100–100101 |
| Scheduled task persistence | T1053.005 | Sysmon E1 `schtasks /create`, 4698 | 100200–100201 |
| Credential dumping (Mimikatz) | T1003.001 | Sysmon E10 LSASS access, command line | 100300–100301 |
| LLMNR/NBT-NS poisoning | T1557.001 | Network IDS / canary (Sysmon E22) | 100400–100401 |
| Pass the Hash | T1550.002 | 4624 NTLM network logon, 7045 | 100500–100501 *(skipped)* |

> **Note — Pass the Hash (T1550.002) was not tested.** The Windows 10 Home test
> machine uses a Microsoft account which is not suitable for PtH in this lab
> setup. The rules (100500–100501) and the [playbook](playbooks/05-pass-the-hash.md)
> are included as reference only.

Full mapping with confidence ratings: [`mitre/attack-mapping.md`](mitre/attack-mapping.md).

### Detection in action

Confirmed alerts fired in the Wazuh dashboard during the lab runs:

| SMB brute force (rule 100100) | Scheduled task (rule 100200) | Credential dumping (rule 100301) |
|---|---|---|
| ![SMB brute-force alert](screenshots/10-alert-smb-bruteforce.png) | ![Scheduled-task alert](screenshots/13-alert-scheduled-task.png) | ![Credential-dumping alert](screenshots/15-alert-credential-dumping.png) |

More setup, attack, and alert screenshots: [`screenshots/`](screenshots/).

## Attack simulations

Run inside the isolated lab only. Each test triggers the telemetry a rule keys
on, then you confirm the alert in the dashboard. See
[`simulations/`](simulations/) for the commands and expected results:

1. Brute force — **CrackMapExec** vs SMB (password guessing)
2. Persistence — suspicious **scheduled task** creation
3. Credential dumping — **Mimikatz** (`sekurlsa::logonpasswords`)
4. LLMNR poisoning — **Responder** (NTLMv2 hash capture)
5. Lateral movement — Pass the Hash via **CrackMapExec** *(skipped — see note above)*

## Reproduce it

1. Stand up the three VMs on an isolated host-only network.
2. Install the Wazuh manager (Ubuntu) and enroll the Windows agent.
3. Deploy Sysmon with the SwiftOnSecurity config on Windows.
4. Copy [`detection-rules/local_rules.xml`](detection-rules/local_rules.xml) to
   `/var/ossec/etc/rules/` and restart the manager.
5. Validate decoding with `wazuh-logtest`, then run each simulation and confirm
   the mapped alert fires.

## Findings

- **Host-based techniques detected cleanly.** SMB brute force, scheduled-task
  persistence, and Mimikatz produced clear, attributable alerts once Sysmon
  telemetry was flowing. The CrackMapExec SMB password-guessing run tripped the
  4625/LogonType 3 base rule (100100) on every failed attempt; the Mimikatz
  command-line rule (100301) fired on `sekurlsa::logonpasswords`.
- **Sysmon + SwiftOnSecurity was decisive** for the Mimikatz case: the
  command-line indicators and the ProcessAccess view of LSASS caught the dump
  where default Windows logging alone would have missed an in-memory technique.
- **LLMNR poisoning exposed a real coverage gap.** Responder successfully
  captured an NTLMv2 hash, but **Wazuh did not alert** on it — it is a
  network-layer technique with little reliable host telemetry, and this lab had
  no network sensor (Suricata/Zeek) or canary deployed. Honest detection would
  require rule 100400/100401's data sources. This is documented as a limitation,
  not hidden.
- **Pass the Hash was not tested.** The Windows 10 Home target is signed in with
  a **Microsoft account**, which is not suitable for the NTLM Pass-the-Hash
  workflow in this lab setup. The rules (100500–100501) and playbook are
  included as reference only.

## Lab safety & scope

All offensive tooling here is run **only** against systems in this isolated lab.
Do not run these techniques against any environment you do not own or lack
explicit written authorization to test. This repository is for defensive
detection-engineering education.

## License

[MIT](LICENSE)
