# Building the IoTGoat Target

[IoTGoat](https://github.com/OWASP/IoTGoat) is a deliberately insecure,
OpenWrt-based firmware image published by OWASP for IoT security training. It
ships with a set of built-in challenges — hardcoded credentials, a hidden root
backdoor, insecure network services, and a documented command-injection flaw in
its web interface — which makes it a realistic stand-in for an under-patched
consumer IoT device.

## Getting the firmware

Download the latest `IoTGoat-x86.img` (or the VirtualBox-ready image) from the
official OWASP IoTGoat releases. Keep a second copy of the raw `.img` aside — it
is used later for **offline firmware analysis** (see
[`../red-team/02-weaponisation-firmware-analysis.md`](../red-team/02-weaponisation-firmware-analysis.md)).

## Running it as a VM

1. Convert the raw image to a VirtualBox disk if needed
   (`VBoxManage convertfromraw IoTGoat-x86.img IoTGoat.vdi`).
2. Create a VM (type *Linux*, *Other Linux 64-bit*), attach the `.vdi`.
3. Set its only adapter to **Internal Network → `iotlab`**.
4. Boot it. On first boot it comes up as an OpenWrt device at `192.168.1.1`.

## Services it exposes

As confirmed during reconnaissance, a default IoTGoat exposes:

- **22/tcp** — Dropbear SSH (old; needs legacy KEX/host-key algorithms to connect)
- **53/tcp** — dnsmasq DNS
- **80/tcp** — uHTTPd web server
- **443/tcp** — LuCI web configuration interface (the command-injection target)
- **5515/tcp** — `shellback`, a hidden root backdoor (a built-in challenge)
- **65534/tcp** — a telnet daemon on an unusual high port

> The firmware images are **not** committed to this repo (see `.gitignore`).
> Download them from OWASP and build the VM locally.
