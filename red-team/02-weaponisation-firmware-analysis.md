# 2. Weaponisation — Offline Firmware Analysis

Rather than hammering the live services blindly, I took an **offline
firmware-analysis** approach — a technique specific to IoT. Working on a copy of
the firmware image on Kali means I can recover credentials and map the attack
surface without sending a single packet to the device.

## Extracting the firmware

```bash
binwalk -e IoTGoat-x86.img
```

`binwalk` unpacked the embedded Linux EXT and SquashFS filesystems from the
image, giving me offline access to the device's files.

![Extracting the firmware image with binwalk](../evidence/04-binwalk-extract.png)

![The recovered SquashFS root filesystem](../evidence/05-squashfs-root.png)

## Recovering credentials offline

From the extracted root filesystem I read `/etc/shadow` directly, obtaining the
MD5 password hashes for the `root` and `iotgoatuser` accounts — without ever
touching the live device. This is exactly why hardcoded credentials baked into
firmware are dangerous: anyone who gets the firmware recovers them offline.

![Password hashes read from the firmware's /etc/shadow](../evidence/06-shadow-hashes.png)

I then cracked the hashes with **John the Ripper**. The standard `rockyou`
wordlist churned through millions of candidates and recovered nothing, because
IoT defaults are not common human passwords:

```bash
john --format=md5crypt --wordlist=rockyou.txt shadow.txt   # no result
```

Knowing IoT devices reuse the defaults found in malware like **Mirai**, I built
a small custom wordlist of well-known IoT default credentials
([`../scripts/iot_creds.txt`](../scripts/iot_creds.txt)) and ran John against
that instead. It recovered the `iotgoatuser` password immediately — a credential
taken straight from Mirai's default list.

```bash
john --format=md5crypt --wordlist=iot_creds.txt shadow.txt  # cracked
```

![Cracking the hash with the custom IoT/Mirai wordlist](../evidence/07-john-crack.png)

## Mapping the web attack surface

Offline analysis also exposes the **web attack surface** that the exploitation
stage uses. The firmware's LuCI controller `iotgoat.lua` includes the IoTGoat
`cmdinject` challenge page and the **`webcmd`** action it submits to
(`/cgi-bin/luci/admin/iotgoat/webcmd`), whose handler runs the `cmd` form value
directly as root. The web interface's administrative login is a documented
hardcoded default. Finding the vulnerable action and its authentication offline
means I walk into the exploitation stage already knowing exactly where the
command-injection flaw is.

**ATT&CK:** T1591 Gather Victim Info · T1110 Brute Force (offline hash
cracking) · T1552.001 Unsecured Credentials: Credentials In Files.
