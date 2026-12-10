# Ticket 6 – Websites work by IP address but not by name

| Field | Detail |
|---|---|
| Fault introduced (lab) | SW-CORE: `ip dhcp pool STAFF` → `dns-server 172.16.2.131`; renew a PC |

## Symptom
Websites work by IP address but not by name.

## Investigation
Reaching an IP but not a name points directly at DNS.

- `ping 198.51.100.10` works; browser to `internet.test` fails
- `ipconfig /all` on PC → DNS server 172.16.2.131 (not a DNS server)

Evidence: <!-- add a screenshot from screenshots/ here -->

## Root cause
The DHCP pool handed out the wrong DNS server address.

## Fix
```
ip dhcp pool STAFF
 dns-server 172.16.2.130
```
Then renew the address on the PCs.

## Verification
Tests 4 and 6 pass.

## Prevention
Double-check DHCP options against the addressing plan; test name resolution after DHCP changes.
