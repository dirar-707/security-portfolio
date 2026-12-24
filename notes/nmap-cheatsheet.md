# Nmap Cheat Sheet

## The three-scan workflow

### 1. Fast full port sweep
```bash
nmap -p- --min-rate 1000 -T4 <target> -oN all_ports.txt
```
- `-p-` scans all 65535 TCP ports (default Nmap only checks the top 1000)
- `--min-rate 1000` sends at least 1000 packets/sec, speeds up a full sweep
- `-T4` timing template, "aggressive", good default for labs
- `-oN` saves output in human-readable format — always save it

### 2. Deep scan on the ports found open
```bash
nmap -sC -sV -p <ports> <target> -oN detailed.txt
```
- `-sV` version detection — identifies the actual service and version
  behind each port, not just the port number
- `-sC` runs Nmap's default scripts (NSE) — grabs banners, titles,
  certs, and other useful recon data
- `-p <ports>` restricts the scan to only the ports found open in step 1

### 3. UDP top ports
```bash
sudo nmap -sU --top-ports 20 <target>
```
- UDP scanning needs root (`sudo`)
- `-sU` switches to UDP instead of TCP
- UDP has no handshake, so scans are slow and often report
  `open|filtered` rather than a clean answer
- Easy to forget, but DNS, SNMP, TFTP, NTP all live here

## Reading port states

| State | Meaning |
|---|---|
| open | a service is listening |
| closed | reachable, but nothing is listening — host answered with RST |
| filtered | a firewall dropped the probe — no answer at all |

Use `--reason` to see *why* a port got its state (`no-response` = firewall
drop, `reset` = closed, `admin-prohibited` = ICMP block).

## Other useful flags
- `-Pn` — skip the ping check, scan anyway (needed when a host blocks ICMP)
- `-sn` — host discovery only, no port scan, lists live hosts on a subnet
- `-A` — shortcut for `-sC -sV -O --traceroute` (adds OS detection + traceroute)

## Pre-scan checklist
- Confirm the target IP actually belongs to what you think it is
  (check `ipconfig`/`ip a` on the target itself)
- Confirm you're on a network you control, not a monitored/corporate one
- Confirm you have permission to scan the target

## Real example: filtered vs. open
Scanned my own HP laptop (Windows Firewall active) — almost every port
came back `filtered`, `no-response`. Then scanned a Metasploitable2 VM
on the same network — 20+ ports came back `open`, including FTP, SSH,
Telnet, SMTP, DNS, HTTP, and MySQL. Same scan command, completely
different result, because one host has a working firewall and the other
is intentionally vulnerable.
