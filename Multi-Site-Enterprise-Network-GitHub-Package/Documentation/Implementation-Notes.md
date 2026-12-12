# Implementation Notes

## Key implementation elements

1. **VLAN segmentation:** VLAN 10 is used for data and VLAN 20 for voice at each site.
2. **Router-on-a-stick:** FastEthernet0/0 subinterfaces use 802.1Q encapsulation for the local VLAN gateways.
3. **DHCP:** Each router allocates addresses to its local data and voice clients.
4. **WAN:** The routers use a serial point-to-point link on `10.1.1.0/30`.
5. **Static routing:** Each router has routes to the remote site's data and voice subnets.
6. **VoIP:** Local telephony services, ephone-dn extensions, and VoIP dial peers are configured.
7. **QoS:** An outbound policy-map is configured on the Sydney serial interface.

## Important accuracy notes

- The Sydney router configuration includes DHCP Option 150 for `192.168.20.1`; the Melbourne configuration includes Option 150 for `192.168.40.1`.
- The supplied Sydney QoS ACL classifies UDP ports 16384–32767 as voice payload and UDP port 5060 as signaling. The latter is a SIP port match; the phones' telephony service is shown using SCCP. QoS effectiveness for the actual phone signaling was not verified.
- The supplied Melbourne router configuration does not show a QoS policy.
- The supplied switch configuration for Melbourne shows FastEthernet0/1 as a trunk and FastEthernet0/2 as an access port in VLAN 10 with voice VLAN 20.
- The available Sydney switch output confirms VLANs 10 and 20 and a trunk on FastEthernet0/1, but a complete Sydney switch running configuration was not supplied.
- Internet access and two-way call audio are not claimed.

## Screenshots to add later

Place project screenshots in `Resources/screenshots/`. Suggested filenames:

- `Network-Topology.png`
- `Sydney-Router-Interfaces.png`
- `Melbourne-Router-Interfaces.png`
- `VLAN-Configuration.png`
- `DHCP-Leases.png`
- `PC-to-PC-Ping.png`
- `IP-Phone-Registration.png`
- `VoIP-Call-Setup.png`

Only add screenshots that genuinely show the stated result.
