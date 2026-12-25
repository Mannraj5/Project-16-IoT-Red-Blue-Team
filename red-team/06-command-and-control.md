# 6. Command and Control

My command-and-control channel is the root shell from the exploitation stage,
backed by the persistent backdoor on port 9999. Through it I can issue arbitrary
commands to the compromised device at will — exactly as an attacker controlling
a bot in a botnet would.

## The handler

The C2 handler ([`../scripts/c2_handler.py`](../scripts/c2_handler.py)) is a
small listener that catches the reverse shell / backdoor connection and gives a
simple interactive console to run commands on the device and log the session.
It is intentionally minimal and lab-scoped — it is a teaching artefact that
shows how a bot "phones home", not a general-purpose C2 framework.

```bash
python3 scripts/c2_handler.py --lhost 192.168.1.50 --lport 4444
```

Through this channel I read a range of sensitive files from the device — its
full shadow file, its user database and its system configuration — to show the
level of control achieved.

![Issuing commands to the device over the C2 channel](../evidence/13-c2-session.png)

With a reliable root command channel in place, the device could equally be
directed to scan or attack other hosts, which is the basis of enrolling it into
a botnet.

**ATT&CK:** T1071 Application Layer Protocol · T1105 Ingress Tool Transfer ·
T1095 Non-Application Layer Protocol (raw TCP backdoor).
