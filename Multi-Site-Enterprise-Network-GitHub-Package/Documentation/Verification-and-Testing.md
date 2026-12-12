# Verification and Testing

The following results were reported from the Cisco Packet Tracer simulation.

| Test | Procedure / evidence | Result |
|---|---|---|
| Sydney DHCP | `show ip dhcp binding`; PC `ipconfig` | Successful |
| Melbourne DHCP | `show ip dhcp binding`; PC `ipconfig` | Successful |
| Sydney-to-Melbourne data | Ping `192.168.30.2` from Sydney PC | Successful |
| Melbourne-to-Sydney data | Ping `192.168.10.2` from Melbourne PC | Successful |
| Sydney phone registration | `show ephone` | Registered |
| Melbourne phone registration | `show ephone` | Registered |
| VoIP call setup | Dial extension 2001 from 1001 | Destination phone rings |
| Two-way voice audio | Not tested | Not claimed |

## Useful verification commands

### Routers
```cisco
show ip interface brief
show ip route
show ip dhcp binding
show ip dhcp pool
show ephone
show running-config
```

### Switches
```cisco
show vlan brief
show interfaces trunk
show interfaces status
show running-config
```

### PCs
```cmd
ipconfig
ping 192.168.30.2
ping 192.168.10.2
```

## Notes
- PC-to-PC connectivity was successful in both directions.
- Both IP Phones registered with their local telephony services.
- The call test confirmed destination ringing, not answered-call audio.
- Internet connectivity was not part of the project.
