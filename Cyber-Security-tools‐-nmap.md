# nmap

## Find your target first

### Discover live hosts on your lab network
nmap -sn 10.0.2.15/24
<img width="547" height="125" alt="image" src="https://github.com/user-attachments/assets/29ab6594-fa94-4520-be93-1a73fc592538" />

## Basic scans
# Simple scan - most common ports
nmap 10.0.2.15
<img width="636" height="170" alt="image" src="https://github.com/user-attachments/assets/3935c84d-3802-4443-99c9-8c3c97ada5ae" />

#Agressive
nmap -A 10.0.2.15

# Scan a specific port
nmap -p 80 10.0.2.15 

# Scan a range of ports
nmap -p 1-1000 10.0.2.15

# Scan ALL ports (slower)
nmap -p- 10.0.2.15

sudo nmap -A -T4 -oN metasploitable_scan.txt 10.0.2.15 (open ports, versions, OS guess, and saves output — perfect)
<img width="853" height="202" alt="image" src="https://github.com/user-attachments/assets/5008d0d7-24e2-4fdb-97ab-609200e7b8ce" />


## Scan types worth knowing

nmap -sS 10.0.2.15  # SYN scan (stealthy, default with sudo)
nmap -sT 10.0.2.15  # TCP connect scan (no root needed)
nmap -sU 10.0.2.15  # UDP scan

Timing
T0-
T1-                   } for highest Traffic 
T2-
T3-
T4-Time faster

##flags 

-sV | Detect service/version running on open ports
-sC | Run default safe scripts (banner grabbing, etc.)
-O | OS detection (needs root/sudo)
-A | Aggressive scan = -sV -sC -O + traceroute
-Pn | Skip host discovery (treat host as up)
-v | Verbose output




