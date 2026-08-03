# Zenmap
Zenmap is the GUI frontend for Nmap — useful for visualizing scans instead of reading raw terminal output.

## Install (if not already on Kali)
sudo apt update
sudo apt install zenmap

## Launch
sudo zenmap

## Basic usage

* Target field — enter IP/hostname (e.g. your Metasploitable2 VM IP)
* Profile dropdown — choose a scan type:
1. > Intense scan — thorough, OS detection + version detection
1. > Quick scan — fast, top ports only
1. > Regular scan — basic nmap with no options
1. > Ping scan — host discovery only
* Click Scan
Useful tabs after a scan
1. > Nmap Output — raw terminal-style results.
1. > Ports/Hosts — sorted table of open ports and services.
1. > Topology — visual network map.
1. > Host Details — OS guess, uptime, etc.

### Example
<img width="1915" height="992" alt="image" src="https://github.com/user-attachments/assets/e2d38101-e561-41e7-8c5a-e17ae0219e0a" />
