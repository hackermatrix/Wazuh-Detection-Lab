# Lab Guide — Build, Attack, and Capture

Follow this end to end. Each **📸 SCREENSHOT NN** marker is the moment that
produced one of the documentation images; the filename matches
[`screenshots/README.md`](screenshots/README.md). Tip: crop tight to the relevant
window, and it's fine to leave lab IPs visible since this is an isolated network.

**Roles:** Kali (attacker) · Windows 10 Home (Sysmon + Wazuh agent) · Ubuntu 22.04 (Wazuh).

> **What was actually run:** the brute force used **CrackMapExec over SMB**
> (not Hydra/RDP); LLMNR poisoning captured a hash but **Wazuh did not alert**
> (no network sensor/canary); and **Pass the Hash was skipped** because the
> Windows target is signed in with a Microsoft account. The guide reflects that.

---

## Phase 1 — Lab prep (VirtualBox)

1. Create three VMs: Ubuntu 22.04, Windows 10 Home, Kali Linux.
2. Put all three on the **same isolated network** — a Host-Only or Internal
   Network adapter. Do **not** bridge the attack VMs to your real LAN.
3. Note each VM's IP (e.g. `ip a` / `ipconfig`). Confirm they can ping each other.

---

## Phase 2 — Wazuh server (Ubuntu 22.04)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

Wait 5–15 min. The installer prints the dashboard URL and `admin` password at the
end — **save them**. (Lost them? `sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt`.)

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
```

Open `https://<UBUNTU_IP>` in a browser and accept the self-signed cert warning
(expected). Log in as `admin`.

> 📸 **SCREENSHOT 01 — `01-wazuh-dashboard-login.png`** — the Wazuh dashboard login page.

> 📸 **SCREENSHOT 02 — `02-wazuh-dashboard-overview.png`** — the landing overview after login.

---

## Phase 3 — Enroll the Windows agent

1. In the dashboard: **Agents → Deploy new agent**.
2. Choose Windows, enter the server IP and an agent name (e.g. `Windows_SYS_1`).
   The wizard generates an install command. On Windows (admin PowerShell):

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.5-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='<UBUNTU_IP>' WAZUH_AGENT_NAME='Windows_SYS_1'
NET START WazuhSvc
```

> 📸 **SCREENSHOT 03 — `03-windows-agent-deploy.png`** — the "Deploy new agent" wizard (server IP + agent name).

3. Back in **Agents**, wait for the agent to show **Active**.

> 📸 **SCREENSHOT 04 — `04-windows-agent-enrolled.png`** — Agents page with `Windows_SYS_1` status **Active** (Windows 10 Home).

---

## Phase 4 — Sysmon + SwiftOnSecurity config (Windows)

1. Download Sysmon (Sysinternals) and the SwiftOnSecurity config
   (`sysmonconfig-export.xml`).
2. Install with the config (admin prompt):

```cmd
sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

3. Confirm the service and that events flow into
   **Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**.

```powershell
Get-Service Sysmon64
```

> 📸 **SCREENSHOT 05 — `05-sysmon-swiftonsecurity.png`** — Sysmon64 running with the SwiftOnSecurity config (`sysmon64.exe -c`).

4. Tell the Wazuh agent to forward the Sysmon channel. Edit
   `C:\Program Files (x86)\ossec-agent\ossec.conf` and add:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Then restart: `Restart-Service WazuhSvc`. (The Security, Application, and System
channels are monitored by default, so 4625/4624/4698/7045 already flow.)

---

## Phase 5 — Deploy & validate detection rules

On the Wazuh server:

```bash
sudo cp local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo /var/ossec/bin/wazuh-control restart
ls -l /var/ossec/etc/rules/local_rules.xml
```

Prove a rule fires by pasting a sample raw event into the log tester:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

> 📸 **SCREENSHOT 06 — `06-wazuh-logtest.png`** — `wazuh-logtest` decoding a sample event against the rule set.

---

## Phase 6 — Attack 1: SMB brute force (T1110.001)

From Kali, guess the Administrator password over SMB with CrackMapExec:

```bash
crackmapexec smb <WINDOWS_IP> -u Administrator -p rockyou_clean.txt
```

> 📸 **SCREENSHOT 07 — `07-crackmapexec-smb-bruteforce.png`** — CrackMapExec guessing over SMB.

> 📸 **SCREENSHOT 08 — `08-crackmapexec-smb-failures.png`** — the full sweep of `STATUS_LOGON_FAILURE` results.

On Windows, open **Event Viewer → Security** and find the burst of **4625**
(LogonType 3) events.

> 📸 **SCREENSHOT 09 — `09-event-4625-smb-failures.png`** — multiple 4625 failures.

In the dashboard, go to **Threat Hunting** (Events) and filter `rule.id:100100`.

> 📸 **SCREENSHOT 10 — `10-alert-smb-bruteforce.png`** — the SMB brute-force alert (rule 100100).

---

## Phase 7 — Attack 2: Scheduled-task persistence (T1053.005)

On Windows (elevated):

```cmd
schtasks /create /tn "WindowsUpdateCheck" /sc onlogon /tr "C:\Windows\System32\calc.exe" /ru SYSTEM
```

> 📸 **SCREENSHOT 11 — `11-schtasks-create.png`** — the schtasks command + success message.

Find **Sysmon Event ID 1** for `schtasks.exe` (Sysmon/Operational log).

> 📸 **SCREENSHOT 12 — `12-sysmon-event1-schtasks.png`** — Sysmon E1 process-create for schtasks.

Dashboard → filter `rule.id:100200`.

> 📸 **SCREENSHOT 13 — `13-alert-scheduled-task.png`** — the persistence alert (rule 100200).

Cleanup: `schtasks /delete /tn "WindowsUpdateCheck" /f`

---

## Phase 8 — Attack 3: Credential dumping / Mimikatz (T1003.001)

On the **lab VM only**, exclude the Mimikatz folder from Defender (or disable
real-time protection temporarily), then run elevated:

```
mimikatz.exe
privilege::debug
sekurlsa::logonpasswords
```

> 📸 **SCREENSHOT 14 — `14-mimikatz-logonpasswords.png`** — Mimikatz output (you can blur captured creds).

Dashboard → filter `rule.id:100301` (Mimikatz command-line indicator) or `100300`
(LSASS access via Sysmon E10).

> 📸 **SCREENSHOT 15 — `15-alert-credential-dumping.png`** — the credential-dumping alert (rule 100301).

---

## Phase 9 — Attack 4: LLMNR/NBT-NS poisoning / Responder (T1557.001)

From Kali:

```bash
sudo responder -I eth0 -wv
# On Windows, browse to \\nonexistent-share\  to trigger a poisoned lookup
```

> 📸 **SCREENSHOT 16 — `16-responder-capture.png`** — Responder capturing an NTLMv2 hash.

**Result — coverage gap.** Responder captured the hash, but **Wazuh raised no
alert**. Detection here is network-layer: it needs a Suricata/Zeek sensor
forwarding to Wazuh (rule 100400) or a canary hostname resolving via Sysmon
Event 22 (rule 100401). Neither was deployed in this lab, so there is no
detection screenshot — this is documented honestly as a limitation.

---

## Phase 10 — Attack 5: Pass the Hash / CrackMapExec (T1550.002) — SKIPPED

**Not simulated in this lab.** The Windows 10 Home target is signed in with a
**Microsoft account**, which is not suitable for the NTLM Pass-the-Hash workflow
in this lab setup (the recovered secret is a Microsoft-account credential, not a
reusable local NTLM hash). Rules 100500/100501 and
[`playbooks/05-pass-the-hash.md`](playbooks/05-pass-the-hash.md) are included as
reference only.

For completeness, the intended command would have been:

```bash
crackmapexec smb <WINDOWS_IP> -u Administrator -H <NTLM_HASH> -x "whoami"
```

…validated against **Event 4624**, LogonType 3, NTLM (rule 100500), escalated by
a service install (Event 7045 → rule 100501).

---

## Wrap-up

- 16 screenshots live in `screenshots/` using the names above.
- The validation checklist in [`simulations/README.md`](simulations/README.md)
  records the actual results (3 fired, LLMNR not captured, PtH skipped).
- Commit and push.

```bash
git init && git add . && git commit -m "Detection engineering SIEM lab — initial commit"
git branch -M main
git remote add origin https://github.com/<you>/detection-engineering-siem-lab.git
git push -u origin main
```
