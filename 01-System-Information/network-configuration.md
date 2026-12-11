# Network Configuration

Audit snapshot captured on Kali Linux (`ip -br a`, `ip r`, `resolvectl status`):

| Interface | Observed State / Role | Addressing / Details |
| :--- | :--- | :--- |
| `lo` | Loopback (`UNKNOWN`) | `127.0.0.1/8`, `::1/128` |
| `wlan0` | Wireless (`UP`) | IPv4 `<HOST-LAN-IP>/24` (audit `192.168.1.6/24`), global & link-local IPv6; default route via `<LAN-GW-IP>` (audit `192.168.1.1`, metric `600`) |
| `eth0` | Wired Ethernet (`DOWN`) | No active link/IP during audit |
| `vmnet1` | VMware Host-Only (`UNKNOWN`) | `192.168.219.1/24`, link-local IPv6 |
| `vmnet8` | VMware NAT (`UNKNOWN`) | `172.16.119.1/24`, link-local IPv6 |
| `docker0` | Docker Bridge (`DOWN` / `linkdown`) | `172.17.0.1/16` |

## DNS & Name Resolution
`systemd-resolved` runs in stub mode (`resolv.conf mode: stub`) with `+LLMNR`, `-mDNS`, `-DNSOverTLS`, and `DNSSEC=no/unsupported` globally. `wlan0` uses DNS servers `1.1.1.1`, `8.8.8.8`, and a link-local IPv6 resolver with LLMNR enabled across `wlan0`, `vmnet1`, and `vmnet8`.

