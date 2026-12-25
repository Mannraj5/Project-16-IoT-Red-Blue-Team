# MITRE ATT&CK Mapping

Each kill-chain stage mapped to ATT&CK techniques, with the detection that
catches it. Tactics use ATT&CK for Enterprise (closest fit for a Linux/OpenWrt
IoT device).

| Kill-chain stage | ATT&CK tactic | Technique (ID) | Detection |
|------------------|---------------|----------------|-----------|
| Reconnaissance | Reconnaissance / Discovery | Active Scanning (T1595); Network Service Discovery (T1046) | Suricata SID 1000001; Wireshark SYN/RST burst |
| Weaponisation | Credential Access | Brute Force (T1110) offline; Unsecured Credentials: Credentials in Files (T1552.001) | N/A (offline, off-device) |
| Delivery | Initial Access | Exploit Public-Facing Application (T1190); External Remote Services (T1133, SSH secondary) | Suricata SID 1000002 (request to cmdinject) |
| Exploitation | Execution / Priv. Esc. | Command and Scripting Interpreter (T1059); Exploitation for Privilege Escalation (T1068) | Suricata SID 1000002/1000003/1000006 |
| Installation | Persistence | Create or Modify System Process (T1543); Boot/Logon Init Scripts (T1037) | Suricata SID 1000006/1000007 |
| Command & Control | Command and Control | Application Layer Protocol (T1071); Non-Application Layer Protocol (T1095) | Suricata SID 1000006 (shell content) |
| Actions on Objectives | Collection / Exfiltration | Data from Local System (T1005); Exfiltration Over Alternative Protocol (T1048) | Suricata SID 1000008/1000009 |

## Reported findings (not the primary path)

| Finding | ATT&CK | Note |
|---------|--------|------|
| Shipped `shellback` root backdoor (5515) | Persistence/Priv. Esc. — Server Software Component / pre-installed backdoor | Real weakness; reported and detected (SID 1000004), but the attack escalates via the web RCE, not this backdoor |
| Telnet daemon on 65534 | Initial Access — External Remote Services (T1133) | Unnecessary plaintext service; recommend disabling |
| Hardcoded firmware credentials | Credential Access — T1552.001 | Recovered offline; fix is unique strong passwords |
