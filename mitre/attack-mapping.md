# MITRE ATT&CK Coverage Map

How each simulated technique maps to ATT&CK, the data source that catches it,
and the Wazuh rule that fires.

| Tactic | Technique | ID | Data Source | Wazuh Rule(s) | Detection Confidence |
|--------|-----------|----|-------------|---------------|----------------------|
| Credential Access | Brute Force: Password Guessing | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Windows Security 4625 (LogonType 3, SMB) | 100100, 100101 | High — correlated burst |
| Persistence / Execution | Scheduled Task/Job: Scheduled Task | [T1053.005](https://attack.mitre.org/techniques/T1053/005/) | Sysmon E1, Windows Security 4698 | 100200, 100201 | High |
| Credential Access | OS Credential Dumping: LSASS Memory | [T1003.001](https://attack.mitre.org/techniques/T1003/001/) | Sysmon E10 (ProcessAccess), Sysmon E1 | 100300, 100301 | Medium-High — tune GrantedAccess allow-list |
| Credential Access / Collection | Adversary-in-the-Middle: LLMNR/NBT-NS Poisoning | [T1557.001](https://attack.mitre.org/techniques/T1557/001/) | Network IDS (Suricata/Zeek), Sysmon E22 canary | 100400, 100401 | Low-Medium — network-dependent |
| Lateral Movement / Defense Evasion | Use Alternate Auth Material: Pass the Hash | [T1550.002](https://attack.mitre.org/techniques/T1550/002/) | Windows Security 4624 (LogonType 3, NTLM), 7045 | 100500, 100501 | **Not tested** — Windows 10 Home test machine uses a Microsoft account, not suitable for PtH in this lab setup |

## Coverage notes

- **Strongest coverage** is on host-based techniques where Sysmon and the
  Windows Security log give clean, attributable signals (SMB brute force,
  scheduled task, Mimikatz). These three fired as expected in the lab.
- **Weakest coverage** is LLMNR/NBT-NS poisoning. It is inherently a
  network-layer technique; reliable detection needs a network sensor or a
  canary. In this lab Responder captured a hash but **Wazuh raised no alert** —
  no Suricata/Zeek sensor or canary was deployed, so rules 100400/100401 had no
  data source. Documented honestly rather than papered over with a host-only
  rule that would not generalize.
- **Pass the Hash (T1550.002) was not tested.** The Windows 10 Home target is
  signed in with a Microsoft account, which is not suitable for the NTLM
  Pass-the-Hash workflow in this lab setup. Rules 100500/100501 are included as
  reference; detection there is only as good as your NTLM baseline.

## ATT&CK Navigator

A Navigator layer (`attack-navigator-layer.json`) can be generated from this
table to visualize coverage — the five techniques above are the highlighted
cells. (Add the exported layer here if you build one.)
