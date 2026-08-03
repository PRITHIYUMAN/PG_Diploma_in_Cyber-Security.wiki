# Tcpdump
tcpdump is a packet sniffer — it captures raw network packets passing through a network interface and lets you inspect them. It doesn't generate traffic; it just listens and reads what's already flowing.

## How it works (core concept)
1. libpcap — tcpdump is built on top of libpcap (packet capture library), which is the actual engine that talks to the OS kernel and pulls raw packets off the network interface, bypassing normal protocol processing.
1. Promiscuous mode — normally, a network card only accepts packets addressed to it. tcpdump puts the interface into promiscuous mode, so it captures all packets on the network segment, not just ones meant for your machine. (This matters a lot on hubs/switches with port mirroring — on a switched network you only see broadcast/multicast + your own traffic unless you're doing ARP spoofing, SPAN port, or similar.)
1. Kernel-level capture — packets are captured at a low level (below the normal TCP/IP stack processing), which is why tcpdump can see malformed or unusual packets that never reach the application layer.
1. BPF (Berkeley Packet Filter) — this is the filtering engine. When you write a filter like port 80 or host 192.168.1.1, tcpdump compiles it into BPF bytecode, which runs inside the kernel to filter packets before they're even handed to userspace. This is why tcpdump is fast — filtering happens early, not after full capture.

## Understanding TCP flags is key to reading tcpdump output meaningfully:
<img width="908" height="393" alt="image" src="https://github.com/user-attachments/assets/edf90e6a-4838-4ba5-9c80-c83678783c3d" />

### This is literally the 3-way handshake you'd see in sequence:
* > Client → Server: [S]        (SYN)
* > Server → Client: [S.]       (SYN-ACK)
* > Client → Server: [.]        (ACK)

## Why it matters for security work
* Passive recon — see what's actually talking on a network without injecting anything
* MITM/spoofing verification — confirm ARP spoofing or DNS spoofing worked by watching real traffic flow through your machine
* Exploit verification — during a pentest, confirm your payload actually left the attacking machine and reached the target (or came back)
* IDS/detection evasion understanding — since tcpdump shows raw packets, it helps you understand what an IDS/IPS is actually inspecting

## Difference from Wireshark (conceptually)

Same underlying engine (libpcap), different interface:
* tcpdump = CLI, lightweight, good for servers/scripting, real-time triage
* Wireshark = GUI, deep protocol dissection, better for full analysis and payload reconstruction
### example


