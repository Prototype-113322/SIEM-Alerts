## Event Details

- **Event ID:** 119
- **Event Time:** 2022-02-28 22:48:05 (UTC+03:00)
- **Rule:** SOC169 - Possible IDOR Attack Detected
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Medium

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** Consecutive requests to the same page
- **HTTP Request Method:** POST
- **Requested URL:** [https://172.16.17.15/get_user_info/](https://172.16.17.15/get_user_info/)

## Network Information

- **Source IP Address:** 134.209.118.137
- **Destination IP Address:** 172.16.17.15
- **Hostname:** WebServer1005

## Device Information

- **User-Agent:** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)`
- **Device Action:** Allowed
