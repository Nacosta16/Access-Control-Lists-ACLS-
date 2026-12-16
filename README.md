# ACL Configuration and Traffic Filtering Lab

## Objective

Configure and implement Standard and Extended Access Control Lists (ACLs) on Cisco IOS routers to control network traffic based on source IP addresses, destination IP addresses, and protocols.

The lab demonstrates how ACLs enforce network security policies and how access restrictions can be verified and troubleshot.

## [Video Demonstration](https://youtu.be/8f45bKfquMw)
## Network Topology
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/e0839da3-02d2-4d49-8cbc-f101f8250781" />

### Network Segments

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| R1 LAN Interface | 192.168.10.1 | 255.255.255.0 | N/A |
| R1 WAN Interface | 10.0.0.1 | 255.255.255.252 | N/A |
| R2 WAN Interface | 10.0.0.2 | 255.255.255.252 | N/A |
| R2 LAN Interface | 192.168.20.1 | 255.255.255.0 | N/A |
| PC1 - SALES | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 - HR | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| PC3 - SERVER | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

## Network Requirements
- For the standard ACL, filtering HR's source address to restrict access to the server is best demonstrated closer to the destination, such as R2's LAN interface outbound.
- For the extended ACL, filtering HTTP traffic from SALES to the server should occur on R1's WAN interface inbound.- Apply ACLs to the appropriate router interfaces.
- Verify permitted and denied traffic.
- Troubleshoot ACL behavior and confirm expected results.

## Configuration Commands

### Standard ACL

```cisco
access-list
deny
permit
ip access-group
```

### Extended ACL

```cisco
access-list
permit
deny
tcp
ip
host
eq
ip access-group
```

### Verification

```cisco
show access-lists
show ip interface
show running-config
show ip route
```

### Connectivity Testing

```cisco
ping
traceroute
```

## Verification

- Verify permitted traffic reaches the destination.
- Confirm denied traffic is blocked.
- Test connectivity between different network segments.
- Review ACL hit counters to confirm matching entries.
- Confirm routing is functional before testing ACL restrictions.

## Skills Demonstrated

- Standard and Extended ACL configuration
- Traffic filtering and access control
- Cisco IOS interface configuration
- Network troubleshooting
- ACL verification and analysis
- Security policy implementation
- Static routing

