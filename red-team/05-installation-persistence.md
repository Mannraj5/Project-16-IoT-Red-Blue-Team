# 5. Installation — Reboot-Persistent Backdoor

With a root reverse shell from the RCE, I made the foothold permanent so it
survives a reboot.

## Installing the persistence service

OpenWrt uses `/etc/init.d/` procd init scripts. From the root shell I dropped a
custom init service ([`../scripts/persistence_update`](../scripts/persistence_update))
at `/etc/init.d/update` that starts a bind-shell backdoor on **port 9999** at
every boot, then enabled and started it:

```sh
# on the device, as root
cp update /etc/init.d/update
chmod +x /etc/init.d/update
/etc/init.d/update enable
reboot
```

Naming it `update` makes it blend in with legitimate services. After the reboot
the device comes back up with the backdoor already listening on 9999.

![Installing and enabling the persistent init service](../evidence/11-persistence-install.png)

## Proving persistence after reboot

To prove the persistence actually survives a reboot (and to resolve an issue
seen in testing where the device came back up without its static IP), the clean
proof is:

1. Reboot the device.
2. Confirm `eth0` has `192.168.1.1` (restore it on the console with
   `ifconfig eth0 192.168.1.1` if the interface comes up without it).
3. From Kali, reconnect to the backdoor: `nc 192.168.1.1 9999` → root shell.

![Reconnecting to the persistence backdoor after a reboot](../evidence/12-persistence-reboot.png)

**ATT&CK:** T1543 Create or Modify System Process · T1037 Boot or Logon
Initialization Scripts.
