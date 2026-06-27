# SSH-Brute-Force-Attack-Detection-using-Splunk


# SSH Brute Force Attack Detection using Splunk

## Project Overview

This project demonstrates the detection of an SSH brute-force attack using Splunk Enterprise in a SOC home lab. The lab consists of two Kali Linux virtual machines: one acting as the attacker and the other as the victim. The victim machine is configured with the Splunk Universal Forwarder, which forwards authentication logs to Splunk Enterprise running on a Windows 11 host. Security events are analyzed using SPL queries to identify brute-force activity.

---

## Objectives

- Simulate an SSH brute-force attack.
- Collect authentication logs from the victim machine.
- Forward logs to Splunk Enterprise.
- Detect repeated failed SSH login attempts.
- Identify attacker IP address and targeted accounts.
- Perform basic SOC-style log analysis.

---

## Lab Environment

| Component | Details |
|-----------|---------|
| Host Machine | Windows 11 |
| SIEM Platform | Splunk Enterprise |
| Attacker VM | Kali Linux |
| Victim VM | Kali Linux Purple |
| Log Collection | Splunk Universal Forwarder |
| Monitored Log | /var/log/auth.log |
| Receiving Port | 9997 |

---

## Lab Architecture

```
                 SSH Brute Force
+------------------------+
| Kali Linux (Attacker)  |
+-----------+------------+
            |
            | SSH Login Attempts
            |
+-----------v------------+
| Kali Purple (Victim)   |
| SSH Server             |
| Universal Forwarder    |
+-----------+------------+
            |
            | Forward Authentication Logs
            | TCP 9997
            |
+-----------v------------+
| Windows 11 Host        |
| Splunk Enterprise      |
+------------------------+
```

---

## Attack Scenario

A brute-force attack was launched from the Kali Linux attacker machine against the SSH service running on the Kali Purple victim machine using Hydra. Authentication logs generated during the attack were collected by the Splunk Universal Forwarder and forwarded to Splunk Enterprise for analysis.

---

## Attack Tool

- Hydra
- OpenSSH
- Kali Linux
- Kali Purple
- Splunk Universal Forwarder
- Splunk Enterprise

---

## Detection Logic

Authentication logs were analyzed to identify repeated failed SSH login attempts from the same source IP.

Example SPL Query:

```spl
index=main source="/var/log/auth.log" "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip,user
| where count>=5
| sort -count
```

---

## Verification

The attack was successfully detected by confirming:

- Failed SSH login attempts were indexed.
- Source IP address of the attacker was identified.
- Target usernames were extracted.
- Authentication logs were searchable in Splunk.
- SPL queries accurately detected brute-force activity.

---

## Indicators of Compromise (IOCs)

- Multiple failed SSH login attempts.
- High number of authentication failures from a single IP.
- Repeated login attempts against the same account.
- SSH authentication failures within a short time period.

---

## MITRE ATT&CK Mapping

| Tactic | Technique |
|---------|-----------|
| Credential Access | T1110 – Brute Force |

---

## Screenshots

1. Lab Architecture
2. Kali Purple SSH Service
3. Hydra Attack Command
4. Authentication Logs
5. Splunk Search Results
6. SPL Detection Query
7. Extracted Attacker IP
8. Event Statistics
9. Timeline View

---

## Skills Demonstrated

- Splunk Enterprise
- Splunk Universal Forwarder
- Linux Log Analysis
- SSH Security Monitoring
- SPL Query Development
- Hydra
- SOC Investigation
- Incident Detection

---

## Future Improvements

- Configure real-time alerts.
- Create brute-force detection dashboards.
- Detect successful logins after multiple failures.
- Integrate email notifications.
- Add automated response workflows.

---

## Author

**Mohd Shadab Khan**

SOC Analyst Home Lab Project
