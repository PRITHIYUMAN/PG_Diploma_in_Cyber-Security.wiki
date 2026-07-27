# Auto-detect interface, scan local network
sudo netdiscover 10.0.2.15
<img width="897" height="355" alt="image" src="https://github.com/user-attachments/assets/c5982f24-6afc-416c-8755-c7a35f848dfb" />


# Specify interface (common in VirtualBox: eth0 or eth1)
sudo netdiscover -i eth0

# Scan a specific range
sudo netdiscover -r 


# Usage:
*    netdiscover [-i device] [-r range | -l file | -p] [-m file] [-F filter] [-s time] [-c count] [-n node] [-dfPLNS]
*   -i device: your network device
*   -r range: scan a given range instead of auto scan. 10.0.2.15/24,/16,/8
*   -l file: scan the list of ranges contained into the given file
*   -p passive mode: do not send anything, only sniff
*   -m file: scan a list of known MACs and host names
*   -F filter: customize pcap filter expression (default: "arp")
*   -s time: time to sleep between each ARP request (milliseconds)
*   -c count: number of times to send each ARP request (for nets with packet loss)
*   -n node: last source IP octet used for scanning (from 2 to 253)
*   -d ignore home config files for autoscan and fast mode
*   -R assume user is root or has the required capabilities without running any checks
*   -f enable fastmode scan, saves a lot of time, recommended for auto
*   -P print results in a format suitable for parsing by another program and stop after active scan
*   -L similar to -P but continue listening after the active scan is completed
*   -N Do not print header. Only valid when -P or -L is enabled.
*   -S enable sleep time suppression between each request (hardcore mode)

# Find which interface your Host-Only network is on
ip a
<img width="997" height="273" alt="image" src="https://github.com/user-attachments/assets/4a8674b2-5c92-4495-a354-79ce0e3d87c7" />


# Then discover live hosts on that network
sudo netdiscover -i eth0 -r 10.0.2.15
<img width="988" height="333" alt="image" src="https://github.com/user-attachments/assets/634f7a1f-fbbb-4637-b326-84a55fffcf40" />
