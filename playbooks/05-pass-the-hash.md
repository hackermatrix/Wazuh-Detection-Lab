# Playbook 05 — Pass the Hash (T1550.002)

**Trigger:** Wazuh rule **100500** (NTLM network logon — 4624, LogonType 3,
NtLmSsp) escalated by **100501** (new service install, 7045).

## Detection
- Primary signal: NTLM network logons to hosts/accounts that should authenticate
  via Kerberos, especially from unexpected sources or for privileged accounts.
- Strong corroboration: a new service (7045) appearing on the target right after
  the NTLM logon — the classic remote-exec-via-SMB pattern (CrackMapExec/PsExec).

## Triage
1. Map the logon: source IP, target host, account, and timing.
2. Determine whether the account legitimately uses NTLM from that source.
3. Tie the activity back to the original credential theft (Playbook 03) — PtH
   means a hash was already stolen.
4. Enumerate every host the same account/source touched in the window.

## Containment
- Isolate both source and target hosts.
- Disable the abused account and block the source.

## Eradication
- Reset the compromised account's credentials (this invalidates the hash).
- For domain accounts used widely, plan a krbtgt/double-reset if escalation is
  suspected.
- Remove any services/binaries dropped during exec (7045 artifacts).

## Recovery
- Rebuild compromised hosts; restore accounts after rotation and review.

## Hardening
- Enforce the tiered-admin model; deny network logon for privileged accounts to
  workstations.
- Enable LSA Protection / Credential Guard to stop the upstream theft.
- Use unique local admin passwords (LAPS) to break lateral reuse.
- Baseline NTLM so rule 100500 alerts on the anomalous, not the normal.
