# SOC Fundamentals | SIEM Port Scan Investigation

A Level 1 SOC investigation from the [TryHackMe SOC Fundamentals room](https://tryhackme.com/room/socfundamentals). I reviewed a SIEM alert, traced the traffic in both directions, and used the lab's prior notification to determine whether the scan was expected.

**Finding:** The scan matched an announced internal vulnerability assessment. The SIEM also recorded return traffic from the scanned host.

## Investigation

1. **Review the alert.** Alert #167 reported port scanning from `10.0.0.8`. I reviewed the traffic records associated with the alert.
2. **Identify the scanner and target.** The records showed `NESSUS` (`10.0.0.8`) contacting multiple ports on `JOE PC` (`10.0.0.3`), including 443, 53, 22, 21, 25, and 143.
3. **Check for return traffic.** A record showed `10.0.0.3:22` sending traffic to `10.0.0.8:56927`, reversing the IPs and ports of the corresponding probe. The record establishes return traffic. The packet-level outcome is unknown from the fields shown.
4. **Verify the business context.** The lab said the vulnerability assessment team planned an internal scan from `10.0.0.8`. The source IP and observed activity matched that notification.

## Five W findings

| Question | Finding |
|---|---|
| What happened? | Port scan against an internal host. |
| When? | June 12, 2024 at 17:24, as shown in the traffic records. |
| Where? | Destination `10.0.0.3` (`JOE PC`). |
| Who? | Source `10.0.0.8` (`NESSUS`). |
| Why? | Intended internal vulnerability assessment, based on the lab notification and matching source. |

## Disposition

**Recommended closure:** Expected activity. The alert identified real scanning activity, and the evidence matched the scheduled assessment. The final screenshot shows the closure control for alert #167. The final closure confirmation is unverified.

## Evidence

- [SIEM traffic records](evidence/siem-traffic.webp) show the timestamp, hosts, ports, and return traffic.
- [Alert #167 after the investigation](evidence/alert-closure.webp) shows the alert title, source IP, and Close Alert control.

## Skills demonstrated

SIEM alert triage, network log interpretation, source and destination analysis, evidence-based classification, and SOC ticket documentation.
