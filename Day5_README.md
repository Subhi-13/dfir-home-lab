# Day 5: Wireshark Packet Capture (ICMP, TCP and HTTP)

**Date:** 4 December 2026
**Lab machines:** SIFT-Workstation (capture) and Win11-Victim (traffic source)
**Network:** VirtualBox host-only network (192.168.56.0/24)

---

## Goal

Capture and read real network traffic between my two lab VMs using Wireshark, and learn to use display filters to find the packets that matter.

## Lab setup

| Machine | Role | IP address |
|---|---|---|
| Win11-Victim | Sends the traffic | 192.168.56.101 |
| SIFT-Workstation | Captures the traffic and runs a test web server | 192.168.56.102 |

- Wireshark capture interface: **enp0s8** (the host-only adapter)
- Total packets captured in the ICMP session: 251

> Note: traffic that goes out through the NAT adapter (normal internet browsing) does not pass through enp0s8, so Wireshark could not see it. To capture web traffic, I made the two VMs talk to each other directly.

---

## Task 1: ICMP (ping)

1. Started a capture on `enp0s8` in Wireshark on SIFT.
2. Ran `ping 192.168.56.102` from Win11-Victim.
3. Applied the display filter `icmp`.

**Result:** 8 packets displayed out of 251 (4 echo requests and 4 echo replies).

### What I observed in the packets

| Field | Value | Meaning |
|---|---|---|
| Type | 8 (request) / 0 (reply) | Echo request and echo reply |
| Code | 0 | No extra detail needed for ping |
| Checksum | 0x4d5a, status Good | Packet was not damaged |
| Identifier | 1 | Marks one ping session |
| Sequence number | 1 to 4 | Order of the pings |
| Data | 32 bytes | Standard Windows ping payload (`abcdefghijklmnopqrstuvwabcdefghi`) |
| TTL | 128 (Windows) and 64 (Linux) | Hints at the operating system |

**Key learning:** The TTL value and the payload pattern can reveal the operating system of a host, even without logging in to it.

![ICMP filter](day%205%20screenshots/icmp_filter.png)
![ICMP packet details](day%205%20screenshots/icmp_packet_details.png)

---

## Task 2: TCP 3-way handshake

1. Started a simple web server on SIFT:
   ```bash
   cd ~
   python3 -m http.server 8000
   ```
2. Restarted the Wireshark capture on `enp0s8`.
3. Opened `http://192.168.56.102:8000` in the browser on Win11-Victim.
4. Applied the filters `tcp.flags.syn == 1` and `tcp.port == 8000`.

### The handshake (packets 38 to 40)

| Packet | Direction | Flags | Meaning |
|---|---|---|---|
| 38 | Win11 to SIFT | SYN | "Can we connect?" |
| 39 | SIFT to Win11 | SYN, ACK | "Yes, I am ready." |
| 40 | Win11 to SIFT | ACK | "Connected." |

The browser opened a second connection at the same time (packets 41 to 43), using source port 50006. The first connection used source port 65210.

**Why `tcp.flags.syn == 1` shows only 4 packets:** it matches only packets with the SYN flag set (the SYN and the SYN-ACK of each connection). The final ACK has no SYN flag, so it is hidden.

![TCP SYN filter](day%205%20screenshots/tcp_syn_filter.png)
![TCP port 8000 filter](day%205%20screenshots/tcp_port_8000.png)

---

## Task 3: HTTP traffic

Applied the display filter `http`. 4 packets displayed out of 118.

| Packet | Info | Meaning |
|---|---|---|
| 44 | `GET / HTTP/1.1` | Win11 asks for the home page |
| 47 | `HTTP/1.0 200 OK` | SIFT sends the page |
| 51 | `GET /favicon.ico` | Browser asks for the tab icon |
| 54 | `404 File not found` | SIFT has no icon, so it returns 404 |

**Key learning:** HTTP is **plain text**. In the packet bytes I could read the `GET` request, the `Host` header and the `User-Agent` (which shows `Windows NT`). Anyone who can capture this traffic can read it. This is why HTTPS matters.

![HTTP filter](day%205%20screenshots/http_filter.png)
![Follow TCP stream](day%205%20screenshots/follow_tcp_stream.png)

---

## Display filters I practised

| Filter | What it shows |
|---|---|
| `icmp` | All ping traffic |
| `icmp.type == 8` | Only echo requests |
| `icmp.type == 0` | Only echo replies |
| `tcp.flags.syn == 1` | Only SYN and SYN-ACK packets |
| `tcp.port == 8000` | All traffic on port 8000 |
| `http` | HTTP requests and responses |
| `ip.addr == 192.168.56.101` | All traffic to or from one host |

Operators: `&&` (AND), `||` (OR), `!` (NOT).

---

## Why this matters for DFIR

- **Ping sweeps:** one host pinging many IP addresses in a row can mean network scanning.
- **ICMP tunneling:** unusually large ping payloads can hide stolen data.
- **Port scans:** many SYN packets from one source to many ports is a scan pattern.
- **Plain-text protocols:** HTTP, FTP and Telnet expose commands and data to anyone capturing the traffic.
- **Evidence:** a saved `.pcapng` file is evidence that can be reviewed again later.

## Files

- `day5_icmp.pcapng` (ICMP capture)
- `day5_tcp_http.pcapng` (TCP and HTTP capture)

## Next step

Day 6: FTK Imager and disk imaging basics.
