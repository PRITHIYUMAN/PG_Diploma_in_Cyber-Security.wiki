# Amass
amass is OWASP's subdomain enumeration and attack surface mapping tool — heavier and more thorough than basic recon tools like sublist3r.

## Install on Kali
* amass -version (if installed).
* sudo apt update.
* sudo apt install amass.

## Core usage
1. Passive enumeration (no direct contact with target — safe, stealthy)
 > amass enum -passive -d example.com
2. Active enumeration (DNS resolution, more thorough, touches target)
 > amass enum -active -d example.com
3. Brute-force subdomain enum (uses wordlist)
 > amass enum -active -brute -d example.com -w /usr/share/wordlists/subdomains.txt
4. Intel gathering (find related domains/orgs before you even have a target domain)
 > amass intel -org "Company Name"

## Useful flags
<img width="892" height="341" alt="image" src="https://github.com/user-attachments/assets/b03458ac-c5d2-43d0-86ce-58076c18f0b3" />

### example
<img width="1916" height="708" alt="image" src="https://github.com/user-attachments/assets/90c699d3-f0f3-454b-a162-e6c3f968bfd2" />



