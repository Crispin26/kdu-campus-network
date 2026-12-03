# Verification plan

Nine checks, ordered from Layer 2 upward. Run them in order: a failure at step 4 with steps 1–3 passing points at routing, not at cabling or VLANs.

Run the checks for a phase before configuring the next one, then re-run the whole matrix at the end.

## Test matrix

| # | Test | Method | Pass criterion |
| --- | --- | --- | --- |
| 1 | VLAN membership | `show vlan brief` on each access switch | Every host port sits in its department VLAN; VLANs 99 and 999 present |
| 2 | Trunking | `show interfaces trunk` on each switch | All ten uplinks trunking, native VLAN 999, allowed list pruned |
| 3 | Addressing | `ipconfig /all` on hosts, `show ip dhcp binding` on the routers | Every host leases an address in its own subnet with the correct gateway and DNS server |
| 4 | Inter-VLAN routing | Ping matrix, every VLAN to every other | 100% success except where an ACL is intended to block |
| 5 | WAN adjacency | `show ip ospf neighbor` on all four routing devices | Every neighbour in `FULL` state |
| 6 | Route propagation | `show ip route ospf`; `traceroute` from main campus to branch | Remote campus subnets present as `O` routes; traceroute crosses the serial link |
| 7 | Internet edge | Ping the mail server from a campus host; `show ip nat translations` on R1-MAIN | Reply received; translation table shows the campus source address |
| 8 | Services | Browser, FTP client and mail client from a student PC | Web, FTP and mail respond **by name**, from both campuses |
| 9 | Security policy | Ping VLAN 70 → VLAN 30; SSH from an unauthorised subnet | Both denied; permitted sources still succeed |

## Ping matrix

Run from one host in each VLAN to the gateway of every other VLAN. Expected results:

| From → To | ADMIN | HR | FINANCE | Other main | Branch | Servers | Internet |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Staff VLANs (10–60) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Student Lab (70) | ❌ denied | ❌ denied | ❌ denied | ✅ | ✅ | ✅ | ✅ |
| Branch Staff (90) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Branch Student Lab (100) | ❌ denied | ❌ denied | ❌ denied | ✅ | ✅ | ✅ | ✅ |

A ❌ that succeeds means the ACL is missing or applied in the wrong direction. A ✅ that fails means routing, DHCP or trunking — work back down the matrix above.

## Packet-level demonstration

Test 9 proves the policy; this one proves the *mechanism*, and is the most useful thing to capture for a report or a demo.

Switch Packet Tracer to **Simulation** mode, filter for ARP, DNS, ICMP and HTTP, and send a packet from a student PC to the web server. Step through it and observe:

1. **ARP** resolves the default gateway on the local VLAN.
2. The frame is **802.1Q tagged** as it leaves the access switch on the trunk.
3. The multilayer switch **de-encapsulates**, makes a Layer 3 decision against the SVI, and **re-tags** onto the destination VLAN.
4. The reply returns along the same path and is **untagged** onto the access port.

Repeat towards the mail server to watch **PAT** rewrite the source address at the edge router.

## Common failures

| Symptom | Likely cause |
| --- | --- |
| Hosts get `169.254.x.x` | `ip helper-address` missing on the SVI, or the pool's network does not match the SVI subnet |
| Pings work inside a VLAN but not between VLANs | `ip routing` not enabled on the multilayer switch |
| Some VLANs reach the core, others do not | Trunk `allowed vlan` list missing an ID |
| OSPF neighbours stuck in `EXSTART`/`INIT` | MTU mismatch, or a `network` statement that does not cover the link |
| SSH refused | RSA key not generated — run `crypto key generate rsa` on the device |
| Branch reachable but internet is not | Default route missing, or `default-information originate` not configured on R1-MAIN |
