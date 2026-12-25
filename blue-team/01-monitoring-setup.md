# Monitoring Setup

The monitor is an Ubuntu VM (`192.168.1.60`) on the same `iotlab` network as the
attacker and target, running Wireshark for manual inspection and Suricata for
automated alerting.

## Passive capture in promiscuous mode

For the monitor to see traffic between the attacker and the target — traffic not
addressed to it — two things are needed:

1. The VM's adapter is set to **Promiscuous Mode → Allow All** in VirtualBox.
2. The guest interface is put in promiscuous mode as well:

```bash
sudo ip link set eth0 promisc on
```

On a VirtualBox *internal network* this lets the monitor act like a span/mirror
port and capture the full conversation.

## Suricata

```bash
# use the custom rules
sudo cp detection/local.rules /etc/suricata/rules/
# point suricata.yaml at local.rules, then run on the monitor interface
sudo suricata -c /etc/suricata/suricata.yaml -i eth0
```

Alerts are read from `/var/log/suricata/fast.log`.

## Replaying the attack

With capture running, the attack is carried out from Kali. Each stage can be
observed live, and the same traffic can be saved to a pcap and replayed through
Suricata (`suricata -r capture.pcap`) to validate rules repeatably.

![Monitor capturing lab traffic in promiscuous mode](../evidence/16-monitor-setup.png)
