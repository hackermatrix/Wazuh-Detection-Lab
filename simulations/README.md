# Attack Simulations

Each simulation below is a **detection-validation test**: run it in the isolated
lab, then confirm the mapped Wazuh rule fires. Commands are the canonical,
documented usage of each tool — the point is to trigger telemetry, not to evade
controls.

> ⚠️ **Lab use only.** Run everything inside the isolated VirtualBox host-only
> network described in the root README. Never run these against systems you do
> not own and have explicit authorization to test.

## Lab roles
- **Attacker:** Kali Linux
- **Target:** Windows 10 Home (Wazuh + Sysmon agent)
- **SIEM:** Wazuh on Ubuntu 22.04

---

## 1. SMB Brute Force — T1110.001

**Goal:** generate a burst of failed SMB logons (password guessing) to trip the
correlation rule.

```bash
# Kali — guess the Administrator password over SMB
crackmapexec smb <WINDOWS_IP> -u Administrator -p rockyou_clean.txt
```

**Expected telemetry:** Windows Security Event 4625, LogonType 3 (network/SMB).
**Expected alert:** rule **100100** on each failure; **100101** (level 12) after
8 failures inside 120s.
**Result:** ✅ fired — rule 100100 ("SMB logon failure, LogonType 3") on every
attempt.

![CrackMapExec SMB brute force](../screenshots/07-crackmapexec-smb-bruteforce.png)
![Event 4625 failures](../screenshots/09-event-4625-smb-failures.png)
![Wazuh SMB brute-force alert](../screenshots/10-alert-smb-bruteforce.png)

---

## 2. Scheduled Task Persistence — T1053.005

**Goal:** create a logon-triggered scheduled task, as malware does for persistence.

```cmd
:: Windows (target), in an elevated prompt
schtasks /create /tn "WindowsUpdateCheck" /sc onlogon ^
  /tr "C:\Windows\System32\calc.exe" /ru SYSTEM
```

**Expected telemetry:** Sysmon Event ID 1 (`schtasks.exe /create`), and
Windows Security Event 4698.
**Expected alert:** rule **100200** (and **100201** as backup).
**Result:** ✅ fired — rule 100200 ("Scheduled task created via schtasks.exe").
**Cleanup:** `schtasks /delete /tn "WindowsUpdateCheck" /f`

![schtasks create](../screenshots/11-schtasks-create.png)
![Sysmon Event 1 for schtasks](../screenshots/12-sysmon-event1-schtasks.png)
![Wazuh scheduled-task alert](../screenshots/13-alert-scheduled-task.png)

---

## 3. Credential Dumping (Mimikatz) — T1003.001

**Goal:** read credential material from LSASS to trip the LSASS-access and
command-line rules.

```
:: Windows (target), elevated. Mimikatz in the lab only.
mimikatz.exe
privilege::debug
sekurlsa::logonpasswords
```

**Expected telemetry:** Sysmon Event ID 10 (ProcessAccess to `lsass.exe` with a
credential-read GrantedAccess mask) and Event ID 1 command-line indicators.
**Expected alert:** rule **100300** (LSASS access) and/or **100301** (command line).
**Result:** ✅ fired — rule 100301 ("Mimikatz command-line indicator detected").
**Note:** Defender will often quarantine Mimikatz — exclude the lab folder or
disable real-time protection **on the lab VM only** to complete the test.

![Mimikatz logonpasswords](../screenshots/14-mimikatz-logonpasswords.png)
![Wazuh credential-dumping alert](../screenshots/15-alert-credential-dumping.png)

---

## 4. LLMNR / NBT-NS Poisoning (Responder) — T1557.001

**Goal:** poison name resolution and capture an NTLMv2 hash, then validate the
network-layer detection.

```bash
# Kali
sudo responder -I eth0 -wv
# On the Windows target, trigger a failed name lookup, e.g. browse to
#   \\nonexistent-share\  in Explorer  — Responder answers and captures the hash
```

**Expected telemetry:** see the honest detection note in `detection-rules/`.
This is caught at the **network layer** (Suricata/Zeek → rule **100400**) or via
a **canary** hostname (Sysmon Event ID 22 → rule **100401**), not from the
poisoning event itself.
**Result:** ⚠️ partial — Responder captured an NTLMv2 hash, but **Wazuh did not
alert**. This lab had no network sensor (Suricata/Zeek) or canary deployed, so
neither rule 100400 nor 100401 had a data source to fire on. Documented as a
coverage gap, not papered over.

![Responder NTLMv2 capture](../screenshots/16-responder-capture.png)

---

## 5. Lateral Movement — Pass the Hash (CrackMapExec) — T1550.002

> ⊘ **Skipped in this lab.** The Windows 10 Home test machine uses a Microsoft
> account which is not suitable for PtH in this lab setup. Documented here as
> reference; the rules and playbook are included but not validated.

**Goal:** authenticate to the target using an NTLM hash (no plaintext password)
and confirm the NTLM-network-logon detection.

```bash
# Kali — use the NTLM hash recovered in step 3
crackmapexec smb <WINDOWS_IP> -u Administrator -H <NTLM_HASH>
# add  -x "whoami"  to also exercise remote execution (Event 7045)
```

**Expected telemetry:** Windows Security Event 4624, LogonType 3,
AuthenticationPackage NTLM, LogonProcess NtLmSsp; optionally Event 7045 on exec.
**Expected alert:** rule **100500** (NTLM network logon), escalated by **100501**
if a service is installed.

---

## Validation checklist

| # | Technique | Rule(s) | Fired? | Screenshot |
|---|-----------|---------|:------:|------------|
| 1 | SMB brute force | 100100 | ✅ | `10-alert-smb-bruteforce.png` |
| 2 | Scheduled task | 100200 | ✅ | `13-alert-scheduled-task.png` |
| 3 | Mimikatz | 100301 | ✅ | `15-alert-credential-dumping.png` |
| 4 | LLMNR poisoning | 100400 / 100401 | ⚠️ not captured | hash captured (`16-responder-capture.png`), no Wazuh alert — no network sensor/canary |
| 5 | Pass the Hash | 100500 / 100501 | ⊘ skipped | Windows 10 Home test machine uses a Microsoft account, not suitable for PtH in this lab setup |
