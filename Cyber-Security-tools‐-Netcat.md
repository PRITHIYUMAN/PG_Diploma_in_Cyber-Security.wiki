# Netcat

Netcat is a raw TCP/UDP socket tool. It doesn't understand HTTP, SSH, FTP, or any application protocol — it just opens a socket and pushes bytes in either direction. Whatever protocol you want to speak, you type it yourself (or pipe it in). This is why it's called the "Swiss Army knife" — it's protocol-agnostic.

## Core concept: sockets, not protocols

Every network communication ultimately comes down to a socket — an endpoint defined by an IP + port + protocol (TCP/UDP). Applications like a browser or SSH client build a protocol on top of a socket. Netcat skips that layer and gives you the raw socket directly.

* Application Layer   →  (nothing — you provide this manually)
* Transport Layer      →  TCP or UDP socket  ← netcat operates here
* Network Layer         →  IP

## Useful flags



