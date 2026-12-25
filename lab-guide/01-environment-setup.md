# Lab Environment

The whole exercise runs inside Oracle VirtualBox on a single host, on one
**internal, offline** network so nothing can reach — or be reached from — the
real network. Three virtual machines sit on an internal network named
`iotlab`.

## Machines

| Role | OS | Address | Purpose |
|------|----|---------|---------|
| Attacker (Red Team) | Kali Linux | `192.168.1.50` | Recon, firmware analysis, credential cracking, exploitation, C2 |
| Target (IoT device) | OWASP IoTGoat (OpenWrt) | `192.168.1.1` | Deliberately insecure IoT firmware under test |
| Monitor (Blue Team) | Ubuntu | `192.168.1.60` | Wireshark + Suricata, passive capture in promiscuous mode |

## Network

- VirtualBox network type: **Internal Network**, name `iotlab`. This keeps the
  lab fully isolated — there is no NAT, no host-only bridge, and no route to the
  internet or the host LAN.
- All three VMs use static addresses in `192.168.1.0/24`.
- The monitor's adapter is put in **promiscuous mode (Allow All)** in the VM
  network settings, so it can see traffic between the attacker and the target
  even though that traffic is not addressed to it.

```
                    iotlab  (VirtualBox internal network, offline)
   ┌───────────────┐        ┌───────────────┐        ┌───────────────┐
   │  Kali attacker│        │   IoTGoat     │        │ Ubuntu monitor│
   │ 192.168.1.50  │◀──────▶│ 192.168.1.1   │        │ 192.168.1.60  │
   │  Red Team     │  attack│  OpenWrt IoT  │        │  Blue Team    │
   └───────────────┘  +     └───────────────┘        │ Suricata +    │
                      C2                      ▲       │ Wireshark     │
                                              │       └───────┬───────┘
                                              └───── passive ─┘
                                                    (promiscuous)
```

## Why this layout

The attacker and the defender run **at the same time**. Every action launched
from Kali against IoTGoat produces traffic on `iotlab`, and the Ubuntu monitor
captures and analyses it. That lets each Red Team kill-chain stage be paired
with a matching Blue Team detection, which is the core idea of the project.

## Safety

- The lab never touches a real network. IoTGoat is **deliberately vulnerable**
  and must never be exposed outside an isolated lab.
- The exploit, C2 and persistence scripts in [`../scripts/`](../scripts/) are
  hard-scoped to the lab target `192.168.1.1` and are for use only against this
  training device in this isolated environment.
