# CyberChef

CyberChef — browser-based "Swiss Army knife" for data analysis/decoding, made by GCHQ. Runs entirely client-side (JS), no install needed.

Where: https://gchq.github.io/CyberChef/ (or self-host the offline HTML build)

Core concept: drag "recipe" of operations onto your input, chained top-to-bottom, output updates live.

## Common CTF/analysis recipes:

1. Decode chains: From Base64 → From Hex → Gunzip/Raw Inflate — stack decoders until plaintext appears
1. Auto-detect: Magic operation — throws data at every recipe combo, guesses what it is (great first move on unknown blobs)
1. XOR analysis: XOR Brute Force (tries all single-byte keys), then XOR once you know the key
1. Hashing: MD5/SHA1/SHA256/NTLM etc., also Hash compare
1. Extraction: Extract IPs, Extract URLs, Extract Emails, Regular Expression, Extract Files (from raw binary)
1. Cert/network: Parse X.509 Certificate, Parse TCP, Parse SSH Host Key
1. Encoding round-trips: URL/HTML entity encode-decode, ROT13/ROT47, Base32/58/62/64/85, Punycode


Example:

<img width="1916" height="870" alt="image" src="https://github.com/user-attachments/assets/0ba9fde0-db2f-478c-9a3a-486c66961813" />
