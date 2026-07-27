# WPScan

* **WPScan** is a WordPress-specific vulnerability scanner — checks for outdated core/plugins/themes, weak users, exposed config files, etc.
* only scab word press websites
* block box vulenerability scan

## Install (Kali usually has it):
* sudo apt install wpscan
* gem install wpscan

Command usage:
* Enumerate plugins
wpscan --url http://<target> --enumerate p

* Enumerate themes
wpscan --url http://<target> --enumerate t

* Enumerate usernames
wpscan --url http://<target> --enumerate u

* Enumerate everything (vulnerable plugins, themes, users, config backups)
wpscan --url http://<target> --enumerate vp,vt,u,cb,dbe

* use API token for vulnerability database (free tier available)
wpscan --url http://<target> --api-token YOUR_TOKEN --enumerate vp

* Password brute-force against known usernames (only on your own lab!)
wpscan --url http://<target> --passwords rockyou.txt --usernames admin

### Example
<img width="1918" height="966" alt="Screenshot 2026-07-23 140434" src="https://github.com/user-attachments/assets/62a1c731-4dc3-472a-85dd-3cd7c23935e9" />
