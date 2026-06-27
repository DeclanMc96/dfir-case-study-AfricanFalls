# DFIR Case Study: Unauthorized Reconnaissance & Credential Extraction

**Author:** Declan McGrath-Hughes  
**Role:** Cybersecurity Analyst  
**Date:** June 2026  

## Executive Summary
A digital forensics investigation was conducted on a suspect Windows endpoint to determine the extent of unauthorized activities. The investigation revealed that the threat actor, operating under the email alias `dreammaker82@protonmail.com`, utilized the workstation (IP: `192.168.1.20`) to conduct reconnaissance against the target domain `dfir.science`. Geolocation data extracted from photographic artifacts attributes the physical origin of the actor to Zambia. Furthermore, systemic vulnerabilities allowed for the extraction and cracking of local account credentials.

## Scope and Methodology
- **Image Integrity:** Verified forensic image hash (`9471e69c95d8909ae60ddff30d50ffa1`).
- **Forensic Tools:** FTK Imager, RegistryExplorer, ShellBagsExplorer,DB Browser (SQLite), Hashcat.
- **Artifacts Analyzed:** Windows Registry (SAM/SYSTEM), ShellBags, Exif Metadata, Execution Logs.

## Key Findings

### 1. Threat Actor Attribution & Intent
* The user's primary email for these activities was identified as `dreammaker82@protonmail.com`.
* Photographic evidence (Exif metadata) places the suspect's physical location in Zambia.
* The suspect's intent was confirmed by the presence of `password cracking lists` on the system.

### 2. Network Activity & Reconnaissance
* The suspect machine operated from the local IP address `192.168.1.20`.
* Network reconnaissance tools were deployed targeting the external domain `dfir.science`.

### 3. File System & Execution Artifacts
Forensic analysis of the ShellBags registry keys confirmed the suspect's directory traversal:
* **Source Path:** `Desktop\This PC\Pictures\Camera`
* **Destination Path:** `Desktop\This PC\Pictures\Contact`
* Timeline analysis identified a critical system event occurring at `2021-04-29 18:22:17`.
* Execution tracking verified the suspicious binary was executed `0 times`.

### 4. Credential Compromise
The SAM registry hive was exported and parsed. The NTLM hash for the user 'Anon' was successfully cracked via dictionary attack, confirming the vulnerability of local accounts.

`>` **Target Hash:** `3DE1A36F6DDB8E036DFD75E8E20C4AF4`
`>` **Attack Mode:** Dictionary/Mask (`?a?a?a?a?a?a!`)
`>` **Recovered Plaintext:** `AFR1CA!`

Recovered plaintext credentials for the primary user 'John Doe', revealing the password: `ctf2021`.

## Conclusion
The evidence conclusively ties the user of this endpoint to targeted reconnaissance against `dfir.science`. The recovery of local passwords and the presence of password-cracking lists suggest preparations for further lateral movement or privilege escalation.
