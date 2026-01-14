<img width="2500" height="1200" alt="{41A6920F-346B-417A-A94E-3EE0C988448B}" src="https://github.com/user-attachments/assets/d412a0b1-e413-48d6-bacc-b3047c91ce00" />

# Swift Networks — Multi-site Enterprise Lab

## Overview
This repository documents a production-style, multi-site campus network lab (Headquarters + Branch-1 + Branch-2).  
The goal: realistic enterprise design with VLANs, HSRP for gateway redundancy, L2 Port-Channels for distribution redundancy, OSPF (Area 0), DHCP services, NAT at the edge, NTP/SNMP/Syslog centralization, and security features (DHCP Snooping, DAI/ARP Inspection, Port-Security).

This repo holds:
- Running configs (startup-configs) for each device (sanitized)
- Network diagram (see `topology.png`)
- README (this file) — architecture, IP plan, verification steps, and known issues/fixes.

---

## Topology (high level)
- HQ: `HQ-CORE` (router), `HQ-DSW1` & `HQ-DSW2` (3650 L3 switches), 3 x Access switches (HQ-ASW#)
- Branch 1: `BR1` (router), `BR1-DSW1`, `BR1-DSW2` (3650 L3 switches), 3 x Access switches
- Branch 2: `BR-2` (router), `BR2-DSW1`, `BR2-DSW2`, access switches
- Central services: `SRV1` (DNS, Syslog, DHCP aggregated* — DHCP is also served by routers in branches / HQ as configured)

\* DHCP is served by routers at the sites in this lab.

---

## Device inventory
(Devices present in configs supplied)
- Routers
  - `HQ-CORE` (Cisco 2911)
  - `BR1` (Cisco 2911)
  - `BR-2` (Cisco 2911)
- Distribution / Core switches (Cisco 3650 / 3850 style)
  - `HQ-DSW1`, `HQ-DSW2`
  - `BR1-DSW1`, `BR1-DSW2`
  - `BR2-DSW1`, `BR2-DSW2`
- Access switches (examples)
  - `HQ-ASW1` (and siblings)
  - `BR1-ASW1` (and siblings)
  - `BR2-ASW1` (and siblings)
- Services:
  - `SRV1` (10.10.40.4) — DNS, central syslog, sample services

---

## VLAN & IP addressing summary (site-by-site)

### Global VLANs (consistent IDs)
- VLAN 10 — Users (HQ)
- VLAN 20 — Phones
- VLAN 30 — Servers (HQ)
- VLAN 40 — Finance (HQ)
- VLAN 50 — Finance (Branch1)
- VLAN 60 — Marketing (Branch1)
- VLAN 70 — Treasury / Ops (Branch1 / Branch2 as applicable)
- VLAN 80 / 90 / 95 — Branch2 service networks
- VLAN 99 — Management
- VLAN 1000 — Native (unused) on trunks

### HQ (examples from configs)
- SVI / HSRP VIPs (HQ-DSW pair)
  - VLAN10: 10.10.10.0/24 — VIP 10.10.10.1
    - HQ-DSW1: 10.10.10.2
    - HQ-DSW2: 10.10.10.3
  - VLAN20: 10.10.20.0/24 — VIP 10.10.20.1
  - VLAN30: 10.10.30.0/24 — VIP 10.10.30.1
  - VLAN40: 10.10.40.0/24 — VIP 10.10.40.1
  - VLAN99 (Mgmt): 10.10.99.0/24 — VIP 10.10.99.1

- Router uplinks & loopbacks
  - `HQ-CORE` loopback: 10.255.0.2/32
  - Example point-to-point: 10.0.0.13/30, 10.0.0.17/30, 10.0.0.2/30 (toward WAN)

### Branch 1 (BR1)
- VLAN20 (Phones): 10.20.20.0/24 — VIP 10.20.20.1
- VLAN50 (Finance): 10.20.50.0/24 — VIP 10.20.50.1
- VLAN60 (Marketing): 10.20.60.0/24 — VIP 10.20.60.1
- VLAN70 (Treasury): 10.20.70.0/24 — VIP 10.20.70.1
- VLAN99 (Mgmt): 10.20.99.0/24 — VIP 10.20.99.1
- Router/Loopbacks:
  - BR1 Loopback0: 10.255.0.5
  - BR1 upstream links: 10.0.0.21/30, 10.0.0.25/30, S0 interface 10.0.0.10/30.

### Branch 2 (BR-2)
- VLAN20 (Phones): 10.30.20.0/24 — VIP 10.30.20.1
- VLAN80 (Customer Service): 10.30.80.0/24 — VIP 10.30.80.1
- VLAN90 (Operations): 10.30.90.0/24 — VIP 10.30.90.1
- VLAN95 (Loans & Credit): 10.30.95.0/24 — VIP 10.30.95.1
- VLAN99 (Mgmt): 10.30.99.0/24 — VIP 10.30.99.1
- BR-2 Loopback0: 10.255.0.8; uplinks 10.0.0.29/30 etc.

---

## Routing & High Availability
- **Routing protocol:** OSPF (process 1), Area 0 (single-area design).
- **Router default origination:** `HQ-CORE` injects default route (default-information originate).
- **HSRP:** configured on distribution switches for each VLAN with the VIPs above (HSRP v2). Priorities set to control active/standby per VLAN.

---

## DHCP
- DHCP pools exist at each site router:
  - `HQ-CORE` provides central pools for HQ: IT (10.10.10.0), Phone (10.10.20.0), Servers (10.10.40.0), Management (10.10.99.0), etc.
  - `BR1` and `BR-2` provide DHCP pools for their local VLANs (10.20.x.x and 10.30.x.x respectively).
- Exclusions: first N addresses reserved (management, static hosts).

---

## NAT / Internet
- NAT configured on `HQ-CORE`: PAT pool `203.0.113.192 - 203.0.113.207` and static NAT for SRV1 `10.10.40.4 -> 203.0.113.113`.
- Floating static default configured for failover.

---

## Security & Services
- DHCP Snooping enabled on access switches (VLANs as configured), uplinks set as trusted.
- Dynamic ARP Inspection configured and tied to DHCP Snooping.
- Port security used on access ports (sticky MACs, restrict mode).
- SSH v2 enabled with VTY ACL limiting to IT subnet (10.10.10.0/24).
- SNMPv2 community `swiftsnetworks` configured (recommend migration to SNMPv3).
- NTP configured with authentication keys (ntp trusted-key 1) pointing to site NTP servers.
- Syslog forwarding to central server 10.10.40.4.

---

## Port-channel & STP
- Distribution pair uses Port-Channel1 (L2 trunk) for inter-DSW redundancy.  
  - Po1 trunks: VLANs allowed per site (see SVI lists).
- Spanning-tree: Rapid PVST configured; root priorities chosen to align with HSRP active devices.

---

## How to reproduce (lab)
- Files in `/configs/` contain the startup-configs for each device (sanitized).  
- Load into Packet Tracer / GNS3 / EVE-NG (images: 2911 routers, 3650 switches).  
- Recommended order to boot:
  1. Start Syslog/DNS/NTP server VM (`SRV1`) with static IP 10.10.40.4
  2. Start HQ-CORE router
  3. Start DSWs
  4. Start branch routers and DSWs
  5. Start access switches

---

## Useful verification commands
Run these on relevant devices during validation:

- `show ip interface brief`
- `show standby brief` (HSRP)
- `show ip ospf neighbor`
- `show ip route`
- `show etherchannel summary`
- `show vlan brief`
- `show ip dhcp binding`
- `show ip dhcp snooping binding`
- `show ntp associations`
- `show logging`
- `show running-config | section username`

---

## Repo structure suggestion
