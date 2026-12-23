# SOC Alert Triage: Malicious IP Blocklist

**Type:** TryHackMe lab, "A Day in the Life of a Junior Security Analyst", simulated SOC environment
**Skills:** SIEM alert triage, IP reputation analysis, escalation, firewall blocklist management, incident documentation

## Scenario

As a Junior SOC Analyst, I monitored a SIEM dashboard for critical alerts, investigated a suspicious source IP address, verified its reputation, escalated the finding, and added the IP address to the firewall block list.

## Alerts Observed

| Time | Severity | Alert |
| --- | --- | --- |
| 31 May 2026, 19:39 | Critical | Unauthorized login attempts from 221.181.185.159 to port 22 |
| 31 May 2026, 19:43 | Critical | Successful SSH login from the suspicious IP address 221.181.185.159 |

The same source IP appeared in both critical alerts within four minutes. The sequence, unauthorized attempts followed by a successful SSH login, indicated a possible brute-force attack resulting in unauthorized access. This required immediate investigation and escalation.

## Investigation

I checked 221.181.185.159 in IP Hunter, a simulated IP reputation tool similar in purpose to AbuseIPDB and Cisco Talos Intelligence.

| Attribute | Result |
| --- | --- |
| Reputation | Malicious, involved in 4 cyber attacks |
| Country | China |
| ISP | China Mobile Communications Corporation |
| Domain | chinamobile.thm |

## Action Taken

1. Identified the repeated source IP in the two critical SIEM alerts.
2. Verified the IP address in IP Hunter and confirmed its malicious reputation.
3. Escalated the finding to the SOC team lead for further analysis.
4. With approval, added 221.181.185.159 to the firewall block list at 22:36 to stop or slow further attacks from that source.

## Evidence

![SIEM critical alerts and IP Hunter result for 221.181.185.159](screenshots/01-siem-alert-and-ip-hunter.png)

![Firewall block list showing 221.181.185.159 blocked](screenshots/02-firewall-blocklist.png)

## Lessons Learned

- Repeated alerts from one source IP should be correlated, not treated as separate events.
- A successful login after unauthorized attempts raises severity and requires escalation, not just blocking.
- IP reputation checks support, but do not replace, alert context and analyst judgment.
- Blocking contains the source, while the team lead investigates possible compromise of the accessed system.

## Limitations

This was a simulated lab environment. No production systems, real users, or real firewall rules were involved.






## 🖼️ Project Preview

### 🔹 SIEM Dashboard View
![Dashboard](https://github.com/Yoggys-Graph/SIEM-Dashboard/blob/main/assets/Cybersecurity-Projects-1.png)

### 🔹 IP Hunter / Result Screenshot
![Dashboard](https://github.com/Yoggys-Graph/SIEM-Dashboard/blob/main/assets/Cybersecurity-Projects-2.png)

### 🔹 Overview 
![Dashboard](https://github.com/Yoggys-Graph/SIEM-Dashboard/blob/main/assets/Cybersecurity-Projects-3.png)
