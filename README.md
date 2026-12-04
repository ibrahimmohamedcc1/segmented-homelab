# Network+ Homelab

A small segmented network built in VirtualBox on a Windows 11 laptop, as hands-on practice for future projects

topics: DHCP, DNS, routing, NAT, and firewall policy.

## Topology

```
                 Internet
                    |
             [NAT - enp0s3]
                    |
            +---------------+
            |    Router     |   Ubuntu Server 26.04.1 LTS
            |  dnsmasq      |   DHCP + DNS for both networks
            |  nftables     |   default-deny firewall + NAT
            +---------------+
          enp0s8 |     | enp0s9
   clients       |     |        servers
   10.10.30.0/24 |     |        10.10.20.0/24
                 |     |
        +--------+     +--------+
        |                       |
   [Client VM]             [Server VM]
   Ubuntu Server           Ubuntu Server
   DHCP 10.10.30.100-200   DHCP 10.10.20.100-200
```

| Network | Subnet | Router address | DHCP range |
|---|---|---|---|
| clients | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.100–10.10.30.200 |
| servers | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.100–10.10.20.200 |

## Firewall policy

| From | To | Allowed |
|---|---|---|
| clients | internet | all |
| clients | servers | TCP 80, 443 only |
| servers | internet | TCP 53, 80, 443 and UDP 53 only |
| servers | clients | blocked |
| clients and servers | router | DHCP, DNS, ICMP |
| Windows host | router | SSH (forwarded from host port 2222) |

## Repository layout

- `router/` configuration files for the router VM
- `client/` network configuration for the client VM
- `tests/` the eight tests and their results

## Tests

See [tests/results.md](tests/results.md).
