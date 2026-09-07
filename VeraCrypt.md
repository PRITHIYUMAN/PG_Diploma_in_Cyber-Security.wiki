# VeraCrypt
Fork of TrueCrypt (2013, after TC was abandoned/audited with concerns). Open-source, on-the-fly encryption (OTFE).

## Core concept:

1. Creates a virtual encrypted disk (container file) or encrypts a whole partition/drive
1. Mounted volumes appear as a normal drive letter/mount point; decrypted on-the-fly in RAM only — never written to disk unencrypted
1. Unmount = data instantly inaccessible again

## Encryption stack:

1. Ciphers: AES, Serpent, Twofish — usable alone or cascaded (e.g., AES-Twofish-Serpent) for defense-in-depth
1. Mode: XTS mode (designed for disk encryption — handles sector-level random access, resists certain block-reordering attacks that CBC is vulnerable to in this context)
1. Key derivation: password/keyfile → PBKDF2 (or newer: Argon2 in recent versions) with high iteration counts → slows brute force

## Key security concepts:

1. Header — each volume has an encrypted header storing the master key; header itself is encrypted with a key derived from your password. This is why forgetting the password = unrecoverable (no backdoor).
1. Plausible deniability:
  *  Hidden volumes: a second encrypted volume nested inside the free space of the outer volume, invisible without the hidden password. Under duress you can reveal the outer password only.
  *  Hidden OS: entire hidden operating system inside a hidden volume.
1. Full Disk Encryption (FDE): can encrypt the system partition, including pre-boot authentication (password prompt before OS loads).
1. Keyfiles: optional — combine password + file(s) as additional factor; file content is hashed into the key derivation.

### Attack surface / limitations (important for SOC/pentest angle):

1. Doesn't protect data while mounted — if system is compromised/running, RAM can hold keys → cold boot attacks, memory dumping (e.g., via mimikatz-style tools or forensic RAM capture) can extract keys
1. Evil maid attack: pre-boot authentication can be tampered with if attacker has physical access before you enter password
1. Brute-force resistance depends entirely on password strength — PBKDF2/Argon2 slows but doesn't stop weak passwords
1. No plausible deniability if outer volume is checked for hidden volume signatures via timestamp/statistical analysis (theoretically deniable, practically debated)
1. Forensics: tools like TCHunt heuristically flag likely VeraCrypt containers (high entropy, file size patterns) even though content can't be decrypted


