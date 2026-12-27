# Wireshark filters used in the Blue Team analysis

Quick display filters for isolating each stage of the attack in a capture taken
on the monitor VM.

| Goal | Display filter |
|------|----------------|
| Port scan (lots of SYN/RST) | `tcp.flags.syn==1 && tcp.flags.ack==0` or `tcp.flags.reset==1` |
| Traffic to the target only | `ip.addr==192.168.1.1` |
| The command-injection request | `http.request.uri contains "webcmd"` |
| The LuCI web interface | `(tcp.port==80 || tcp.port==443) && ip.addr==192.168.1.1` |
| The shellback backdoor session | `tcp.port==5515` |
| The persistence backdoor | `tcp.port==9999` |
| The exfiltration channel | `tcp.port==4444` |
| Cleartext shell / credentials in a stream | right-click a packet → **Follow → TCP Stream** |

## Reading a compromise in clear text

Because the backdoor, reverse shell and exfiltration channels use no encryption,
**Follow TCP Stream** shows the whole session as text — the backdoor banner, the
attacker's commands running as root, and the `/etc/shadow` contents as they leave
the device. That cleartext visibility is both the strongest detection evidence
and a finding in its own right: management and control traffic on this device
should have been encrypted.
