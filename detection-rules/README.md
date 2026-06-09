# Detection Rules

Custom Wazuh rules for the five techniques exercised in this lab. All rule IDs
live in the `100000+` range to avoid colliding with Wazuh's bundled rules.

## Files
- `local_rules.xml` — the full rule set (5 techniques, 9 rules).

## Deploy

```bash
# On the Wazuh manager
sudo cp local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo /var/ossec/bin/wazuh-control restart
```

## Validate before you trust it

Never assume a rule fires — prove it. Pipe a representative raw event into the
log tester and confirm the expected rule ID and MITRE tag come back:

```bash
sudo /var/ossec/bin/wazuh-logtest
# paste a raw 4625 / Sysmon event, then check the "Rule id" in the output
```

## Field-name gotcha

The rules reference decoded fields such as `win.eventdata.logonType` and
`win.eventdata.grantedAccess`. Wazuh's eventchannel decoder lower-cases the
first letter of each Windows/Sysmon field name. The exact set of fields you get
depends on your Sysmon schema version and config (this lab uses the
SwiftOnSecurity config). If a rule won't fire, run `wazuh-logtest` and compare
the decoded field names in its output against the `<field name="...">` values
here, then adjust.

## Rule map

| Rule ID | Level | Technique | Trigger |
|--------:|:-----:|-----------|---------|
| 100100  | 5  | T1110.001 | SMB failed logon (4625, LogonType 3) |
| 100101  | 12 | T1110.001 | 8+ SMB failures from one IP in 120s |
| 100200  | 10 | T1053.005 | `schtasks.exe /create` (Sysmon E1) |
| 100201  | 8  | T1053.005 | Scheduled task created (4698) |
| 100300  | 12 | T1003.001 | Suspicious LSASS access (Sysmon E10) |
| 100301  | 13 | T1003.001 | Mimikatz command-line indicators |
| 100400  | 12 | T1557.001 | IDS LLMNR/NBT-NS poisoning alert |
| 100401  | 13 | T1557.001 | Canary hostname resolves (Sysmon E22) |
| 100500  | 9  | T1550.002 | NTLM network logon (4624, LogonType 3) |
| 100501  | 8  | T1550.002 | New service install (7045) |

## Tuning notes
- **100300** GrantedAccess masks fire on some legitimate LSASS readers (AV/EDR).
  Add an allow-list on `win.eventdata.sourceImage` for known-good processes.
- **100500** NTLM is normal in many environments. Allow-list legacy apps and
  non-domain hosts, and raise severity only when paired with 100501 or an
  unusual source.
- **100401** depends on a deployed canary task resolving a decoy hostname.
  Set the regex to match the decoy name you actually use.
