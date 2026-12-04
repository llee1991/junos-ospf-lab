# junos-ospf-lab
A two-firewall Junos lab built around OSPF inter-box routing, with isolated
lab segments behind each unit. The primary SRX345 handles ISP uplink, NAT,
and three routed lab VLANs with per-port input filters restricting traffic
to a known set of hosts. The secondary SRX320 extends the topology with two
additional VLAN segments bridged via IRB. Security policies enforce
least-privilege access: the management PC gets only RDP and HTTP/HTTPS to
specific targets, while the SRX boxes themselves retain full SSH/ping
reachability for administration.

## Topology
<img width="600" height="280" alt="SRX OSPF VLAN Network Architecture-2026-12-03-214402" src="https://github.com/user-attachments/assets/f9c3edb1-a82b-45b4-bdb0-ced4c67f7ddc" />
<svg id="export-svg" width="100%" xmlns="http://www.w3.org/2000/svg" class="flowchart" style="max-width: 1176.55126953125px;" viewBox="-13.58282470703125 46.04594802856445 1176.55126953125 547.7360229492188" role="graphics-document document" aria-roledescription="flowchart-v2">

> **Note:** All IPs in this repo are illustrative. The 192.168.x.x subnets are RFC 1918 and safe to show as-is. ISP and cross-device addresses are anonymized.

## Devices

| Host | Role | Interfaces |
|------|------|------------|
| SRX345 | Primary router — DHCP, security policies, OSPF | ISP uplink, 3× lab ports, OSPF link |
| SRX320 | Secondary router — OSPF peer, VLAN gateway | OSPF link, 2× VLAN ports (via IRB) |
| Targets | 3x Raspberry Pi 3b+, 1x Control by Web (any), 1x Raspberry Pi 4B+ | device local ETH |

> **Note:** Target Pi IP's were manually configured x.x.x.10 respectively, Control by Web IP is standard default for this manufacture (192.168.1.2).

## Lab Segments

| Segment | Gateway | Subnet | DHCP Range | Behind |
|---------|---------|--------|------------|--------|
| VLAN 1 | 192.168.1.1 | 192.168.1.0/24 | .2 – .10 | SRX345 ge-0/0/1 |
| VLAN 2 | 192.168.2.1 | 192.168.2.0/24 | .2 – .10 | SRX345 ge-0/0/2 |
| VLAN 3 | 192.168.3.1 | 192.168.3.0/24 | .2 – .10 | SRX345 ge-0/0/3 |
| VLAN 2 (320) | 10.10.2.1 | 10.10.2.0/24 | .2 – .10 | SRX320 irb.0 |
| VLAN 3 (320) | 10.10.3.1 | 10.10.3.0/24 | .2 – .10 | SRX320 irb.1 |   

## Features

- OSPF area 0 between both SRX units
- Per-port input filters on SRX345 lab ports (only .2–.10 + DHCP permitted)
- Least-privilege security policies:
  - Management PC: RDP to Pi 4B+, HTTP/HTTPS to Control by Web device
  - SRX boxes: full SSH/ping to all lab devices
- DHCP on all SRX ports (range .2–.10)   

## Files

- `srx345/srx345.conf` — full config (passwords redacted)
- `srx320/srx320.conf` — full config (passwords redacted)
- `pc/routes.txt` — static routes on the management PC

## Requirements

- 2× Juniper SRX (345 + 320) running Junos 24.4R2+
- 4× Raspberry Pi (or equivalent) as lab endpoints
- 1× management PC on the ISP uplink   

## Additional Setup
- Run in an elevated PowerShell or CMD. The -p flag makes it persistent across reboots.
   - Required command to allow PC access to device(s) (anonymized):
   - HTTPS: route add 192.168.1.0 mask 255.255.255.0 10.0.0.1 -p
   - RDP: route add 192.168.3.0 mask 255.255.255.0 10.0.0.1 -p
 
 - Pi configurations for RDP:
   - xrdp can't create a second graphical session for the same user — it's a systemd limitation. ⁠

   - Fix 1: Disable auto-login (most likely cause)
     - On the Pi: sudo raspi-config
       → System Options → S6 Auto Login → answer No to both questions → Reboot ⁠
       - After reboot, the Pi console shows a login screen. ⁠ Don't log in there — just RDP in. ⁠

   - Fix 2: If you need the console to stay logged in
     - Create a separate user just for RDP:
       - sudo adduser rdpuser
       - sudo usermod -aG sudo,video,render rdpuser
