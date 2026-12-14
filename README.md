# Small Office Network

A Cisco Packet Tracer project that demonstrates a segmented small-office network. Staff devices can reach an internal webpage, while guest devices are restricted from the staff and server networks.

## Topology

![Small office network topology](screenshots/01-topology.png)

## What I built

- Separate staff, guest, and server VLANs
- Router-on-a-stick inter-VLAN routing
- DHCP for staff and guest devices
- WPA2-PSK guest Wi-Fi
- An internal HTTP webpage and DNS record
- An extended ACL that blocks guest access to staff and server networks

## Network plan

| VLAN | Purpose | Subnet | Default gateway |
|---|---|---|---|
| 10 | Staff | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Guest | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Servers | `192.168.30.0/24` | `192.168.30.1` |

`Office-Server` uses the static address `192.168.30.10`. Staff and guest clients receive addresses through DHCP.

## Validation

- Confirmed the router’s VLAN subinterfaces were up.
- Confirmed staff and guest clients received DHCP addresses in the correct subnets.
- Confirmed staff could open `http://intranet.office.local`.
- Confirmed guest devices could reach their gateway.
- Confirmed guest traffic to the staff and server networks was blocked.
- Confirmed staff could still reach the internal webpage after applying the guest restrictions.

## Screenshots

- [Full topology](screenshots/01-topology.png)
- [VLAN assignments](screenshots/02-vlans.png)
- [Router gateways](screenshots/03-router-gateways.png)
- [Guest isolation test](screenshots/04-guest-isolation.png)
- [Staff intranet test](screenshots/05-staff-intranet.png)

## Files

- `small-office-network.pkt` — Packet Tracer simulation
- `screenshots/` — topology and test evidence

## Scope

This project demonstrates a segmented office LAN and internal services. It does not include or test an Internet/WAN connection.
