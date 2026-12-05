# DFIR Home Lab

My hands-on journey to becoming a **Digital Forensics and Incident Response (DFIR) Analyst**. I build a home lab on my laptop with VirtualBox, do one lab task every other day, and write it up here the next day.

## Lab environment

| Machine | Purpose |
|---|---|
| Win11-Victim | Windows 11 Pro VM with Sysmon, used as the target machine |
| SIFT-Workstation | Forensic workstation for analysis and packet capture |
| Kali Linux | Existing Kali VM on the same laptop |

Network: VirtualBox NAT plus a host-only network (192.168.56.0/24).

## Progress log

| Day | Topic | Write-up |
|---|---|---|
| Day 1 | Win11-Victim VM setup and Sysmon install | [Day 1](DAY-1%20README.md) |
| Day 2 | Sysmon Event ID 1 (process creation): whoami, hostname, ipconfig and ParentImage | [Day 2](DAY-2%20README.md) |
| Day 3 | Sysmon Event ID 11 (file create) and Event ID 3 (network connection) | [Day 3](Day3_README.md) |
| Day 4 | SIFT Workstation import, host-only network and ping test | [Day 4](Day4_README.md) |
| Day 5 | Wireshark: ICMP, TCP 3-way handshake and HTTP capture | [Day 5](Day5_README.md) |

## Tools used so far

- VirtualBox
- Windows 11 Pro
- Sysmon (SwiftOnSecurity config) and Event Viewer
- SIFT Workstation
- Wireshark
- Python `http.server`

## Skills practised

- Reading Sysmon events (process, file and network activity)
- Building an isolated lab network
- Capturing and filtering network traffic
- Reading ICMP, TCP and HTTP packets

## Up next

- Day 6: FTK Imager and disk imaging basics
- Autopsy for disk analysis

## About

Subhiksha G A, II B.Sc. Computer Science with Cyber Security. Building a public record of my DFIR learning.

## Note
All activity happens inside isolated virtual machines for learning purposes only.
