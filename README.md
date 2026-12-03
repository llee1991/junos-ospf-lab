# junos-ospf-lab
Two SRX firewalls running OSPF, with three isolated lab segments behind the primary box.

## Topology
```mermaid
---
config:
  layout: fixed
---
flowchart TB
    ISP["ISP<br>10.0.0.0/24"] --> SRX345["SRX345<br>10.255.0.1/30"]
    ISP ~~~ SRX320["SRX320<br>10.255.0.2/30"]
    SRX345 <-- "10.255.0.0/30 (OSPF)" --> SRX320
    SRX345 -- "ge-0/0/1" --> V1["192.168.1.0/24<br>GW: .1 <br> DHCP: .2 – .10<br>(VLAN 1)"]
    SRX345 -- "ge-0/0/2" --> V2["192.168.2.0/24<br>GW: .1 <br> DHCP: .2 – .10<br>(VLAN 2)"]
    SRX345 -- "ge-0/0/3" --> V3["192.168.3.0/24<br>GW: .1 <br> DHCP: .2 – .10<br>(VLAN 3)"]
    SRX320 -- "ge-0/0/2 · irb.1" --> V3B["10.10.3.0/24<br>GW: .1 <br> DHCP: .2 – .10<br>(VLAN 3)"]
    SRX320 -- "ge-0/0/1 · irb.0" --> V2B["10.10.2.0/24<br>GW: .1 <br> DHCP: .2 – .10<br>(VLAN 2)"]
    n1[ ]

    n1@{ shape: rounded}
    style n1 fill:transparent,stroke-width:4px,stroke-dasharray: 5,stroke:#2962FF
    SRX320 -->|"ge-0/0/2 · irb.1"| V3B     
```

> **Note:** All IPs in this repo are illustrative. The 192.168.x.x subnets are RFC 1918 and safe to show as-is. ISP and cross-device addresses are anonymized.

## Devices

| Host | Role | Interfaces |
|------|------|------------|
| SRX345 | Primary router — DHCP, security policies, OSPF | ISP uplink, 3× lab ports, OSPF link |
| SRX320 | Secondary router — OSPF peer, VLAN gateway | OSPF link, 2× VLAN ports (via IRB) |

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
- Per-port input filters (only .2–.10 + DHCP permitted per segment)
- Least-privilege security policies:
  - Management PC: RDP to one Pi, HTTP/HTTPS to one device only
  - SRX boxes: full SSH/ping to all lab devices
- DHCP on all lab segments (range .2–.10)

## Files

- `srx345/srx345.conf` — full config (passwords redacted)
- `srx320/srx320.conf` — full config (passwords redacted)
- `pc/routes.txt` — static routes on the management PC

## Requirements

- 2× Juniper SRX (345 + 320) running Junos 24.4R2+
- 4× Raspberry Pi (or equivalent) as lab endpoints
- 1× management PC on the ISP uplink   
