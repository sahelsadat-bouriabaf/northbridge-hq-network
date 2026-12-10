# Northbridge Logistics – HQ Office Network (Cisco)

A secure, multi-VLAN headquarters network for a fictional logistics company, designed, built, tested and troubleshot in **Cisco Packet Tracer** using Cisco IOS routers and switches.

> Lab project built while studying for the Cisco CCNA (200-301). All addresses and passwords are lab values only – never publish real credentials.

---

## What this project shows

| Area | What I did |
|---|---|
| **Design** | Gathered requirements, chose a two-tier design, planned addressing with VLSM |
| **Switching** | 4 VLANs, 802.1Q trunks, pruned allowed VLANs, unused native VLAN |
| **Routing** | Layer 3 core switch with SVIs (inter-VLAN routing), static default and summary routes |
| **Services** | DHCP pools per VLAN, internal and external DNS, NAT/PAT to the internet |
| **Security** | SSH v2 only, local users, management ACL, port security, PortFast + BPDU guard, guest-isolation ACL, unused ports shut down |
| **Operations** | 14-test verification plan, 6 documented troubleshooting incidents |

---

## Topology

```mermaid
graph TD
  INET[Internet server<br/>198.51.100.10] --- ISP[ISP router]
  ISP ---|203.0.113.0/30| RHQ[R-HQ 2911<br/>NAT/PAT, default route]
  RHQ ---|172.16.255.0/30 routed| CORE[SW-CORE 3560 Layer 3<br/>VLAN gateways, DHCP, guest ACL]
  CORE ---|trunk 10,30,99| FL1[SW-FL1 2960<br/>Floor 1]
  CORE ---|VLAN 20| SRV[SRV-01<br/>Web + DNS]
  CORE ---|trunk 10,99| FL2[SW-FL2 2960<br/>Floor 2]
  FL1 ---|VLAN 10| PC12[Staff PCs<br/>PC1, PC2]
  FL1 ---|VLAN 30| AP[AP-GUEST<br/>SSID NB-Guest]
  AP -. Wi-Fi WPA2 .- LAP[Guest laptop]
  FL2 ---|VLAN 10| PC34[Staff PCs<br/>PC3, PC4]
  FL2 ---|VLAN 99| ADM[ADMIN-PC]
```

Screenshot of the Packet Tracer workspace: [`screenshots/topology.png`](screenshots/)

---

## Requirements

| Need | VLAN | Devices | Rule |
|---|---|---|---|
| Staff | 10 | 400 | Reach servers and the internet |
| Servers | 20 | 25 | Fixed addresses |
| Guest Wi-Fi | 30 | 100 | Internet only – never company networks |
| Management | 99 | 10 | Only place SSH to network devices is allowed from |

## Addressing plan (VLSM from 172.16.0.0/22)

| VLAN | Name | Subnet | Gateway | Usable range |
|---|---|---|---|---|
| 10 | STAFF | 172.16.0.0/23 | 172.16.0.1 | 172.16.0.1 – 172.16.1.254 |
| 30 | GUEST | 172.16.2.0/25 | 172.16.2.1 | 172.16.2.1 – 172.16.2.126 |
| 20 | SERVERS | 172.16.2.128/27 | 172.16.2.129 | 172.16.2.129 – 172.16.2.158 |
| 99 | MGMT | 172.16.2.160/28 | 172.16.2.161 | 172.16.2.161 – 172.16.2.174 |

Full plan including links and fixed devices: [`docs/addressing-plan.md`](docs/addressing-plan.md)

---

## Key design decisions

- **Layer 3 core switch** routes between VLANs; the edge router only handles internet access and NAT.
- **Guest isolation** with an extended ACL applied *inbound* on the guest SVI – traffic is filtered the moment it enters the core.
- **Management plane locked down**: SSH v2 only, local usernames, and `access-class` so only the MGMT subnet can log in.
- **Trunks** use an unused native VLAN (999), allow only needed VLANs, and disable DTP.
- **Edge ports** use port security (max 2, sticky, restrict), PortFast and BPDU guard; spare ports are shut down.

More detail: [`docs/design-decisions.md`](docs/design-decisions.md)

---

## Repository contents

| Folder | Contents |
|---|---|
| [`configs/`](configs/) | Full configuration for every device, in build order |
| [`docs/`](docs/) | Addressing plan, design decisions, test plan |
| [`troubleshooting/`](troubleshooting/) | Six incident reports: symptom → investigation → root cause → fix |
| [`screenshots/`](screenshots/) | Evidence for each test |
| [`packet-tracer/`](packet-tracer/) | The `.pkt` file to open in Cisco Packet Tracer |

## Build order

1. Base security on every Cisco device – in each config file
2. Access switches: [`SW-FL1`](configs/SW-FL1.txt), [`SW-FL2`](configs/SW-FL2.txt)
3. Core switch: [`SW-CORE`](configs/SW-CORE.txt)
4. Edge router: [`R-HQ`](configs/R-HQ.txt)
5. Simulated internet: [`ISP`](configs/ISP.txt)
6. Servers, PCs, access point, laptop: [`end-devices.md`](configs/end-devices.md)

---

## Verification

14 tests covering addressing, inter-VLAN routing, DNS, NAT, guest isolation, SSH restrictions, BPDU guard and config persistence.
Results: [`docs/test-plan.md`](docs/test-plan.md)

## Troubleshooting

| # | Symptom | Root cause |
|---|---|---|
| 1 | Floor 2 staff get 169.254.x.x | VLAN 10 removed from trunk allowed list |
| 2 | Intranet works, internet doesn't | `ip nat inside` missing on R-HQ |
| 3 | Guests can reach the intranet | Guest ACL not applied to VLAN 30 SVI |
| 4 | IT can ping a switch but not SSH | VTY lines allow Telnet only |
| 5 | One PC offline after hardware swap | Port-security sticky MAC violation |
| 6 | Sites work by IP, not by name | Wrong DNS server in DHCP pool |

Reports: [`troubleshooting/`](troubleshooting/)

---

## What I learned

<!-- Write 3–5 sentences in your own words after you finish. For example: what was hardest, what surprised you, what you would do differently. -->

## Next steps

- Part 2: branch offices in Rome and Turin connected over WAN links with OSPF and a backup path
- Add IPv6 dual-stack addressing
- Add Syslog and SNMP monitoring

## Tools

Cisco Packet Tracer · Cisco IOS (2911 router, 3560 and 2960 switches)
