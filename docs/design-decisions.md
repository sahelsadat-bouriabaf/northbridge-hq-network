# Design decisions

| Decision | Reason |
|---|---|
| One VLAN per user group | Smaller broadcast domains; guests separated from company traffic |
| Layer 3 core switch routes between VLANs | Faster than router-on-a-stick and the usual design in real offices |
| Edge router handles only internet and NAT | Keeps internal routing and internet jobs apart; simpler to troubleshoot |
| Summary route 172.16.0.0/22 on R-HQ | One route covers every HQ subnet, including future ones |
| VLSM addressing | Each VLAN sized to its need; space left for growth |
| DHCP on the core switch | Staff and guests addressed automatically; servers and network devices static |
| Guests get public DNS | Internal DNS is unreachable for guests by design |
| Guest ACL inbound on VLAN 30 SVI | Filters guest traffic as soon as it enters the core; one ACL protects every company VLAN |
| SSH v2 only, local users, `access-class` | Encrypted management, personal accounts, and logins only from the MGMT subnet |
| Native VLAN 999 (unused) on trunks | Defeats VLAN-hopping through the native VLAN |
| Trunks allow only needed VLANs, DTP disabled | Less unnecessary traffic and no accidental trunks |
| Port security: max 2, sticky, restrict | Unknown devices blocked and logged; the real PC keeps working |
| PortFast + BPDU guard on edge ports | Instant connection for PCs; ports shut if a switch is plugged in |
| No port security on the AP port | Many guest devices share that one port |
| Unused ports shut down, VLAN 1 SVI shut | No open doors |
| `no ip domain-lookup`, `logging synchronous` | Faster, cleaner CLI work |

## Known limitations (lab scope)

- Single core switch and single ISP link: no redundancy yet (planned in Part 2 with OSPF and a backup path).
- Lab passwords are stored in this repository for learning purposes only.
