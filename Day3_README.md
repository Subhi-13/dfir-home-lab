# Day 3: Sysmon Event Analysis (Event ID 11 and Event ID 3)

**Date:** 1 December 2026  
**Lab:** DFIR Home Lab  
**Machine:** Win11-Victim (VirtualBox)  

---

## Objective

Generate and read two key Sysmon events: Event ID 11 (File Create) and Event ID 3 (Network Connection), then check an IP address with whois and prepare a host-only network for the lab.

## Environment

- Win11-Victim VM in Oracle VirtualBox
- Sysmon with the SwiftOnSecurity config
- Windows Event Viewer: Applications and Services Logs > Microsoft > Windows > Sysmon > Operational

## Part 1: Event ID 11 (File Create)

Command used in cmd:

```
echo test > %USERPROFILE%\Downloads\test.bat
```

A plain .txt file in C:\Users\Public was not logged. The config only watches risky file types (like .bat and .ps1) and risky folders (like Downloads and Temp).

| Field | Value |
|---|---|
| `RuleName` | `Downloads` |
| `Image` | `C:\WINDOWS\system32\cmd.exe` |
| `TargetFilename` | `C:\Users\<user>\Downloads\test.bat` |
| `CreationUtcTime` | `2026-12-01 13:24:29` |

DFIR value: shows which process created which file, where, and when.

## Part 2: Event ID 3 (Network Connection)

Filtered the Sysmon log for Event ID 3 and opened the events.

| Field | Value |
|---|---|
| `RuleName` | `Usermode` |
| `Image` | `OneDrive.Sync.Service.exe` |
| `Protocol` | `tcp` |
| `SourceIp / SourcePort` | `10.0.2.15 / 61451` |
| `DestinationIp` | `51.132.193.107` |
| `DestinationPort` | `443 (HTTPS)` |

Observation: Microsoft Edge connections did not appear, even after visiting many websites. My theory is that the SwiftOnSecurity config filters out browser traffic because it is too noisy. This matches what the config is designed to do.

## Part 3: IP Check with whois

Looked up 51.132.193.107 on whois.com.

- Maintained by MICROSOFT-MAINT
- Role: Microsoft Routing, Peering, and DNS
- Address: One Microsoft Way, Redmond, WA
- Country: GB

Conclusion: the IP belongs to Microsoft, so OneDrive connecting on port 443 is normal (benign) traffic.

## Part 4: Host-only Network Setup

1. Created a host-only network in VirtualBox (File > Tools > Network Manager) with DHCP enabled.
2. Shut down Win11-Victim.
3. Opened Settings > Network > Adapter 2, enabled it, and set Attached to: Host-only Adapter.
4. Kept Adapter 1 on NAT for internet access.
5. Started the VM and ran ipconfig to verify.

| Adapter | Type | IPv4 Address |
|---|---|---|
| `Ethernet (Adapter 1)` | `NAT` | `10.0.2.15` |
| `Ethernet 2 (Adapter 2)` | `Host-only` | `192.168.56.101` |

Purpose: a private lab network so Kali, Win11-Victim, and SIFT can talk to each other without exposing the real network. Malware testing stays contained.

## Key Learnings

- Sysmon logs only what the config tells it to log.
- Event ID 11 tracks file creation; Event ID 3 tracks network connections.
- Always check unknown IPs (whois) before judging a connection.
- Normal Windows apps like OneDrive make background connections all the time.
- Host-only networks keep lab traffic private and safe.

## Screenshots

- Event ID 11: test.bat event details
- Event ID 3: OneDrive event with IPs and port
- whois result for 51.132.193.107
- ipconfig showing both adapters

*(Add the image files to a screenshots/ folder in the repo.)*

## Next Steps

- Download and import the SIFT Workstation OVA into VirtualBox
- Attach SIFT to the host-only network
- Ping 192.168.56.101 from SIFT to Win11-Victim

