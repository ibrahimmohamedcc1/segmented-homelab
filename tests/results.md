# Test results

| # | Test | Run on | Command | Expected | Result |
|---|---|---|---|---|---|
| 1 | Client gets a DHCP address | client | `ip -br a` | 10.10.30.100–200 | Pass (10.10.30.131) |
| 2 | Server gets a DHCP address | server | `ip -br a` | 10.10.20.100–200 | Pass (10.10.20.114) |
| 3 | Clients reach the internet | client | `curl -I https://example.com` | HTTP response | Pass (HTTP/2 200) |
| 4 | Servers reach the internet over HTTPS | server | `curl -I https://example.com` | HTTP response | Pass (HTTP/2 200) |
| 5 | Servers are blocked from pinging the internet | server | `ping -c 3 8.8.8.8` | 100% loss | Pass (100% loss) |
| 6 | Clients reach the server's web port | client | `curl http://10.10.20.114` | Directory listing | Pass (directory listing returned) |
| 7 | Clients are blocked from the server's SSH | client | `timeout 3 bash -c '</dev/tcp/10.10.20.114/22' && echo open \|\| echo blocked` | blocked | Pass (blocked) |
| 8 | Servers are blocked from reaching clients | server | `ping -c 3 10.10.30.131` | 100% loss | Pass (100% loss) |

All eight tests passed.
