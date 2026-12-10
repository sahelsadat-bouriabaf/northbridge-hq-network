# Ticket 3 – Guests can open the intranet page (security incident)

| Field | Detail |
|---|---|
| Fault introduced (lab) | SW-CORE: `interface vlan 30` → `no ip access-group GUEST-IN in` |

## Symptom
Guests can open the intranet page (security incident).

## Investigation
This is a policy breach rather than an outage: something now works that should not.

- Guest laptop can ping 172.16.2.130
- `show ip interface vlan 30` → inbound access list is not set
- `show access-lists` → GUEST-IN counters no longer increase

Evidence: <!-- add a screenshot from screenshots/ here -->

## Root cause
The guest-isolation ACL was detached from the VLAN 30 SVI, so guest traffic was routed to company networks.

## Fix
```
interface vlan 30
 ip access-group GUEST-IN in
```

## Verification
Test 9 fails as expected again; deny counter increases.

## Prevention
Include ACL placement in the post-change test plan; security tests must be re-run after every change.
