# Enterprise Multi-Site Network Lab (EVE-NG)

A two-site enterprise network built in EVE-NG to practice the work done in network administration, system administration and desktop support. It includes a FortiGate HA cluster at HQ, a branch office joined to HQ by a site-to-site IPsec VPN, VLAN segmentation, a DMZ, an Active Directory domain with two domain controllers, a file server, a Microsoft SQL Server, and a Linux Ansible control node.

![Topology](images/topology.png)

---

## Lab Goals

- Design and segment a multi-VLAN network with a firewall as the inter-VLAN gateway
- Deploy a FortiGate **active-passive HA cluster** at HQ
- Connect HQ and Branch with a **site-to-site IPsec VPN**
- Isolate public-facing services in a **DMZ**
- Build an **Active Directory** domain across two sites (DC01 at HQ, DC02 at the Branch)
- Run supporting services: file server, Microsoft SQL Server, Linux web server, Ansible automation
- Simulate a realistic ISP edge using documentation (RFC 5737) address ranges

---

## Topology Overview

| Site | Edge | Firewall | Switching | Hosts |
|------|------|----------|-----------|-------|
| **HQ** | ISP-HQ (Cisco vIOS) → WAN-SW | FGT-HQ-A + FGT-HQ-B (HA cluster) | Core-HQ-SW, Access-SW1, Access-SW2, Switch-DMZ | DC01, FS01, MSQL-01, Linux-Ansible, Win4, Win5, Web-Server |
| **Branch** | ISP-BR (Cisco vIOS) | FGT-BR | Switch-BR | DC02, Win6, Win7 |

Both ISP routers get their outside address by DHCP from the home router (eero) through the EVE-NG cloud ("Net"), which gives the lab real internet access.

---

## Devices

| Device | Role |
|--------|------|
| ISP-HQ / ISP-BR | Cisco vIOS routers simulating each site's ISP |
| WAN-SW | Connects ISP-HQ to port1 on both HQ FortiGates (required for HA) |
| FGT-HQ-A / FGT-HQ-B | FortiGate HA cluster: HQ firewall, inter-VLAN routing, NAT, IPsec endpoint |
| FGT-BR | Branch firewall, NAT, IPsec endpoint |
| Core-HQ-SW | HQ core/distribution switch, trunks to both FortiGates and the access switches |
| Access-SW1 / Access-SW2 | HQ access switches (users and servers) |
| Switch-DMZ | DMZ segment, connected to both HQ FortiGates |
| Switch-BR | Branch access switch |
| SamLocal-DC01 | Windows Server: AD DS, DNS (HQ) |
| SamLocal-FS01 | Windows Server: file server (shares, NTFS permissions) |
| MSQL-01 | Windows Server: Microsoft SQL Server (Developer edition) |
| SamLocal-DC02 | Windows Server: second domain controller (Branch) |
| Linux-Ansible | Ubuntu: Ansible control node for automation |
| Web-Server | Linux web server in the DMZ |
| Win4, Win5 | HQ Windows clients |
| Win6, Win7 | Branch Windows clients |

---

## IP Addressing

### VLANs / Subnets

| VLAN | Name | Site | Members | Subnet | Gateway |
|------|------|------|---------|--------|---------|
| 10 | USERS | HQ | Win4, Win5 | 10.10.10.0/24 | 10.10.10.1 |
| 20 | SERVERS | HQ | DC01, FS01, MSQL-01, Linux-Ansible | 10.10.20.0/24 | 10.10.20.1 |
| 99 | MGMT | HQ | Switch management IPs | 10.10.99.0/24 | 10.10.99.1 |
| 30 | BR-USERS | Branch | Win6, Win7 | 10.20.30.0/24 | 10.20.30.1 |
| 40 | BR-SERVERS | Branch | DC02 | 10.20.40.0/24 | 10.20.40.1 |
| DMZ | DMZ | HQ | Web-Server | 172.16.30.0/24 | 172.16.30.1 |

Addressing scheme: `10.10.x.x` = HQ, `10.20.x.x` = Branch.

### WAN Links (static)

| Link | Device / Interface | IP |
|------|--------------------|----|
| HQ – 203.0.113.0/29 | ISP-HQ Gi0/0 (gateway) | 203.0.113.1 |
| | FGT-HQ port1 (HA cluster) | 203.0.113.2 |
| Branch – 198.51.100.0/30 | ISP-BR Gi0/2 (gateway) | 198.51.100.1 |
| | FGT-BR port1 | 198.51.100.2 |

### Internet Side (DHCP)

| Device / Interface | Address |
|--------------------|---------|
| ISP-HQ Gi0/1 | DHCP 192.168.4.x (reserved in eero) |
| ISP-BR Gi0/0 | DHCP 192.168.4.x (reserved in eero) |

> 203.0.113.0/24 and 198.51.100.0/24 are reserved documentation ranges (RFC 5737). They're used on the ISP-to-FortiGate links to stand in for public IPs.

### Zones

| Zone | Ranges | Role |
|------|--------|------|
| Inside | 10.10.x.x, 10.20.x.x, 172.16.30.x | Private LANs |
| FortiGate ↔ ISP | 203.0.113.x, 198.51.100.x | Simulated public |
| ISP ↔ eero | 192.168.4.x | Real home network |

NAT is applied on all three FortiGates and on the ISP routers.

---

## Physical Connections

### HQ

| From | To |
|------|----|
| ISP-HQ Gi0/1 | Net (home network) |
| ISP-HQ Gi0/0 | WAN-SW e0/2 |
| WAN-SW e0/0 | FGT-HQ-A port1 |
| WAN-SW e0/1 | FGT-HQ-B port1 |
| FGT-HQ-A port4 | FGT-HQ-B port4 (HA heartbeat) |
| FGT-HQ-A port2 | Core-HQ-SW e0/0 |
| FGT-HQ-B port2 | Core-HQ-SW e0/1 |
| FGT-HQ-A port3 | Switch-DMZ e0/1 |
| FGT-HQ-B port3 | Switch-DMZ e0/2 |
| Core-HQ-SW e0/3 | Access-SW1 e1/0 |
| Core-HQ-SW e0/2 | Access-SW2 e0/2 |
| Access-SW1 e0/1 / e0/2 / e0/3 | Win4 / DC01 / FS01 |
| Access-SW2 e0/3 / e0/0 / e0/1 | Win5 / MSQL-01 / Linux-Ansible |
| Switch-DMZ e0/0 | Web-Server |

### Branch

| From | To |
|------|----|
| ISP-BR Gi0/0 | Net (home network) |
| ISP-BR Gi0/2 | FGT-BR port1 |
| FGT-BR port2 | Switch-BR e0/3 |
| Switch-BR e0/2 / e0/0 / e0/1 | DC02 / Win6 / Win7 |

---

## Key Features

### FortiGate HA Cluster (HQ)
- FGT-HQ-A and FGT-HQ-B run as an active-passive cluster with port4 as the heartbeat link
- Both units connect to WAN-SW (outside), Core-HQ-SW (inside) and Switch-DMZ, so either unit can take over without recabling
- The cluster shares a single WAN IP (203.0.113.2)

### Site-to-Site IPsec VPN
- Tunnel between the HQ cluster (203.0.113.2) and FGT-BR (198.51.100.2)
- Phase 2 selectors:
  - HQ side: 10.10.10.0/24, 10.10.20.0/24, 10.10.99.0/24
  - Branch side: 10.20.30.0/24, 10.20.40.0/24
- Lets Branch clients reach HQ servers and lets DC01 and DC02 replicate

### Firewall Policies
- Inter-VLAN traffic is routed and filtered on the FortiGates (VLAN sub-interfaces on port2)
- Users reach servers only on the ports they need (e.g. DNS, SMB, TCP 1433 to MSQL-01)
- The DMZ is isolated: the internet and the LAN can reach the Web-Server, but the DMZ cannot start connections into the LAN
- Management VLAN 99 is restricted to admin access

### Active Directory
- DC01 (HQ) and DC02 (Branch) in one domain, replicating over the VPN
- DNS served by the domain controllers; clients at both sites are domain-joined
- File shares on FS01 with AD group-based permissions

### Microsoft SQL Server (MSQL-01)
- SQL Server Developer edition on a domain-joined Windows Server in VLAN 20
- Windows authentication through AD groups
- TCP 1433 allowed from VLAN 10 only by firewall policy
- Database backups stored on FS01

### Automation
- Linux-Ansible manages Linux hosts over SSH and Windows hosts over WinRM

---

## Boot Order

Start each group only after the previous one has finished booting.

1. **ISP-HQ, ISP-BR** (vIOS): wait about 1 minute
2. **FGT-HQ-A, FGT-HQ-B, FGT-BR**: wait about 2 minutes, until the console shows a login prompt
3. **Core-HQ-SW, Access-SW1, Access-SW2, Switch-DMZ, WAN-SW, Switch-BR**: these boot in seconds
4. **SamLocal-DC01**: wait until the login screen appears (about 3–5 minutes)
5. **SamLocal-FS01, SamLocal-DC02, MSQL-01**
6. **Web-Server, Linux-Ansible**
7. **Win4, Win5, Win6, Win7**: one or two at a time

---

## Verification / Testing

- [ ] HA status shows both units in sync (`get system ha status`)
- [ ] Failover test: shut down the primary and confirm traffic continues through the secondary
- [ ] IPsec tunnel is up (`diagnose vpn tunnel list`)
- [ ] Win6 (Branch) can ping and resolve DC01 and reach file shares on FS01
- [ ] AD replication between DC01 and DC02 (`repadmin /replsummary`)
- [ ] Clients get internet access through NAT
- [ ] DMZ cannot start connections into the LAN
- [ ] Win4 connects to MSQL-01 with SSMS using Windows authentication
- [ ] Ansible playbook runs against Linux and Windows hosts

---

## Skills Demonstrated

FortiGate (HA, IPsec, NAT, policies, VLAN interfaces) · Cisco IOS routing and switching (VLANs, trunking, management VLAN) · Network segmentation and DMZ design · Windows Server (AD DS, DNS, file services, multi-site AD) · Microsoft SQL Server · Linux administration · Ansible · EVE-NG lab design and documentation

---

## Tools

EVE-NG · FortiGate VM · Cisco vIOS / IOL · Windows Server · Windows 10/11 · Ubuntu · Microsoft SQL Server · SSMS · Ansible
