# Blue Team — Detection Overview

The defensive work runs **in parallel** with the attack, from the Ubuntu
monitor VM (`192.168.1.60`). Every Red Team kill-chain stage is paired with the
indicators it produces and the detection that catches it.

The guiding principle here is **content-based detection, not port-based**. It is
easy (and brittle) to alert simply because a connection reached port 5515 or
9999. The stronger approach — and the one this project uses — is to match the
*behaviour and payload* of each specific attack: the shell metacharacters in the
command-injection HTTP request, the reverse-shell content, the scan pattern, and
the unusual outbound transfer. Those rules keep working even if the attacker
changes ports.

| Stage | Indicator | Detection |
|-------|-----------|-----------|
| Reconnaissance | Burst of connects across many ports, many RSTs | Suricata port-scan / threshold rule + Wireshark |
| Delivery/Exploitation | HTTP POST to the `webcmd` action with shell metacharacters | **Content-match Suricata rule** on the request |
| Exploitation (backdoor finding) | Cleartext root shell on 5515 | Content-match on the backdoor banner |
| Installation | New listener on 9999; reverse-shell content | Content-match on reverse-shell payload |
| C2 / Actions on Objectives | Unusual outbound transfer on 4444 | Flow + content rule; Wireshark Follow TCP Stream |

Full rules: [`../detection/local.rules`](../detection/local.rules). Coverage
mapping: [`../docs/detection-coverage-matrix.md`](../docs/detection-coverage-matrix.md).
