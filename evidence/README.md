# Evidence

Screenshots referenced by the write-ups. The RCE-upgrade captures (08, 09, 12,
14, 16, 18, 22) are from the validation run on the rebuilt lab and use the stock
`kali` / `iotlab-monitor` account names, so they carry no personal username. In
the older figures the attacker-side username was blacked out wherever it
appeared.

## Present (redacted, reused from the lab run)

| File | Shows |
|------|-------|
| `01-nmap-scan.png` | Nmap service/OS scan of IoTGoat |
| `02-listening-ports.png` | Listening ports incl. 5515 / 65534 |
| `03-processes.png` | Running processes on the device |
| `04-binwalk-extract.png` | Firmware extraction with binwalk |
| `05-squashfs-root.png` | Recovered SquashFS root filesystem |
| `06-shadow-hashes.png` | `/etc/shadow` hashes read offline |
| `07-john-crack.png` | John cracking with the custom wordlist |
| `10-shellback-finding.png` | shellback backdoor binary (reported finding) |
| `11-persistence-install.png` | Installing the init persistence service |
| `13-c2-session.png` | Root shell reading device files over the channel |
| `15-exfil-received.png` | Stolen shadow file received on Kali |
| `17-recon-wireshark.png` | Wireshark capture of the scan |
| `19-backdoor-stream.png` | Wireshark capture of the 5515 session |
| `20-exfil-wireshark.png` | Wireshark capture of the exfil channel (4444) |
| `21-suricata-alerts.png` | Suricata firing per-stage alerts |

## RCE-led upgrade captures (validation run)

Captured end-to-end on the rebuilt lab (Kali `.50` → IoTGoat `.1`, monitored by
the Suricata sensor on `.60`):

| File | Shows |
|------|-------|
| `08-luci-auth.png` | LuCI auth as root (HTTP 302, `sysauth` cookie issued) |
| `09-rce-root-shell.png` | `webcmd` RCE returning a root reverse shell (`uid=0`) |
| `12-persistence-reboot.png` | Reconnect to the 9999 backdoor after reboot (root) |
| `14-exfil-command.png` | Device-side dump of `/etc/shadow` over the channel |
| `16-monitor-setup.png` | Monitor sniffing the Kali↔IoTGoat traffic (promiscuous) |
| `18-rce-detection.png` | Suricata content rule 1000002 alerting on the `webcmd` request |
| `22-hardening-retest.png` | After hardening, the `webcmd` request returns 404 |

## Notes

- **Figure 18** is from the validation run with the upgraded **content-based**
  rules loaded (messages begin `IOTLAB …`), showing SID 1000002 alert on the
  `webcmd` request. **Figure 21** is the older, largely port-based run (messages
  begin `RED TEAM - …`) and is kept for comparison.
- Private lab addresses (`192.168.1.x`), the VirtualBox NIC MAC, the device host
  key fingerprint and IoTGoat's publicly documented default credentials are left
  visible on purpose — they are lab/training values, not secrets.
- A couple of figures come from terminals with window transparency; a very faint
  ghost of the prompt can remain and is invisible at normal brightness. Re-capture
  those cleanly if you want zero residue.
