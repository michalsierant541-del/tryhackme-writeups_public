# TryHackMe Write-ups — Learning Notes

Short learning notes from TryHackMe rooms, written while working through the
Jr Penetration Tester path. Each note covers what I learned, the design flaws
in the room, and how to fix them.

No flags, no step-by-step solutions, no exploit code.

## Who I am

Aspiring Junior Penetration Tester based in Bydgoszcz, Poland.
TryHackMe: [ompotiq](https://tryhackme.com/p/ompotiq) — Top 4%,
Pre Security Certificate (July 2026), Jr Penetration Tester path in progress
(about halfway, Nmap module completed).

## Rooms

| Room | Category | Level | Notes |
| --- | --- | --- | --- |
| W1seGuy | Cryptography | Easy | [Cryptography/W1seGuy](Cryptography/W1seGuy) — repeating-key XOR, known-plaintext attack, and why key reuse leaks the whole message |
| Blue | Exploitation | Easy | [Exploitation/Blue](Exploitation/Blue) — MS17-010 (EternalBlue), unpatched SMBv1, and why patching and disabling legacy protocols matters |
| Confidential | Digital Forensics / Document Analysis | Easy | [Confidential](Linux/Confidential.md) — PDF structure, embedded images, and why covering up sensitive data is not redaction |
| Pickle Rick | Exploitation | Easy | [Exploitation/pickle-rick.md](Exploitation/pickle-rick.md) — web enumeration, secrets in public files, command panels, and least privilege |

More rooms will be added here as I complete them, in the same format:
what I learned, design flaws, mitigation — nothing more.
