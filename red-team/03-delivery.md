# 3. Delivery

With the attack surface mapped offline, delivery means reaching the vulnerable
web interface and authenticating to it.

## Reaching the LuCI interface

The LuCI web configuration interface listens on `443/tcp`. From Kali I confirmed
it was reachable and that the command-injection controller existed behind the
admin login:

```bash
curl -sk https://192.168.1.1/cgi-bin/luci/admin/iotgoat/cmdinject -I
```

## Authenticating

The `cmdinject` endpoint is **post-authentication** — it sits behind LuCI's
admin session. IoTGoat's web admin account uses a hardcoded default password
(documented on the OWASP IoTGoat wiki and recovered during firmware analysis),
so I authenticated to LuCI as the admin user to obtain a valid session cookie
(`sysauth`). The exploit script
([`../scripts/iotgoat_rce.py`](../scripts/iotgoat_rce.py)) performs this login
step automatically and carries the session into the exploitation request.

> **Note on legacy SSH.** The device also runs an old Dropbear SSH service.
> Connecting to it requires re-enabling legacy algorithms
> (`-oHostKeyAlgorithms=+ssh-rsa -oKexAlgorithms=+diffie-hellman-group14-sha1`).
> SSH with the cracked `iotgoatuser` credential is documented as a secondary
> access path, but the attack's privilege escalation comes from the web RCE in
> the next stage, not from SSH.

![Reaching and authenticating to the LuCI interface](../evidence/08-luci-auth.png)

**ATT&CK:** T1190 Exploit Public-Facing Application (delivery of the exploit to
the web service) · T1133 External Remote Services (SSH, secondary path).
