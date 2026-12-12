# IP Addressing Table

## LAN addressing

| Site | VLAN | VLAN name | Network | Mask | Default gateway |
|---|---:|---|---|---|---|
| Sydney | 10 | DATA | 192.168.10.0 | 255.255.255.0 | 192.168.10.1 |
| Sydney | 20 | VOICE | 192.168.20.0 | 255.255.255.0 | 192.168.20.1 |
| Melbourne | 10 | DATA | 192.168.30.0 | 255.255.255.0 | 192.168.30.1 |
| Melbourne | 20 | VOICE | 192.168.40.0 | 255.255.255.0 | 192.168.40.1 |

## WAN addressing

| Router | Interface | IP address | Mask |
|---|---|---|---|
| Sydney | Serial0/3/0 | 10.1.1.1 | 255.255.255.252 |
| Melbourne | Serial0/3/0 | 10.1.1.2 | 255.255.255.252 |

## DHCP-observed endpoints

| Site | Endpoint | IP address | Gateway |
|---|---|---|---|
| Sydney | PC | 192.168.10.2 | 192.168.10.1 |
| Sydney | IP Phone | 192.168.20.2 | 192.168.20.1 |
| Melbourne | PC | 192.168.30.2 | 192.168.30.1 |
| Melbourne | IP Phone | 192.168.40.2 | 192.168.40.1 |

All four endpoint addresses were observed in DHCP bindings or PC `ipconfig` output.
