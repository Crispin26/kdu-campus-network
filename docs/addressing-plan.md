# Addressing plan

Every address in the network, in one place. VLAN ID maps onto the third octet, so VLAN 30 is `192.168.3.0/24`.

## User VLANs

| VLAN | Name | Department | Network | Gateway (SVI) | DHCP range | Campus |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | ADMIN | Administration | 192.168.1.0/24 | 192.168.1.1 | .11 – .254 | Main |
| 20 | HR | Human Resources | 192.168.2.0/24 | 192.168.2.1 | .11 – .254 | Main |
| 30 | FINANCE | Finance | 192.168.3.0/24 | 192.168.3.1 | .11 – .254 | Main |
| 40 | BUSINESS | Business | 192.168.4.0/24 | 192.168.4.1 | .11 – .254 | Main |
| 50 | ENG-COMP | Engineering & Computing | 192.168.5.0/24 | 192.168.5.1 | .11 – .254 | Main |
| 60 | ARCH-DES | Architecture & Design | 192.168.6.0/24 | 192.168.6.1 | .11 – .254 | Main |
| 70 | STUD-LAB | Student Lab | 192.168.7.0/24 | 192.168.7.1 | .11 – .254 | Main |
| 80 | IT-SERVERS | IT Dept & servers | 192.168.8.0/24 | 192.168.8.1 | .11 – .254 | Main |
| 90 | STAFF | Staff | 192.168.9.0/24 | 192.168.9.1 | .11 – .254 | Branch |
| 100 | STUD-LB | Student Lab | 192.168.10.0/24 | 192.168.10.1 | .11 – .254 | Branch |

Addresses `.1` to `.10` in every subnet are excluded from DHCP and reserved for gateways, switch management and servers.

## Infrastructure VLANs

| VLAN | Name | Purpose | Main campus | Branch campus |
| --- | --- | --- | --- | --- |
| 99 | MANAGEMENT | Switch SVIs for SSH management | 192.168.99.0/24 | 192.168.199.0/24 |
| 999 | NATIVE-UNUSED | Native VLAN on trunks; unused access ports | — | — |

Access switch management addresses run from `.11` upward in the order the switches appear in `configs/03-access/`.

## Point-to-point links

| Link | Subnet | Near end | Far end |
| --- | --- | --- | --- |
| R1-MAIN Gi0/0 ↔ SW1-MAIN-CORE Gi1/0/1 | 172.16.0.0/30 | 172.16.0.1 | 172.16.0.2 |
| R2-BRANCH Gi0/0 ↔ SW2-BRANCH-CORE Gi1/0/1 | 172.16.0.4/30 | 172.16.0.5 | 172.16.0.6 |
| R1-MAIN Se0/1/1 ↔ R2-BRANCH Se0/2/0 | 10.10.10.0/30 | 10.10.10.1 | 10.10.10.2 |
| R1-MAIN Se0/1/0 ↔ ISP-CLOUD Se0/1/0 | 10.10.10.4/30 | 10.10.10.5 | 10.10.10.6 |
| ISP-CLOUD Gi0/0 ↔ Mail server | 203.0.113.0/30 | 203.0.113.1 | 203.0.113.2 |

The main campus router is the DCE end on both serial links and supplies the clock rate.

`203.0.113.0/24` is reserved for documentation by [RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737), used here instead of live public address space.

## Servers

| Server | Address | VLAN | Services |
| --- | --- | --- | --- |
| Web / DNS | 192.168.8.11 | 80 | HTTP, DNS |
| FTP | 192.168.8.10 | 80 | FTP |
| Mail | 203.0.113.2 | — (ISP segment) | SMTP, POP3 |

All DHCP pools hand out `192.168.8.11` as the DNS server and `kdu.local` as the domain name.

## Switch port assignments

### Distribution — SW1-MAIN-CORE (Catalyst 3650-24PS)

| Port | Role | VLANs allowed |
| --- | --- | --- |
| Gi1/0/1 | Routed uplink to R1-MAIN (`no switchport`) | — |
| Gi1/0/2 | Trunk to SW-ADMIN | 10, 99, 999 |
| Gi1/0/3 | Trunk to SW-HR | 20, 99, 999 |
| Gi1/0/4 | Trunk to SW-FINANCE | 30, 99, 999 |
| Gi1/0/5 | Trunk to SW-BUSINESS | 40, 99, 999 |
| Gi1/0/6 | Trunk to SW-ENG-COMP | 50, 99, 999 |
| Gi1/0/7 | Trunk to SW-ARCH-DES | 60, 99, 999 |
| Gi1/0/8 | Trunk to SW-STUDLAB | 70, 99, 999 |
| Gi1/0/9 | Trunk to SW-IT-DEPT | 80, 99, 999 |
| Gi1/0/10–24 | Unused — VLAN 999, shut down | — |

### Distribution — SW2-BRANCH-CORE (Catalyst 3650-24PS)

| Port | Role | VLANs allowed |
| --- | --- | --- |
| Gi1/0/1 | Routed uplink to R2-BRANCH (`no switchport`) | — |
| Gi1/0/2 | Trunk to SW-STAFF | 90, 99, 999 |
| Gi1/0/3 | Trunk to SW-STUDLB | 100, 99, 999 |
| Gi1/0/4–24 | Unused — VLAN 999, shut down | — |

### Access switches (Catalyst 2960-24TT)

Every access switch follows the same pattern:

| Port | Role |
| --- | --- |
| Fa0/1 | 802.1Q trunk uplink to its distribution switch, native VLAN 999 |
| Fa0/2 | Workstation — access port in the department VLAN |
| Fa0/3 | Printer, or a server on SW-IT-DEPT |
| Fa0/4 | Second server on SW-IT-DEPT only; unused elsewhere |
| Fa0/5–24 | Unused — VLAN 999, shut down |
| Gi0/1–2 | Unused — shut down |

Host ports carry PortFast, BPDU Guard and port security with a maximum of two MAC addresses and `violation restrict`.

> **Known issue:** the uplinks sit on FastEthernet0/1 (100 Mbps) while Gi0/1 and Gi0/2 are free. Moving each uplink to GigabitEthernet0/1 is a tenfold improvement at no cost and requires only re-cabling plus swapping the interface name in the config.
