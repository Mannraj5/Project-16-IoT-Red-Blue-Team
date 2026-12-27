# IoT Red Team vs Blue Team — Attacking and Defending an Emulated IoT Device

A full attacker-and-defender security lab against **OWASP IoTGoat**, a
deliberately insecure OpenWrt-based IoT firmware. I take both sides at once:
the **Red Team** works the complete cyber kill chain to compromise the device,
and the **Blue Team** detects, analyses and mitigates every stage from a
separate monitor — all inside an isolated virtual network.

The headline exploitation is a genuine **authenticated command-injection RCE**
(CWE-78) in the device's web interface that runs as root — not a shipped
backdoor — paired with **content-based** intrusion detection that matches each
attack's payload rather than just its port.

> ⚠️ **Authorised lab use only.** IoTGoat is intentionally vulnerable and every
> tool here is hard-scoped to the isolated lab target `192.168.1.1`. Never run
> any of this against a system you do not own and have explicit permission to
> test.

## The lab

Three VirtualBox VMs on one offline internal network (`iotlab`):

| Role | Host | Address |
|------|------|---------|
| Attacker (Red) | Kali Linux | `192.168.1.50` |
| Target | OWASP IoTGoat (OpenWrt) | `192.168.1.1` |
| Monitor (Blue) | Ubuntu + Suricata + Wireshark | `192.168.1.60` |

Build details: [`lab-guide/`](lab-guide/).

## Attack — the kill chain

| Stage | Technique | Write-up |
|-------|-----------|----------|
| Reconnaissance | Nmap service/OS scan | [01](red-team/01-reconnaissance.md) |
| Weaponisation | Offline firmware analysis (binwalk), offline hash cracking | [02](red-team/02-weaponisation-firmware-analysis.md) |
| Delivery | Reach + authenticate to LuCI | [03](red-team/03-delivery.md) |
| **Exploitation** | **Command-injection (`webcmd`) RCE → root** | [04](red-team/04-exploitation-rce.md) |
| Installation | Reboot-persistent init-service backdoor | [05](red-team/05-installation-persistence.md) |
| Command & Control | Root channel over reverse shell | [06](red-team/06-command-and-control.md) |
| Actions on Objectives | Exfiltrate the credential store | [07](red-team/07-actions-on-objectives-exfil.md) |

Overview: [`red-team/00-overview.md`](red-team/00-overview.md).

## Defence — detect, analyse, mitigate

- Passive capture from the monitor VM in promiscuous mode:
  [`blue-team/01-monitoring-setup.md`](blue-team/01-monitoring-setup.md)
- Per-stage detection in Wireshark + Suricata:
  [`blue-team/02-detection-walkthrough.md`](blue-team/02-detection-walkthrough.md)
- Mitigation, hardening and a before/after re-test:
  [`blue-team/03-mitigation-and-hardening.md`](blue-team/03-mitigation-and-hardening.md)
- Content-based Suricata rules:
  [`detection/local.rules`](detection/local.rules)

## Mapping

- MITRE ATT&CK: [`docs/mitre-attack-map.md`](docs/mitre-attack-map.md)
- Detection coverage matrix:
  [`docs/detection-coverage-matrix.md`](docs/detection-coverage-matrix.md)

## Custom artefacts

| Artefact | Side | What it does |
|----------|------|--------------|
| [`scripts/iotgoat_rce.py`](scripts/iotgoat_rce.py) | Red | Command-injection exploit → root reverse shell |
| [`scripts/c2_handler.py`](scripts/c2_handler.py) | Red | Minimal C2 handler + session logger |
| [`scripts/persistence_update`](scripts/persistence_update) | Red | Reboot-persistent backdoor init service |
| [`scripts/iot_creds.txt`](scripts/iot_creds.txt) | Red | IoT/Mirai default-credential wordlist |
| [`detection/local.rules`](detection/local.rules) | Blue | Content-based Suricata rule set |

## Repository layout

```
lab-guide/   environment + IoTGoat build
red-team/    kill-chain write-ups (recon → exfiltration)
blue-team/   monitoring, detection walkthrough, hardening + re-test
scripts/     custom exploit / C2 / persistence / wordlist
detection/   Suricata rules + Wireshark filters
docs/        ATT&CK map, coverage matrix, presentation
evidence/    redacted screenshots
```

## Key takeaways

- **Exploit the vulnerability, not the freebie.** Escalation comes from a real
  command-injection flaw running as root, with the shipped backdoor reported as
  a finding rather than relied upon.
- **Detect content, not ports.** Rules match the injection string, reverse-shell
  payload, backdoor banner, root-shell output and shadow-file contents, so they
  survive a port change.
- **Close the loop.** Fixes are applied and the attack re-run to prove the
  posture actually changed.

## Demo

A short video walkthrough (environment, attack, defence, hardening) is linked
here once recorded.
