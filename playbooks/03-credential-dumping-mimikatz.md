# Playbook 03 — Credential Dumping / LSASS (T1003.001)

**Trigger:** Wazuh rule **100300** (suspicious LSASS access, Sysmon E10) or
**100301** (Mimikatz command-line indicators).

## Detection
- Primary signal: a non-allow-listed process opening `lsass.exe` with a
  credential-read GrantedAccess mask, or command lines containing `sekurlsa`,
  `logonpasswords`, `lsadump`.
- Confirm the `sourceImage` is not a known security product (AV/EDR, MsMpEng).

## Triage
1. Identify the source process, its path, parent, and signer.
2. Determine the user context and privilege level (was SeDebugPrivilege used?).
3. **Treat all credentials cached on the host as compromised** — domain creds,
   local accounts, and any service accounts logged on.
4. Pivot: where else have those identities authenticated recently?

## Containment
- Isolate the host from the network immediately.
- Begin scoping which credentials were exposed for forced rotation.

## Eradication
- Kill and remove the dumping tool; collect it for analysis first if needed.
- Reset **every** credential that was present on the host (users, local admin,
  service accounts, and the host machine account if domain-joined).
- Hunt for lateral movement using the stolen material (see Playbook 05).

## Recovery
- Rebuild the host if integrity is in doubt — credential theft often rides
  alongside deeper compromise.
- Re-image, re-join, re-credential, then return to service under monitoring.

## Hardening
- Enable LSA Protection (RunAsPPL) and Credential Guard.
- Restrict SeDebugPrivilege; deploy attack-surface-reduction rules for LSASS.
- Maintain an allow-list of legitimate LSASS readers for rule 100300.
