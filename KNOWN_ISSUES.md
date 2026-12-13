# Known issues and test limits

- Only XT8 V1 / RTAX95Q_2 is targeted. XT8 V2 is unsupported. Other faults can produce similar boot failures.
- The 2.5 GbE jack stays disabled. LAN1 is the 1 GbE uplink. Two wired LAN sockets remain. Dual WAN and IPTV port reassignment have not been validated.
- v5.1 has short-duration wired AiMesh evidence from one affected node. Client Wi-Fi service over Ethernet does not establish wireless backhaul reliability. Long-term stability, failover in both directions and v6 hardware behavior remain unverified.
- Wireless onboarding can reach WPA completion and obtain a lease before a local disconnect. Repeated cfgsync and DHCP events or a red LED can follow. The initiating policy remains unresolved.
- Console and RAM traces may expose addresses, BSSIDs and interface details. RAM logs disappear at reboot. The two-second sampling interval can miss short events. A first-event marker can represent a normal transition. CPU overhead on the XT8 has not been measured.
- For public reports, share the release, board revision, cable layout, relative event times and state transitions. Remove MACs, BSSIDs, SSIDs, IPs, hostnames, serial numbers, account data, passwords, tokens and pairing keys. Never post a raw NVRAM dump, configuration backup or complete UART capture.
