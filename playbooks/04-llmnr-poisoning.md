# Playbook 04 — LLMNR/NBT-NS Poisoning (T1557.001)

**Trigger:** Wazuh rule **100400** (network IDS LLMNR/NBT-NS alert) or **100401**
(canary hostname resolved via Sysmon E22).

> This technique is network-layer by nature. Endpoint logs rarely capture the
> poisoning itself — detection leans on a network sensor or a canary, and the
> downstream impact is captured NTLM hashes / relayed auth.

## Detection
- Primary signal: an LLMNR (UDP 5355) or NBT-NS (UDP 137) **response** from a
  host that is not the legitimate name owner, or a decoy hostname resolving when
  it never should.
- Secondary: a spike in NTLMv2 authentications following the event.

## Triage
1. Identify the responding (attacker) host's IP/MAC on the segment.
2. Determine which clients queried and may have leaked NTLMv2 hashes.
3. Assess whether captured hashes could be cracked or relayed (SMB signing off?).

## Containment
- Locate and disconnect the rogue host (switch port / MAC).
- If relay is suspected, block SMB to high-value targets and enforce signing.

## Eradication
- Remove the rogue device or terminate the responder process.
- Force password resets for any accounts whose hashes were captured.

## Recovery
- Confirm name resolution is back to authoritative DNS only.
- Monitor for repeat poisoning from the same segment.

## Hardening
- **Disable LLMNR and NBT-NS** via GPO — removes the technique's prerequisites.
- Enforce SMB signing to defeat NTLM relay.
- Deploy the canary detection (rule 100401) on a monitored host.
