# DFIR Home Lab

A hands-on lab log from my journey towards becoming a DFIR (Digital Forensics and Incident Response) analyst. Each day I build or test something in a safe virtual lab, record what I did, and write down what I learned.

## Lab Setup
- **Host:** my laptop running VirtualBox
- **Victim machine:** Windows 11 VM (`Win11-Victim`)
- **Attacker / tools machine:** Kali Linux VM
- **Forensics workstation:** SIFT Workstation VM (`SIFT-Workstation`)
- **Monitoring tool:** Sysmon with the SwiftOnSecurity config
- **Network:** NAT for internet, plus a private host-only network for the lab VMs

## Daily Log
| Day | Topic | Write-up | Screenshots |
|---|---|---|---|
| 1 | Installing Sysmon and reading my first event (Event ID 1) | [DAY-1 README](DAY-1%20README.md) | [dfir journey day 1 screenshots](dfir%20journey%20day%201%20screenshots) |
| 2 | Tracing processes with Sysmon ParentImage | [DAY-2 README](DAY-2%20README.md) | [2nd day lab screenshots](2nd%20day%20lab%20screenshots) |
| 3 | Sysmon Event ID 11 (file create) and Event ID 3 (network connections) | [Day3 README](Day3_README.md) | [day 3 screenshots](day%203%20screenshots) |
| 4 | SIFT Workstation setup and host-only network | [Day4 README](Day4_README.md) | [day 4 screenshots](day%204%20screenshots) |

## What I'm Learning
- Reading Sysmon events in Windows Event Viewer
- Spotting normal vs suspicious parent-child process relationships
- Tracking file creation (Event ID 11) and network connections (Event ID 3)
- Building a safe, snapshot-protected lab for experiments
- Connecting VMs with NAT and host-only networking, and troubleshooting with ping

## Up Next
- Capture and read network traffic with Wireshark, and match it with Sysmon Event ID 3
- Explore free forensic tools such as FTK Imager and Autopsy

## Note
All activity happens inside isolated virtual machines for learning purposes only.
