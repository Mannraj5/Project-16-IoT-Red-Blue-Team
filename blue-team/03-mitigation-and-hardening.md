# Mitigation, Hardening and Re-Test

Detection is only half of the Blue Team job. This stage applies fixes and then
**re-runs the attack** to show each one holds — a before/after of the device's
security posture.

## Mitigations applied

| Weakness | Fix |
|----------|-----|
| Command-injection RCE in LuCI | Remove/patch the `iotgoat` controller (the `cmdinject` page and its `webcmd` action); treat all web input as untrusted |
| Hidden `shellback` backdoor (5515) | Remove `/usr/bin/shellback` and `/etc/init.d/shellback`; rebuild from known-good firmware |
| My persistence service (9999) | Remove `/etc/init.d/update`; disable + delete |
| Hardcoded / default credentials | Replace root and web-admin passwords with strong unique values |
| Telnet on 65534 | Disable the telnet daemon |
| Unencrypted management | Force HTTPS for LuCI; disable plaintext services |
| Flat network | Segment the IoT device onto its own VLAN/subnet, firewalled from other hosts |

## Re-test (before → after)

After applying the fixes, the same attack is run again to confirm the posture
change:

1. **RCE:** an authenticated request to the `webcmd` action now returns 404
   instead of executing — no root shell.
2. **Backdoor:** connecting to 5515 is refused (service removed).
3. **Persistence:** after reboot, nothing listens on 9999.
4. **Credentials:** the custom wordlist no longer cracks the new password hashes.
5. **Exfiltration:** with segmentation and egress filtering, the outbound
   transfer to the attacker is blocked at the boundary.
6. **Detection retained:** the Suricata rules stay deployed, so any recurrence of
   the scan, injection, backdoor or exfiltration behaviour still alerts.

![Re-test after hardening — the RCE and backdoor no longer work](../evidence/22-hardening-retest.png)

## Lessons

The attack succeeded so easily because the device combined several very common
IoT weaknesses: an injectable web interface running as root, hardcoded
credentials in firmware, a hidden backdoor, outdated software, and unencrypted
channels. The defence was equally instructive: because those channels were
unencrypted, **every stage was detectable** — first manually in Wireshark, then
automatically with content-based Suricata rules. The main lesson is that
visibility plus specific, payload-aware rules can catch an attack from the first
scan through to exfiltration — and that removing backdoors and default
credentials, patching input handling, encrypting management traffic and
segmenting IoT devices removes the attack surface in the first place.
