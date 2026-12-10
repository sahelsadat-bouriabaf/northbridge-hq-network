# Addressing plan

HQ owns **172.16.0.0/22** (172.16.0.0 – 172.16.3.255). It is split with **VLSM**, largest need first, so every VLAN gets a subnet just big enough. 172.16.2.176 – 172.16.3.255 is left free for growth.

## VLAN subnets

| VLAN | Name | Hosts needed | Subnet | Mask | Gateway (SW-CORE SVI) | Usable range | Broadcast |
|---|---|---|---|---|---|---|---|
| 10 | STAFF | 400 | 172.16.0.0/23 | 255.255.254.0 | 172.16.0.1 | 172.16.0.1 – 172.16.1.254 | 172.16.1.255 |
| 30 | GUEST | 100 | 172.16.2.0/25 | 255.255.255.128 | 172.16.2.1 | 172.16.2.1 – 172.16.2.126 | 172.16.2.127 |
| 20 | SERVERS | 25 | 172.16.2.128/27 | 255.255.255.224 | 172.16.2.129 | 172.16.2.129 – 172.16.2.158 | 172.16.2.159 |
| 99 | MGMT | 10 | 172.16.2.160/28 | 255.255.255.240 | 172.16.2.161 | 172.16.2.161 – 172.16.2.174 | 172.16.2.175 |
| 999 | NATIVE-UNUSED | 0 | – | – | – | – | – |

## How the sizes were chosen

| Need | Smallest subnet that fits | Usable hosts |
|---|---|---|
| 400 | /23 | 510 |
| 100 | /25 | 126 |
| 25 | /27 | 30 |
| 10 | /28 | 14 |

## Links

| Link | Subnet | Addresses |
|---|---|---|
| SW-CORE ↔ R-HQ | 172.16.255.0/30 | R-HQ G0/1 .1 · SW-CORE G0/1 .2 |
| R-HQ ↔ ISP | 203.0.113.0/30 | ISP G0/0 .1 · R-HQ G0/0 .2 (public address used by NAT) |
| ISP ↔ Internet server | 198.51.100.0/24 | ISP G0/1 .1 · Internet server .10 |

## Fixed addresses

| Device | Address | Gateway | Role |
|---|---|---|---|
| SRV-01 | 172.16.2.130/27 | 172.16.2.129 | Intranet web + internal DNS |
| SW-FL1 | 172.16.2.162/28 | 172.16.2.161 | Management SVI |
| SW-FL2 | 172.16.2.163/28 | 172.16.2.161 | Management SVI |
| ADMIN-PC | 172.16.2.170/28 | 172.16.2.161 | IT workstation |
| Internet server | 198.51.100.10/24 | 198.51.100.1 | Public web + DNS |

## DHCP

| Pool | Network | Gateway | DNS | Excluded |
|---|---|---|---|---|
| STAFF | 172.16.0.0/23 | 172.16.0.1 | 172.16.2.130 (internal) | 172.16.0.1 – 172.16.0.20 |
| GUEST | 172.16.2.0/25 | 172.16.2.1 | 198.51.100.10 (public) | 172.16.2.1 – 172.16.2.10 |

Guests use the public DNS server because the guest ACL blocks them from the internal one.
