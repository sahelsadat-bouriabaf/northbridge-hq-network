# Verification test plan

Mark each result ✅ Pass or ❌ Fail and link a screenshot. Tests marked *(should fail)* prove a security control works.

| # | Test | From | Command / action | Expected result | Result | Evidence |
|---|---|---|---|---|---|---|
| 1 | Staff PC gets an address | PC1 | `ipconfig` | 172.16.0.21 or higher, gateway 172.16.0.1 | ⬜ | |
| 2 | Reach own gateway | PC1 | `ping 172.16.0.1` | Replies | ⬜ | |
| 3 | Inter-VLAN routing | PC1 | `ping 172.16.2.130` | Replies from SRV-01 | ⬜ | |
| 4 | Internal DNS + web | PC1 | Browser: `http://intranet.northbridge.local` | Intranet page | ⬜ | |
| 5 | Internet through NAT | PC1 | `ping 198.51.100.10`, then `show ip nat translations` on R-HQ | Replies; translation to 203.0.113.2 | ⬜ | |
| 6 | Internet by name | PC1 | Browser: `http://internet.test` | Internet page | ⬜ | |
| 7 | Guest gets an address | Guest laptop | `ipconfig` | 172.16.2.11 or higher, gateway 172.16.2.1 | ⬜ | |
| 8 | Guest internet access | Guest laptop | Browser: `http://internet.test` | Page loads | ⬜ | |
| 9 | Guests isolated *(should fail)* | Guest laptop | `ping 172.16.2.130` | No replies; hits on the GUEST-IN deny line | ⬜ | |
| 10 | SSH from management | ADMIN-PC | `ssh -l netadmin 172.16.2.162` | Banner, then SW-FL1 prompt | ⬜ | |
| 11 | SSH from staff *(should fail)* | PC1 | `ssh -l netadmin 172.16.2.162` | Connection refused | ⬜ | |
| 12 | Telnet *(should fail)* | ADMIN-PC | `telnet 172.16.2.162` | Connection refused | ⬜ | |
| 13 | BPDU guard | Lab action | Plug a spare switch into SW-FL1 Fa0/5 | Port err-disabled | ⬜ | |
| 14 | Config survives reboot | SW-CORE | `reload`, then repeat test 3 | Still works | ⬜ | |

## Useful verification commands

| Command | Device | Shows |
|---|---|---|
| `show ip interface brief` | all | Interfaces, IPs, up/down |
| `show vlan brief` | switches | VLANs and their access ports |
| `show interfaces trunk` | switches | Trunks, native VLAN, allowed VLANs |
| `show port-security` | access switches | Limits, learned MACs, violations |
| `show ip route` | SW-CORE, R-HQ | Routing table |
| `show ip dhcp binding` | SW-CORE | Addresses handed out |
| `show access-lists` | SW-CORE | ACL lines and match counters |
| `show ip nat translations` | R-HQ | Active NAT entries |
