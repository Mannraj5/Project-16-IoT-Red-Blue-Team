# Detection — Suricata rules

[`local.rules`](local.rules) is the Blue Team rule set. Its design choice is
**content-based detection over port-based**: each rule matches the behaviour or
payload of a specific attack stage, so it still fires if the attacker moves to a
different port. A few coarse port-only rules are kept as a backstop and are
labelled as such and given lower priority.

| SID | Stage | What it matches |
|-----|-------|-----------------|
| 1000001 | Reconnaissance | One source opening 30+ connections in 5 s (scan) |
| 1000002 | Exploitation | HTTP request to `…/iotgoat/cmdinject` containing shell metacharacters |
| 1000003 | Exploitation | Reverse-shell fragments (`mkfifo` + `/bin/sh`) in a web request body |
| 1000004 | Backdoor finding | The `shellback` cleartext banner (content, not port) |
| 1000005 | Backdoor finding | SYN to port 5515 (port backstop, low priority) |
| 1000006 | Installation / C2 | Interactive root shell content (`uid=0(`) in a stream |
| 1000007 | Persistence | SYN to port 9999 (port backstop) |
| 1000008 | Exfiltration | `/etc/shadow` content (`root:` … `:0:0:`) crossing the wire |
| 1000009 | Exfiltration | Outbound transfer to the attacker on 4444 (flow backstop) |

## Running

```bash
# live on the monitor interface
sudo suricata -S detection/local.rules -i eth0

# or replay a saved capture through the rules
suricata -S detection/local.rules -r capture.pcap
tail -f /var/log/suricata/fast.log
```

Set `HOME_NET` to `[192.168.1.0/24]` in `suricata.yaml` so the lab variables
resolve. Alerts are written to `fast.log` and `eve.json`.

## Why content beats port here

The original version of this lab alerted mainly on ports 5515 / 9999 / 4444. A
marker's fair criticism of that approach is that port-only rules detect *where*
a connection goes, not *what* it is — change the port and the detection is blind.
The content rules above alert on the injection string, the reverse-shell
payload, the backdoor banner, the root-shell output and the shadow-file contents,
which are far harder for an attacker to avoid while still achieving the attack.
