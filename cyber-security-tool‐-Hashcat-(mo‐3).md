# hashcat
hashcat — the password cracking/recovery tool.

## Basic syntax
hashcat -m <hash_type> -a <attack_mode> <hashfile> <wordlist/mask>
## Common attack modes(-a)
* 0 — straight (wordlist)
* 1 — combination (two wordlists)
* 3 — brute-force/mask
* 6 / 7 — hybrid wordlist+mask / mask+wordlist
## Common hash types (-m)
* 0 — MD5
* 100 — SHA1
* 1000 — NTLM
* 1800 — sha512crypt (Linux shadow)
* 22000 — WPA-PBKDF2 (modern WPA/WPA2 handshakes)
* 13100 — Kerberoast (RC4)

### Everyday examples
Wordlist attack with rockyou
* hashcat -m 1000 -a 0 ntlm_hashes.txt rockyou.txt

Wordlist + rule (common combo) 
* hashcat -m 0 -a 0 hashes.txt rockyou.txt -r rules/best64.rule

Mask attack (8-char, all lowercase+digit)
* hashcat -m 1000 -a 3 hashes.txt ?l?l?l?l?l?l?d?d

Crack a WPA2 handshake (hccapx/22000 format)
* hashcat -m 22000 -a 0 capture.hc22000 rockyou.txt

Show cracked results
* hashcat -m 1000 hashes.txt --show

## Useful flags
* -O — optimized kernel (faster, some length limits)
* -w 3 — workload profile (1=low, 4=insane)
* --force — skip warnings (careful with this)
* -o out.txt — write cracked output
* --session / --restore — resume long runs

## Example;

<img width="1917" height="861" alt="image" src="https://github.com/user-attachments/assets/252b3024-56c5-4f63-9909-da44bd414f95" />





