# Ticket 4 – IT can ping SW-FL1 but cannot SSH to it

| Field | Detail |
|---|---|
| Fault introduced (lab) | SW-FL1: `line vty 0 15` → `transport input telnet` |

## Symptom
IT can ping SW-FL1 but cannot SSH to it.

## Investigation
Ping works, so cabling, addressing and routing are fine. The fault is in the management plane.

- `ssh -l netadmin 172.16.2.162` from ADMIN-PC → connection refused
- `show running-config | section line vty` → `transport input telnet`

Evidence: <!-- add a screenshot from screenshots/ here -->

## Root cause
The VTY lines accepted Telnet only, so SSH connections were refused.

## Fix
```
line vty 0 15
 transport input ssh
```

## Verification
Test 10 passes; test 12 (Telnet) is refused again.

## Prevention
Use a standard management template on every device and compare configs after changes.
