# Multi-Site Enterprise Network with VoIP
### Cisco Packet Tracer Project — Sydney & Melbourne

## Project Overview
This project demonstrates a simulated multi-site enterprise network connecting two office locations: Sydney and Melbourne. It was designed and configured independently as an individual project using Cisco Packet Tracer.

The network provides communication between the two office LANs while separating voice and data traffic into dedicated VLANs. The implementation includes router-on-a-stick, DHCP, static routing, Cisco IP telephony, and a WAN QoS policy.

## Objectives
- Connect two geographically separated office LANs through a point-to-point WAN link.
- Enable PC-to-PC communication between the offices.
- Separate data and voice traffic using VLANs.
- Allocate IPv4 addresses dynamically using DHCP.
- Configure static routes between the remote networks.
- Register Cisco IP Phones and configure inter-site call routing.
- Configure a QoS policy for selected voice traffic on the Sydney WAN interface.

## Topology and Devices
Each office contains a Cisco 2811 router, Cisco 2960-24TT switch, Cisco 7960 IP Phone, and an end-user PC. The routers are connected through a serial WAN link.

## Addressing Plan

| Site | Segment | VLAN | Network | Gateway |
|---|---|---:|---|---|
| Sydney | Data | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Sydney | Voice | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Melbourne | Data | 10 | 192.168.30.0/24 | 192.168.30.1 |
| Melbourne | Voice | 20 | 192.168.40.0/24 | 192.168.40.1 |

### WAN addressing

| Device | Interface | Address |
|---|---|---|
| Sydney router | Serial0/3/0 | 10.1.1.1/30 |
| Melbourne router | Serial0/3/0 | 10.1.1.2/30 |

### Verified endpoint leases

| Endpoint | Address | Default gateway |
|---|---|---|
| Sydney PC | 192.168.10.2 | 192.168.10.1 |
| Sydney IP Phone | 192.168.20.2 | 192.168.20.1 |
| Melbourne PC | 192.168.30.2 | 192.168.30.1 |
| Melbourne IP Phone | 192.168.40.2 | 192.168.40.1 |

## Network Design
### VLANs and router-on-a-stick
Each switch uses VLAN 10 for data and VLAN 20 for voice. The router's FastEthernet0/0 interface is divided into 802.1Q subinterfaces to provide the default gateways for both local VLANs.

### DHCP
Each router provides DHCP pools for its local data and voice subnets. DHCP Option 150 is configured in the voice pool to identify the local telephony service address.

### Inter-site routing
Static routes on each router direct traffic for the remote data and voice subnets to the other router over the serial WAN link.

### VoIP
The Cisco 7960 phones register with their local router-based telephony service. Extensions are configured as 1001 (Sydney) and 2001 (Melbourne). VoIP dial peers direct calls for the remote extension range to the remote router.

### QoS
The Sydney router has an outbound WAN policy-map that classifies selected voice payload and signaling traffic and applies priority/bandwidth treatment. The supplied configuration matches RTP-range UDP traffic for the payload class and UDP port 5060 for the signaling class. The policy is documented as configured; its effectiveness and matching to the phones' SCCP signaling were not independently validated.

## Verification Results

| Check | Result |
|---|---|
| DHCP lease allocation at both sites | Verified |
| Sydney PC to Melbourne PC ping | Successful |
| Melbourne PC to Sydney PC ping | Successful |
| Sydney IP Phone registration | Registered |
| Melbourne IP Phone registration | Registered |
| Sydney-to-Melbourne call setup | Destination phone rings |
| Two-way audio | Not tested / outside project test scope |
| Internet connectivity | Not included in project scope |

## Scope and Limitations
This is a Packet Tracer simulation focused on private inter-office communication. Internet/ISP connectivity is not included. The VoIP test confirms call setup reaching the destination phone and ringing; successful two-way audio was not tested and is not claimed.

The QoS policy is present in the Sydney router configuration. A corresponding policy was not present in the supplied Melbourne router configuration.

## Repository Structure
```text
.
├── README.md
├── Documentation/
│   ├── Network-Overview.md
│   ├── IP-Addressing-Table.md
│   ├── Verification-and-Testing.md
│   └── Implementation-Notes.md
├── Configurations/
│   ├── Router-Sydney.txt
│   ├── Router-Melbourne.txt
│   ├── Switch-Melbourne.txt
│   └── Switch-Sydney-Available-Excerpt.txt
├── Packet-Tracer/
│   └── VoIP-Assign.pkt
└── Resources/
    └── screenshots/
```

## How to Open
1. Install Cisco Packet Tracer.
2. Open `Packet-Tracer/VoIP-Assign.pkt`.
3. Inspect the routers, switches, PCs, and IP Phones.
4. Use the configuration and verification documents as a reference.

## Author
Individually designed and configured by the project author.

## Disclaimer
This project is an educational network simulation. Device models, command behavior, and results are based on the Cisco Packet Tracer environment.
