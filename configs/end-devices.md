# End devices, servers and Wi-Fi

These are configured by clicking in Packet Tracer, not with commands.

| Device | Where to click | Settings |
|---|---|---|
| **SRV-01** | Desktop → IP Configuration | Static · IP 172.16.2.130 · Mask 255.255.255.224 · Gateway 172.16.2.129 · DNS 172.16.2.130 |
| SRV-01 | Services → DNS | On · A record `intranet.northbridge.local` → 172.16.2.130 · A record `internet.test` → 198.51.100.10 |
| SRV-01 | Services → HTTP | On · edit `index.html` to show "Northbridge Intranet" |
| SRV-01 | Services → DHCP | Off (DHCP runs on SW-CORE) |
| **Internet server** | Desktop → IP Configuration | Static · IP 198.51.100.10 · Mask 255.255.255.0 · Gateway 198.51.100.1 · DNS 198.51.100.10 |
| Internet server | Services → DNS | On · A record `internet.test` → 198.51.100.10 |
| Internet server | Services → HTTP | On |
| **ADMIN-PC** | Desktop → IP Configuration | Static · IP 172.16.2.170 · Mask 255.255.255.240 · Gateway 172.16.2.161 · DNS 172.16.2.130 |
| **PC1 – PC4** | Desktop → IP Configuration | DHCP |
| **AP-GUEST** | Config → Port 1 | SSID `NB-Guest` · WPA2-PSK · Passphrase `Guest#2026` · Encryption AES |
| **Guest laptop** | Physical | Power off → drag out the wired module → drag in the wireless module (WPC300N) → power on |
| Guest laptop | Config → Wireless0 | SSID `NB-Guest` · WPA2-PSK · Key `Guest#2026` |
| Guest laptop | Desktop → IP Configuration | DHCP |
