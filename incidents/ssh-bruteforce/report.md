**Alert ID:** LAB-SSH-001 
**Severity:** Medium
**Analyst:** Hussein AL-Musaibeli
**Title:** Unsuccessful SSH Brute Force
**Sime:** Wazuh
**wazuh.agent.name:** archlinux

## 1.The 5 W's
**What:** SSH brute-force attempt against host "archlinux"
**Who:** Source IP: 192.168.122.16 -> Target User: buffer
**When:** First seen: 2026-12-21 21:18:01 (+03:00) — Last seen: 2026-12-21 22:05:14
**Where:** Host  archlinux(wazuh.agent.id=001)
**Why:**  Repeated authentication failures exceeding normal threshold 

## 2.Analysis
**Attack pattern**: Automated (363 attempts in short window → tool-based, not manual)
**Outcome**: Account locked out automatically / No successful login confirmed
**MITRE ATT&CK**: T1110 - Brute Force (T1110.001 - Password Guessing)
## 3.Log Evidence
**Rule ID:** 1e487526-76e8-52c4-8741-0119d86dfda1 (Failed authentication attempt - buffer, Level: low)
**Wazuh Events** (raw timestamps in UTC):
1. wazuh.event.id=1b8974eb-d4f6-44ca-86cf-a28f70d30f2d | event.original=Dec 21 19:05:11 archlinux sshd-session[3378]: Failed password for buffer from 192.168.122.16 port 55570 ssh2
2. wazuh.event.id=5dcc3eee-111c-4f15-ab0f-e8931049a2bb | event.original=Dec 21 19:05:09 archlinux sshd-session[3368]: Failed password for buffer from 192.168.122.16 port 55566 ssh2
