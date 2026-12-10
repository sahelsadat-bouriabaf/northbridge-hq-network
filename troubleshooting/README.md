# Troubleshooting incident reports

Each fault was introduced on a copy of the working network (`northbridge-hq.pkt`) and solved using show commands only.

| # | Report | Symptom |
|---|---|---|
| 1 | [01-trunk-missing-vlan](01-trunk-missing-vlan.md) | Floor 2 staff get 169.254.x.x addresses |
| 2 | [02-nat-inside-missing](02-nat-inside-missing.md) | Intranet works, internet does not |
| 3 | [03-guest-acl-removed](03-guest-acl-removed.md) | Guests can open the intranet page (security incident) |
| 4 | [04-ssh-refused](04-ssh-refused.md) | IT can ping SW-FL1 but cannot SSH to it |
| 5 | [05-port-security-violation](05-port-security-violation.md) | One staff PC lost its connection after a hardware swap |
| 6 | [06-wrong-dns-server](06-wrong-dns-server.md) | Websites work by IP address but not by name |
