# Ticket 5 – One staff PC lost its connection after a hardware swap

| Field | Detail |
|---|---|
| Fault introduced (lab) | PC1: Config tab → change MAC address to 0000.1111.2222 |

## Symptom
One staff PC lost its connection after a hardware swap.

## Investigation
The port is up but the PC cannot communicate – a sign the switch is dropping its frames.

- `show port-security interface fa0/1` → violation count rising, action Restrict
- `show port-security address` → learned sticky MACs do not include the new one

Evidence: <!-- add a screenshot from screenshots/ here -->

## Root cause
Port security had already learned the maximum of 2 sticky MAC addresses; the replacement PC's MAC was treated as a violation and dropped.

## Fix
```
clear port-security sticky interface fa0/1
```
Then generate traffic from the PC so its MAC is learned.

## Verification
PC1 pings its gateway again; violation counter stops increasing.

## Prevention
Agree a hardware-swap procedure with the helpdesk: clear the sticky entry when a device is replaced.
