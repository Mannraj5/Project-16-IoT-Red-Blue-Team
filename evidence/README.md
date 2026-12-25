# Evidence

Redacted screenshots referenced by the write-ups. The attacker-side username
has been blacked out wherever it appeared (Kali prompt, `/home/<user>/` paths in
the binwalk output, and the monitor VM's title bar / tabs).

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

## Pending — fresh captures for the RCE-led upgrade

These paths are referenced by the write-ups and need to be captured when the lab
is re-run; the repo is held from publishing until they are in place:

| File | Shows |
|------|-------|
| `08-luci-auth.png` | Reaching + authenticating to the LuCI interface |
| `09-rce-root-shell.png` | cmdinject RCE returning a root reverse shell |
| `12-persistence-reboot.png` | Clean reconnect to the backdoor after reboot |
| `14-exfil-command.png` | The device-side command sending `/etc/shadow` |
| `16-monitor-setup.png` | Monitor capturing in promiscuous mode |
| `18-rce-detection.png` | Suricata content rule alerting on the injection |
| `22-hardening-retest.png` | RCE/backdoor blocked after hardening |

## Notes

- **Figure 21** shows the Suricata alerts from the original lab run, whose rule
  messages begin `RED TEAM - …` and are largely port-based. The repository now
  ships the upgraded **content-based** rules in
  [`../detection/local.rules`](../detection/local.rules) (messages begin
  `IOTLAB …`). Re-capture `18-rce-detection.png` with the new rules loaded to
  show the content-based injection alert.
- Private lab addresses (`192.168.1.x`), the VirtualBox NIC MAC, the device host
  key fingerprint and IoTGoat's publicly documented default credentials are left
  visible on purpose — they are lab/training values, not secrets.
- A couple of figures come from terminals with window transparency; a very faint
  ghost of the prompt can remain and is invisible at normal brightness. Re-capture
  those cleanly if you want zero residue.
