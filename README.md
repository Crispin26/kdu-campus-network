# Multi-Campus University Network

A complete Cisco Packet Tracer reference design for a university with a main campus and a branch campus: ten VLANs, hardware inter-VLAN routing, OSPF over a serial WAN, centralised DHCP and DNS, PAT at the internet edge, and an access-control policy that keeps student traffic out of administrative subnets.

Built as a Data Communication and Networks course project, published so other students can read, run and fork it.

![Logical topology](images/topology.png)

---

## What's here

| | |
| --- | --- |
| **Devices** | 39 — 3 × Cisco 2911, 2 × Catalyst 3650-24PS, 10 × Catalyst 2960-24TT, 22 end devices |
| **Sites** | Main campus, branch campus, ISP |
| **VLANs** | 10–100 by department, plus VLAN 99 management and VLAN 999 native |
| **Routing** | OSPF single area 0; inter-VLAN routing on the multilayer switches |
| **Services** | DHCP relay, DNS, HTTP, FTP, SMTP/POP3 |
| **Security** | SSH management, port security, PortFast + BPDU Guard, extended ACLs, PAT |
| **Tool** | Cisco Packet Tracer 9.0.1 |

## Design in one paragraph

The network follows the three-tier hierarchical model. Ten Catalyst 2960 access switches — one per department — each trunk to a Catalyst 3650 multilayer switch at their campus. **Inter-VLAN routing happens on the 3650s, not on the routers:** they switch between VLANs in hardware, which is faster than a router-on-a-stick design and keeps all departmental traffic off the WAN router's interface. The two 2911 routers do only what they are suited to — terminating the serial WAN and translating addresses at the internet edge. A third 2911 stands in for the ISP.

## Addressing

VLAN ID maps onto the third octet, so VLAN 30 is `192.168.3.0/24`.

| VLAN | Department | Network | Gateway | Campus |
| --- | --- | --- | --- | --- |
| 10 | Administration | 192.168.1.0/24 | 192.168.1.1 | Main |
| 20 | Human Resources | 192.168.2.0/24 | 192.168.2.1 | Main |
| 30 | Finance | 192.168.3.0/24 | 192.168.3.1 | Main |
| 40 | Business | 192.168.4.0/24 | 192.168.4.1 | Main |
| 50 | Engineering & Computing | 192.168.5.0/24 | 192.168.5.1 | Main |
| 60 | Architecture & Design | 192.168.6.0/24 | 192.168.6.1 | Main |
| 70 | Student Lab | 192.168.7.0/24 | 192.168.7.1 | Main |
| 80 | IT Dept & servers | 192.168.8.0/24 | 192.168.8.1 | Main |
| 90 | Staff | 192.168.9.0/24 | 192.168.9.1 | Branch |
| 100 | Student Lab | 192.168.10.0/24 | 192.168.10.1 | Branch |
| 99 | Management | 192.168.99.0/24 · 192.168.199.0/24 | .1 | Both |

Point-to-point links: `172.16.0.0/30` and `172.16.0.4/30` router-to-switch, `10.10.10.0/30` main-to-branch WAN, `10.10.10.4/30` to the ISP, `203.0.113.0/30` on the ISP segment.

Full detail: [`docs/addressing-plan.md`](docs/addressing-plan.md).

## Repository layout

```
.
├── configs/
│   ├── 01-routers/        R1-MAIN, R2-BRANCH, ISP-CLOUD
│   ├── 02-distribution/   SW1-MAIN-CORE, SW2-BRANCH-CORE
│   └── 03-access/         ten departmental access switches
├── docs/
│   ├── design-report.pdf  four-page design and implementation report
│   ├── addressing-plan.md full VLAN, subnet and interface tables
│   └── verification-plan.md  the test matrix and expected results
├── images/
│   └── topology.png
└── packet-tracer/
    ├── campus-network-baseline.pkt    topology only, nothing configured
    └── campus-network-configured.pkt  configuration applied
```

## Getting started

**Just want to look at it:** install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) 9.0 or later and open `packet-tracer/campus-network-configured.pkt`.

**Want to build it yourself:** open `campus-network-baseline.pkt`, which has the topology cabled but no configuration, and work through `configs/` in numbered order — routers, then distribution switches, then access switches. On each device, open the **CLI** tab and:

```
enable
configure terminal
  ... paste the device's .cfg file ...
end
write memory
```

Packet Tracer ignores the comment and `version` lines it cannot parse.

**One step cannot live in a text config.** SSH needs an RSA key pair, so run this once per device:

```
configure terminal
crypto key generate rsa     # choose 1024 bits
```

The DNS records on the web server and the mail accounts on the mail server are also GUI-only — add them in the server's **Services** tab.

## Default credentials

> ⚠️ **These are lab placeholders.** Change them before using any of this outside a simulator.

| | |
| --- | --- |
| `enable secret` | `class` |
| Username | `admin` |
| Password | `cisco123` |

## Verifying it works

Nine checks, from Layer 2 upward, so a failure isolates one layer at a time — see [`docs/verification-plan.md`](docs/verification-plan.md) for the full matrix.

```
show vlan brief            # VLAN membership
show interfaces trunk      # trunks up, native VLAN 999
show ip dhcp binding       # hosts leasing in the right subnet
show ip ospf neighbor      # adjacencies FULL across the WAN
show ip route ospf         # remote campus subnets learned
show ip nat translations   # edge translation working
```

Then run a ping matrix across all VLANs, and confirm that VLAN 70 and VLAN 100 cannot reach VLANs 10, 20 or 30.

## Known limitations

These are deliberate trade-offs, left in the open so the design can be argued with:

- **Every path is a single path.** One uplink per access switch, one multilayer switch per campus, one serial link between sites. Any single failure isolates a department or the whole branch. The fix is EtherChannel uplinks, a second distribution switch running HSRP, and a backup WAN path.
- **Access uplinks run at 100 Mbps.** All ten uplink from `FastEthernet0/1` while their Gigabit ports sit unused. Moving them is a tenfold improvement at no cost.
- **The mail server sits outside the campus,** on the ISP router rather than in a DMZ behind the edge.
- **No wireless,** and one workstation per department does not exercise a /24.

Pull requests that address any of these are welcome.

## Contributing

Issues and pull requests are welcome — especially topology variants, added redundancy, and IPv6 or wireless extensions. Please keep the addressing scheme consistent and update `docs/addressing-plan.md` alongside any configuration change.

## Author

**Alingilya Crispin Njewa** — Data Communication and Networks, Semester 4
KyungDong University Global Campus

## License

[MIT](LICENSE) — use it, fork it, teach with it.
