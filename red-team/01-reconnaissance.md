# 1. Reconnaissance

I began by scanning the target from Kali (`192.168.1.50`) to learn as much as I
could about the device at `192.168.1.1` before touching it.

## Service and OS scan

```bash
nmap -sV -sC -O 192.168.1.1
```

The scan showed an old **OpenWrt 18** system on Linux kernel 4.14, exposing:

- **22/tcp** — Dropbear SSH
- **53/tcp** — dnsmasq DNS
- **80/tcp** — uHTTPd web server
- **443/tcp** — LuCI web configuration interface
- and two unusual high ports, **5515/tcp** and **65534/tcp**

The old kernel and OpenWrt build immediately marked this as an under-patched IoT
platform — a promising target.

![Nmap service and OS scan of the IoTGoat device](../evidence/01-nmap-scan.png)

## Closer enumeration

Listing the listening TCP ports and the running processes confirmed the picture:
Dropbear SSH, uHTTPd and dnsmasq were all running as expected, but **port 5515**
and a **telnet daemon bound to 65534** stood out — a normal device would not
expose these. I noted them as likely intentional weaknesses to investigate
later; they are reported as findings, but they are not the path the attack
relies on.

![Listening ports, including the suspicious 5515 and 65534](../evidence/02-listening-ports.png)

![Running processes on the device](../evidence/03-processes.png)

**ATT&CK:** T1595 Active Scanning · T1046 Network Service Discovery.
