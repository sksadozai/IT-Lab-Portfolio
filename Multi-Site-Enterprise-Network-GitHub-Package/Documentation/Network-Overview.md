# Network Overview

## Architecture
Two office LANs are interconnected through a serial point-to-point WAN link.

- Sydney router WAN address: `10.1.1.1/30`
- Melbourne router WAN address: `10.1.1.2/30`
- WAN subnet: `10.1.1.0/30`

Each office uses separate /24 IPv4 subnets for data and voice. VLAN 10 carries data traffic and VLAN 20 carries voice traffic.

## Logical Segmentation

| Office | VLAN | Name | Subnet | Gateway |
|---|---:|---|---|---|
| Sydney | 10 | DATA | 192.168.10.0/24 | 192.168.10.1 |
| Sydney | 20 | VOICE | 192.168.20.0/24 | 192.168.20.1 |
| Melbourne | 10 | DATA | 192.168.30.0/24 | 192.168.30.1 |
| Melbourne | 20 | VOICE | 192.168.40.0/24 | 192.168.40.1 |

## Routing
Both routers use static routes for the remote office's data and voice subnets. The WAN serial interfaces are in the same /30 point-to-point subnet.

## Voice
Each router runs a local telephony service. Sydney uses extension `1001`; Melbourne uses extension `2001`. Dial peers route the remote extension range through the WAN next-hop address.

## Design boundary
No ISP, public Internet, NAT, or Internet access is part of this project.
