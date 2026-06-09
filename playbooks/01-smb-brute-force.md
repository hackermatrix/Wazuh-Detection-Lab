# Playbook 01 — SMB Brute Force (T1110.001)

**Trigger:** Wazuh rule **100101** — 8+ failed SMB logons (Event 4625, LogonType
3) from a single source IP within 120 seconds. Base rule **100100** fires on
each individual failure.

> In this lab the brute force was run with **CrackMapExec** over SMB. The same
> playbook applies to password-guessing over any network protocol that produces
> 4625 / LogonType 3 (SMB, WinRM, etc.); for RDP the signal is LogonType 10.

## Detection
- Primary signal: clustered 4625 events, same `ipAddress`, LogonType 3.
- Watch for a follow-on **4624** success from the same source — that flips this
  from an attempt to a likely compromise.

## Triage
1. Identify the source IP and whether it is internal or external.
2. Pull all 4625/4624 for the targeted account(s) over the window.
3. Determine whether any attempt **succeeded** (4624, same source).
4. Check the targeted accounts: privileged? service account? still enabled?

## Containment
- Block the source IP at the firewall / NSG.
- If SMB (445) is exposed beyond where it needs to be, restrict it immediately.
- If an attempt succeeded, disable the account and force a session logoff.

## Eradication
- Reset credentials for any account that was successfully authenticated.
- Review for follow-on activity (new tasks, services, logons) under that account.

## Recovery
- Re-enable accounts after reset and MFA enforcement.
- Restore normal access paths once monitoring confirms the source is quiet.

## Hardening
- Enforce account lockout thresholds and strong auth.
- Restrict SMB (445) exposure to only the hosts/segments that require it.
- Require SMB signing and disable SMBv1.
- Prefer Kerberos over NTLM; baseline and alert on unexpected NTLM use.
