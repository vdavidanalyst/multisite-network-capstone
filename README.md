# Multi-Site Enterprise Network — Cisco Packet Tracer Capstone

End-to-end design and implementation of a 3-site enterprise network built in Cisco Packet Tracer, covering dynamic routing, VLAN segmentation, centralized DHCP with relay, WPA2-Enterprise wireless with RADIUS authentication, port security, and remote management access.

## Topology

- **Site A** — Router-on-a-stick with two access switches (Layer 2 loop resolved via redundant-link shutdown), two data VLANs (VLAN 10, VLAN 20) plus a management VLAN
- **Site B** — Central hub site hosting DHCP (Cisco IOS DHCP service), DNS, Web, and RADIUS/AAA services
- **Site C** — Wired LAN plus a WPA2-Enterprise wireless network authenticating against Site B's RADIUS server

All three sites are interconnected via point-to-point WAN links and run OSPF for dynamic routing.

## Addressing

VLSM-subnetted from a single `/24` assignment (`10.1.1.0/24`), broken into right-sized blocks per site and per VLAN. Full breakdown, including every device's static/DHCP assignment and OSPF network statements, is in [`Subnet_Worksheet_Final.docx`](./Subnet_Worksheet_Final.docx).

## Key features implemented

- **Dynamic routing** — OSPF area 0 across all three sites, full route visibility confirmed via `show ip route` on every router
- **Centralized DHCP** — hosted on the Site B router, with `ip helper-address` relay configured on Site A and Site C routers so remote-site clients can reach it
- **VLAN segmentation with enforced isolation** — VLAN 10 and VLAN 20 at Site A are isolated from each other using extended ACLs applied on the router's sub-interfaces (router-on-a-stick alone does not isolate VLANs by default)
- **Port security** — max 1 MAC, sticky learning, violation mode shutdown; verified with a live violation test
- **WPA2-Enterprise wireless** — RADIUS-backed authentication (Server0 AAA service), independent NAT/DHCP handled by the wireless router for its own WLAN segment
- **DNS** — A records for the web server and a management device, used to demonstrate name-based access (web browsing and Telnet)
- **Telnet** — remote CLI access to the Site B router, tested from a PC on a different subnet using its DNS name rather than its IP

## Files

| File | Description |
|---|---|
| `Capstone_Project.pkt` | Final Packet Tracer network file |
| `Subnet_Worksheet_Final.docx` | Full subnet allocation, device assignments, and OSPF/DHCP design notes |
| `Project11_Capstone_Screenshots.docx` | Screenshot evidence for all 10 implementation checkpoints (routing table, DHCP relay, VLAN isolation, port security, wireless auth, Telnet, etc.) |

## Notable troubleshooting

A few non-obvious issues came up during the build that are worth documenting for anyone referencing this repo:

- **VLAN isolation isn't automatic.** Router-on-a-stick routes freely between all its own sub-interfaces by default — VLAN 10 and VLAN 20 could ping each other until extended ACLs were added to explicitly deny inter-VLAN traffic while permitting everything else.
- **Packet Tracer's Wireless Router GUI has a save-validation quirk** when the WAN and LAN sides sit on differently-sized subnets in the same `/24` (a `/26` and a `/27` here), even though the ranges don't actually overlap. Saving the LAN IP and DHCP scope as two separate operations, rather than one combined save, resolved it.
- **Port security only evaluates on incoming traffic, not link-up.** A device swapped onto a secured port won't trigger a violation until it actually transmits a frame.

## Author

Victor David Sarkibaka — [@vdavidanalyst](https://github.com/vdavidanalyst) · [@vdanalyst1](https://x.com/vdanalyst1)
