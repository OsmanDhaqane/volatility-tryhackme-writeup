# Volatility TryHackMe Writeup

This repository contains my writeup for the TryHackMe **Volatility** room.

The room focuses on memory forensics using Volatility 3 to investigate two compromised Windows systems.

## Investigation Summary

### Case 001

The first memory image involved a banking trojan masquerading as an Adobe-related process.

The investigation included:

- Identifying the Windows build version
- Finding the suspicious process
- Examining its parent process
- Dumping the process memory
- Extracting the adversary's user-agent
- Identifying suspicious banking domains

### Case 002

The second memory image involved a WannaCry ransomware infection.

The investigation included:

- Identifying the ransomware processes
- Tracing the process hierarchy
- Locating the malware executable
- Examining loaded DLLs
- Finding a known malware mutex
- Identifying the ransomware working directory
- Listing files associated with the infection

## Tools and Techniques

- Volatility 3
- Process listing and scanning
- Parent-child process analysis
- Process memory dumping
- String extraction
- DLL analysis
- Handle and mutex analysis
- Memory-based file scanning

## Writeup

The complete walkthrough is available in:

[View the full PDF writeup](volatility-tryhackme-writeup.pdf)

## Disclaimer

This writeup was created for educational and portfolio purposes only. All testing was performed in the relevant lab environment.

© 2026 Osman Dhaqane. All rights reserved.
