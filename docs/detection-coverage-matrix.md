# Detection Coverage Matrix

How each Red Team action is covered by Blue Team detection, and whether the
detection is **content-based** (matches payload/behaviour) or a coarser
**port/flow backstop**.

| Red Team action | Indicator of compromise | Detection | Type | Rule |
|-----------------|-------------------------|-----------|------|------|
| Nmap scan | 30+ connects to many ports in seconds; RST storm | Threshold on SYNs per source | behaviour | SID 1000001 |
| cmdinject RCE | HTTP request to `…/iotgoat/cmdinject` with `;` `|` `` ` `` | URI + metacharacter content match | **content** | SID 1000002 |
| Reverse shell delivery | `mkfifo` + `/bin/sh` in request body | payload content match | **content** | SID 1000003 |
| shellback backdoor use | Banner "Successfully Connected to IoTGoat" | banner content match | **content** | SID 1000004 |
| shellback backdoor use | SYN to 5515 | port match | backstop | SID 1000005 |
| Root shell / C2 | `uid=0(` interactive shell output | shell content match | **content** | SID 1000006 |
| Persistence backdoor | SYN to 9999 after reboot | port match | backstop | SID 1000007 |
| Shadow exfiltration | `root:` … `:0:0:` on the wire | shadow-content match | **content** | SID 1000008 |
| Shadow exfiltration | Outbound transfer to attacker on 4444 | flow match | backstop | SID 1000009 |

## Coverage summary

- **Every kill-chain stage has at least one detection.**
- The highest-value stages (exploitation, C2, exfiltration) are covered by
  **content-based** rules that survive a port change.
- Port/flow rules are kept only as low-priority backstops, never as the sole
  detection for a stage.

## Gaps and honest limitations

- Encrypted channels would defeat the cleartext content rules; detection would
  then have to fall back on flow anomalies (volume, timing, destination).
- The scan threshold (30 in 5 s) is tuned for the lab and would need adjusting
  for a noisier production network.
- Behavioural detections for botnet activity (beaconing cadence, outbound scan
  from the device) are described in the write-ups but not yet encoded as rules —
  a natural next extension.
