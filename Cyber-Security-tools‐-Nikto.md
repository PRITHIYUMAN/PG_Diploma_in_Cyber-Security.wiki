# Niktio
Nikto is an open-source web server scanner that checks for outdated software, dangerous files/CGIs, misconfigurations, and known vulnerabilities.

install
 sudo apt install nikto

scan
 nikto -h http://192.168.1.1
<img width="1917" height="418" alt="image" src="https://github.com/user-attachments/assets/5b2ec2cc-59b5-4a52-9780-1cc331b8cd1e" />


### What it checks for:

* Outdated server software/versions
* Default files and directories that shouldn't be exposed
* Insecure HTTP headers
* Common misconfigurations
* Potentially dangerous files/scripts
* XSS, SQLi indicators (basic checks, not exploitation)

##  Useful flags:

* -h → host/target
* -p → port(s)
* -ssl → force SSL
* -o → output file
* -Format → txt, html, csv, xml
* -Tuning → limit scan to specific vuln categories (1=file upload, 2=misconfig, 9=SQLi, etc.)
* -evasion → IDS evasion techniques
* -Display V → verbose output


## Common usage examples:
Basic scan against a target
nikto -h http://192.168.1.10

Scan with specific port
nikto -h http://192.168.1.10 -p 8080

Scan HTTPS site
nikto -h https://192.168.1.10 -ssl

Save output to a file
nikto -h http://192.168.1.10 -o report.html -Format html

Scan multiple ports
nikto -h 192.168.1.10 -p 80,443,8080

Use a specific tuning option (e.g., only check for SQLi)
nikto -h http://192.168.1.10 -Tuning 9

# Scan through a proxy
nikto -h http://192.168.1.10 -useproxy http://127.0.0.1:8080