# Day 4: SIFT Workstation and Host-Only Network

## Goal
Add a forensics workstation (SIFT) to my lab and connect it to Win11-Victim over a private host-only network, so the VMs can talk to each other without touching my real network.

## What I Did
1. Downloaded the SIFT Workstation OVA from the official SANS page.
2. Imported it into VirtualBox with **File → Import Appliance**.
3. Renamed the VM to `SIFT-Workstation` and set the specs:
   - RAM: 4096 MB
   - CPUs: 2 (reduced from 4 so Windows and Kali stay smooth)
   - Graphics controller: VMSVGA, as VirtualBox recommended
4. Network setup for SIFT:
   - **Adapter 1:** NAT, for internet access
   - **Adapter 2:** Host-only Adapter, the same network as Win11-Victim
5. Booted SIFT, chose **Don't Upgrade** on the Ubuntu upgrade popup (an OS upgrade could break the SIFT tools), and logged in.
6. Ran `ip a` on SIFT and `ipconfig` on Win11-Victim to find the IP addresses.
7. Ran the ping test between the two VMs.
8. Took snapshots of both VMs while powered off.

## Lab Network

| Machine | NAT (internet) | Host-only (lab network) |
|---|---|---|
| SIFT-Workstation | 10.0.2.15 (`enp0s17`) | 192.168.56.102 (`enp0s8`) |
| Win11-Victim | 10.0.2.15 | 192.168.56.101 |

Both VMs show 10.0.2.15 on NAT because each VM sits behind its own separate NAT. The host-only addresses are the ones that matter for talking between the VMs.

## Problems I Faced and How I Solved Them

| Problem | Cause | Fix |
|---|---|---|
| Clicked **Finish** on the import before changing settings, and the settings were greyed out | VirtualBox locks a VM's settings while the import is still running | Waited for the import to finish, then changed the name, CPUs and network |
| "Invalid settings detected" warning in the settings window | Graphics controller was VBoxVGA, and VirtualBox recommends VMSVGA | Changed it to VMSVGA (Display → Screen) |
| SIFT looked stuck on first boot at "Loading essential drivers" | It was still booting, and then restarted into the GRUB menu | Pressed Enter on **Ubuntu** in the GRUB menu and waited for the desktop |
| `ping: command not found` on SIFT | The `ping` tool is not installed by default | Installed it with `sudo apt update && sudo apt install -y iputils-ping` (SIFT's default user has passwordless sudo, so no password prompt) |
| SIFT → Win11-Victim ping showed 100% packet loss | Windows Firewall blocks incoming ping by default | Tested the other direction (Windows → SIFT), which worked, so the network was fine |
| Both VMs crashed with a VirtualBox "Critical Error" while Win11-Victim was taking a snapshot at 99% | Taking a snapshot of a **running** VM while both VMs run is heavy on RAM and disk | Clicked OK, checked the VMs and snapshots were fine, confirmed 211 GB free on D:, then shut down each VM and took snapshots while **powered off** |

## Results
- Win11-Victim → SIFT: `ping 192.168.56.102` got 4 of 4 replies, 0% loss ✅
- Both VMs have working NAT (internet) and host-only (lab) adapters ✅
- Snapshots taken on both machines ✅

## What I Learned
- NAT gives a VM internet access, while host-only creates a private network between my VMs and the host.
- A VM can have two network adapters at the same time, each with its own IP.
- `ip a` (Linux) and `ipconfig` (Windows) show a machine's IP addresses.
- A failed ping does not always mean a broken network. A firewall can block ICMP, so testing both directions helps find the real cause.
- Snapshots are safer and faster when the VM is powered off.
- Running two VMs on 16 GB RAM is tight, so close heavy apps first.

## Snapshots Taken
- **SIFT-Workstation:** `Clean SIFT + host-only network`
- **Win11-Victim:** `Host-only network tested`

## Up Next
- Day 5: Wireshark. Capture traffic on the host-only network and match it with Sysmon Event ID 3 on Win11-Victim.
- Later: FTK Imager and Autopsy.

## Note
All activity happens inside isolated virtual machines for learning purposes only.
