# Red Team — Attack Overview

This attack takes both the attacker and defender roles against a single
emulated IoT device (OWASP IoTGoat) and follows the seven stages of the
**cyber kill chain**, so that every offensive action has a matching defensive
detection on the monitor VM.

## Kill chain at a glance

| Stage | What I do | Primary technique |
|-------|-----------|-------------------|
| 1. Reconnaissance | Scan and fingerprint the device | Nmap service/OS scan |
| 2. Weaponisation | Offline firmware analysis; recover creds and attack surface | binwalk, John the Ripper, custom wordlist |
| 3. Delivery | Reach and authenticate to the LuCI web interface | HTTP(S) to LuCI on 443 |
| 4. Exploitation | **Command-injection RCE → root reverse shell** | `cmdinject` LuCI endpoint (CWE-78) |
| 5. Installation | Install a reboot-persistent backdoor | OpenWrt init service |
| 6. Command & Control | Drive the device over a root channel | reverse shell / handler |
| 7. Actions on Objectives | Exfiltrate the credential store | netcat transfer off-device |

## Headline exploitation: genuine RCE, not the shipped backdoor

IoTGoat ships with a hidden root backdoor (`shellback` on port 5515) that hands
out a root shell to anyone who connects. Connecting to a pre-opened backdoor is
*using a built-in feature*, not exploiting a vulnerability, so this project
leads with the device's documented **authenticated command-injection flaw** in
the LuCI web interface instead:

- **Endpoint:** the `cmdinject` page, which submits to the `webcmd` action at
  `/cgi-bin/luci/admin/iotgoat/webcmd`
- **Class:** OS command injection (CWE-78)
- **Impact:** the `cmd` value is passed to a shell and executed **as root**,
  giving remote code execution and a full root reverse shell.

The shipped `shellback` backdoor and the telnet service on 65534 are still
**reported as findings** (they are real weaknesses, and the Blue Team writes
detection for them), but the privilege path the attack relies on is the real
RCE. This is a deliberate improvement over a convenience path: the depth is in
the exploited vulnerability, the persistence, and the content-based detection —
not in a freebie port.

## MITRE ATT&CK

Each stage is mapped to ATT&CK techniques in
[`../docs/mitre-attack-map.md`](../docs/mitre-attack-map.md), and each technique
is tied to the detection that catches it in
[`../docs/detection-coverage-matrix.md`](../docs/detection-coverage-matrix.md).
