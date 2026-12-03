# Device configurations

One file per device, grouped by tier. **Apply them in numbered folder order** — routers first, then the distribution switches, then the access switches. Trunks must exist before SVIs are useful, SVIs before DHCP relay works, and DHCP before the access lists go on.

## Applying a config

Open the device in Packet Tracer, go to the **CLI** tab, and:

```
enable
configure terminal
  ... paste the file's contents ...
end
write memory
```

Packet Tracer ignores the `!` comment lines and the `version` line, so the whole file can go in as one paste.

## What cannot be pasted

SSH needs an RSA key pair, which no text configuration can carry. Run this once per device after pasting:

```
configure terminal
crypto key generate rsa      # choose 1024 bits
```

Until you do, `transport input ssh` on the VTY lines will accept nothing — that is expected, not a broken config.

The DNS records on the web server and the mail accounts on the mail server are configured in each server's **Services** tab in the GUI.

## Files

| Folder | Device | Role |
| --- | --- | --- |
| `01-routers/` | `R1-MAIN.cfg` | Main campus edge — WAN, DHCP pools, OSPF, PAT |
| | `R2-BRANCH.cfg` | Branch edge — WAN, DHCP pools, OSPF |
| | `ISP-CLOUD.cfg` | Simulated ISP and mail segment |
| `02-distribution/` | `SW1-MAIN-CORE.cfg` | Main campus inter-VLAN routing, SVIs, DHCP relay, student ACL |
| | `SW2-BRANCH-CORE.cfg` | Branch inter-VLAN routing, SVIs, DHCP relay, student ACL |
| `03-access/` | `SW-ADMIN.cfg` … `SW-STUDLB.cfg` | Ten departmental access switches |

## Credentials

> ⚠️ Lab placeholders. Change them before using any of this outside a simulator.

`enable secret` is `class`; the local account is `admin` / `cisco123`.
