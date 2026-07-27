# wireshark

* Wireshark is a network protocol analyzer/packet sniffer — lets you capture and inspect traffic in detail.
* open scource network protocol analyzer


## Install (Kali has it pre-installed, otherwise):
* sudo apt install wireshark
* sudo usermod -aG wireshark $USER   # so you don't need sudo every time

Basic usage:

* GUI: just launch wireshark, pick an interface, hit start
* CLI version (tshark) for scripting/headless captures

### For your home lab (great combo with nmap/Metasploitable2):

* Start Wireshark capturing on your VirtualBox internal network interface
* Run an nmap scan or Metasploit exploit against Metasploitable2 from Kali
* Watch the actual packets — SYN scans, handshakes, exploit traffic in real time

Example
<img width="1919" height="1079" alt="Screenshot 2026-07-24 112201" src="https://github.com/user-attachments/assets/2ab31cb2-025b-4570-a7df-f8e28c59f9d3" />
