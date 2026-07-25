# nessus
**Nessus** is a vulnerability scanner — made by Tenable. Its main purpose is to scan systems, networks, and applications to find security weaknesses before attackers do.

## What it actually does:

* Scans hosts/networks for known vulnerabilities (CVEs), missing patches, misconfigurations
* Checks for weak passwords, default credentials, outdated software
* Audits compliance against standards (CIS, PCI-DSS, HIPAA, etc.)
* Detects open ports, running services, and their versions
* Flags SSL/TLS issues, malware, and web app vulnerabilities

## Why it matters for you (cybersecurity path):

* It's one of the most widely used tools in SOC/vulnerability management roles — huge resume value
* Used heavily in vulnerability assessment workflows: scan → identify → prioritize (by CVSS score) → report → remediate
* Very common interview topic for SOC Analyst / VA-PT roles in Indian companies

## Typical workflow:

* Define scan target (IP range, hostname)
* Choose scan template (Basic Network Scan, Web App, Malware Scan, etc.)
* Run scan
* Review results — vulnerabilities are ranked Critical/High/Medium/Low
* Generate report, recommend fixes

nessus linux command

* sudo systemctl start nessusd
* sudo systemctl stop nessusd
* sudo systemctl status nessusd
* sudo systemctl enable nessusd    # auto-start on boot

## Access the UI after starting the service:

**https://localhost:8834**

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/490ee87e-e509-4141-82cb-cea87bb02922" />
