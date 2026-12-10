# Ticket 2 – Intranet works, internet does not

| Field | Detail |
|---|---|
| Fault introduced (lab) | R-HQ: `interface g0/1` → `no ip nat inside` |

## Symptom
Intranet works, internet does not.

## Investigation
Internal traffic never passes through NAT, so only internet traffic is affected.

- `ping 198.51.100.10` from PC1 fails; `ping 172.16.2.130` works
- `show ip nat translations` on R-HQ → empty
- `show ip nat statistics` → G0/1 not listed as inside

Evidence: <!-- add a screenshot from screenshots/ here -->

## Root cause
G0/1 was no longer marked as a NAT inside interface, so private addresses were sent to the ISP untranslated and replies could not come back.

## Fix
```
interface g0/1
 ip nat inside
```

## Verification
Test 5 passes and translations to 203.0.113.2 appear.

## Prevention
Keep NAT inside/outside in the interface description and verify with `show ip nat statistics`.
