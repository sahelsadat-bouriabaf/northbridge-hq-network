# Ticket 1 – Floor 2 staff get 169.254.x.x addresses

| Field | Detail |
|---|---|
| Fault introduced (lab) | SW-CORE: `interface fa0/2` → `switchport trunk allowed vlan 99,999` |

## Symptom
Floor 2 staff get 169.254.x.x addresses.

## Investigation
A 169.254 address means no DHCP reply. Floor 1 still works, so the DHCP server is fine and the fault is between Floor 2 and the core.

- `ipconfig` on PC3 → 169.254.x.x (APIPA)
- `show interfaces trunk` on SW-CORE → Fa0/2 allows only 99,999

Evidence: <!-- add a screenshot from screenshots/ here -->

## Root cause
VLAN 10 was removed from the allowed list on the trunk to SW-FL2, so staff frames from Floor 2 never reached the core or the DHCP server.

## Fix
```
interface fa0/2
 switchport trunk allowed vlan add 10
```
Then renew the address on the PCs.

## Verification
PC3 receives a 172.16.0.x address and passes tests 1–3.

## Prevention
Use `allowed vlan add` / `remove` instead of retyping the whole list; check `show interfaces trunk` after every trunk change.
