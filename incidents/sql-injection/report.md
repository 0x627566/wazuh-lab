**Alert ID:** LAB-SQLI-001  
**Severity:** Medium  
**Analyst:** Hussein AL-Musaibeli  
**Title:** Suspected UNION-Based SQL Injection  
**SIEM:** Wazuh  
**wazuh.agent.name:** archlinux

## 1.The 5 W's
**What:** UNION-based SQL Injection attempt against the Apache login endpoint on host "archlinux"  
**Who:** Source IP: 192.168.122.1 -> Target: `/login?id=1+UNION+SELECT+username,password+FROM+users`  
**When:** 2026-12-22 04:10:37 (+03:00)  
**Where:** Host archlinux (wazuh.agent.id=001)  
**Why:** Suspicious SQL keywords and database field names in the HTTP query parameter indicate an attempt to retrieve usernames and passwords from the users table.

## 2.Analysis
**Attack pattern**: UNION-based SQL Injection (attempt to retrieve username and password fields from the users table).  
**Outcome**: HTTP 200 OK (1324 bytes returned) / SQL Injection success not confirmed.  
**MITRE ATT&CK**: T1190 - Exploit Public-Facing Application

## 3.Log Evidence
**Wazuh Event ID:** 48c25ed5-7dfa-469f-881a-55584d7896c7  
**Log Location:** /var/log/httpd/access_log  
**Wazuh Integration:** apache-http  
**Wazuh Events** (raw timestamps in UTC):

1. `wazuh.event.id=48c25ed5-7dfa-469f-881a-55584d7896c7` | `event.start=2026-12-22T01:10:37.000Z` | `event.original=192.168.122.1 - - [22/Dec/2026:04:10:37 +0300] "GET /login?id=1+UNION+SELECT+username,password+FROM+users HTTP/1.1" 200 1324`

2. `@timestamp=2026-12-22T01:10:46.306624606Z` | HTTP response: `200` | Response size: `1324 bytes`
