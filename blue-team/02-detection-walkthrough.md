# Detection Walkthrough

Each attack stage and how it was detected, manually in Wireshark and
automatically with Suricata.

## Reconnaissance

The Nmap scan is clearly visible in Wireshark as a rapid burst of connection
attempts from `192.168.1.50` to many ports on `192.168.1.1`, with a large number
of RST packets as the target rejects the probes. This spray of short-lived
connections across many ports is the classic port-scan signature. Suricata flags
it with a threshold rule that fires when one source hits many ports in a short
window.

![Wireshark capture of the reconnaissance scan](../evidence/17-recon-wireshark.png)

## Exploitation — the command injection (headline detection)

The strongest new detection is for the RCE itself. The exploit sends a cleartext
HTTP request to the `webcmd` action (`/cgi-bin/luci/admin/iotgoat/webcmd`) whose
`cmd` parameter contains **shell metacharacters** (`;`, `|`, backticks) and
reverse-shell fragments (`mkfifo`, `/bin/sh`, `nc`). A content-based Suricata
rule (SID 1000002) matches the request URI together with those injection
markers, so it alerts on the *act of exploitation* regardless of which port or
payload variant is used.

![Suricata alert on the command-injection request](../evidence/18-rce-detection.png)

## The backdoor finding (port 5515)

Filtering the capture to port 5515 isolates the shipped-backdoor session. Because
the backdoor uses no encryption, Wireshark's **Follow TCP Stream** reads the
whole session in clear text — the banner *"Successfully Connected to IoTGoat's
Backdoor"* and the attacker's root commands. A content rule matches that banner
rather than just the port number.

![Follow TCP Stream of the cleartext backdoor session](../evidence/19-backdoor-stream.png)

## Installation / C2

The persistence backdoor on 9999 and the reverse shell both carry recognisable
shell-session content in clear text. Content rules match the reverse-shell
fragments and the interactive-shell prompt, so the C2 channel is detected by what
it *says*, not only where it connects.

## Data exfiltration

Filtering to port 4444 reveals the exfiltration channel — an unusual outbound
transfer from a device that normally sends very little. A flow rule on the
outbound transfer, plus Wireshark confirmation of the `/etc/shadow` contents in
the stream, catches the data theft in progress.

![Wireshark capture of the exfiltration channel on 4444](../evidence/20-exfil-wireshark.png)

## Automated alerts

Running Suricata against the live attack (or a replayed pcap) produces a named
alert for every stage — scan, command injection, backdoor, persistence and
exfiltration — turning raw packets into an actionable timeline.

![Suricata firing named alerts for each stage](../evidence/21-suricata-alerts.png)
