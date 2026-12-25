# Evidence

Redacted screenshots referenced by the write-ups. Add each image at the filename
below; the write-ups already embed these paths. Blur any host names, real IPs
outside the lab range, and anything sensitive before committing.

| File | Shows | Source |
|------|-------|--------|
| `01-nmap-scan.png` | Nmap service/OS scan of IoTGoat | reuse (report Fig 1) |
| `02-listening-ports.png` | Listening ports incl. 5515 / 65534 | reuse (Fig 2) |
| `03-processes.png` | Running processes on the device | reuse (Fig 3) |
| `04-binwalk-extract.png` | Firmware extraction with binwalk | reuse (Fig 4) |
| `05-squashfs-root.png` | Recovered SquashFS root filesystem | reuse (Fig 5) |
| `06-shadow-hashes.png` | `/etc/shadow` hashes read offline | reuse (Fig 6) |
| `07-john-crack.png` | John cracking with the custom wordlist | reuse (Fig 8) |
| `08-luci-auth.png` | Reaching + authenticating to LuCI | **new capture** |
| `09-rce-root-shell.png` | cmdinject RCE → root reverse shell | **new capture** |
| `10-shellback-finding.png` | shellback backdoor (reported finding) | reuse (Figs 11–12) |
| `11-persistence-install.png` | Installing the init persistence service | reuse (Fig 14) |
| `12-persistence-reboot.png` | Reconnect to backdoor after reboot | **new capture** (clean proof) |
| `13-c2-session.png` | Commands over the C2 channel | reuse (Fig 13) |
| `14-exfil-command.png` | Command sending `/etc/shadow` | reuse (Fig 15) |
| `15-exfil-received.png` | Stolen shadow file on Kali | reuse (Fig 16) |
| `16-monitor-setup.png` | Monitor capturing in promiscuous mode | reuse |
| `17-recon-wireshark.png` | Wireshark scan capture | reuse (Fig 17) |
| `18-rce-detection.png` | Suricata alert on the injection | **new capture** |
| `19-backdoor-stream.png` | Follow TCP Stream of the backdoor | reuse (Fig 18) |
| `20-exfil-wireshark.png` | Wireshark exfil capture on 4444 | reuse (Fig 19) |
| `21-suricata-alerts.png` | Suricata named alerts per stage | reuse (Fig 20) + new injection alert |
| `22-hardening-retest.png` | RCE/backdoor blocked after hardening | **new capture** |

**New captures needed** (the RCE-led upgrade): 08, 09, 12, 18, 22. Everything
else can be laid out from the existing HD report figures after redaction.
