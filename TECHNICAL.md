# How the recovery works

The affected BCM6755 board panicked during startup of the external 2.5 GbE PHY. In the RTAX95Q_2 table in boardparms_47622.c the root map changes from 0x3 to 0x1 and the SerDes and external PHY entries are omitted. The RGMII path to the BCM53134 and its external map 0x07 remain active.

| Socket | Switch unit / port | Broadcom logical port | Linux | Status label |
|---|---|---|---|---|
| Failed WAN | 0 / 1 | 1 | absent | removed |
| LAN1 | 1 / 0 | 8 | eth0 | W0 |
| Reserved | — | — | eth1 | hidden |
| LAN2 | 1 / 1 | 9 | eth2 | L2 |
| LAN3 | 1 / 2 | 10 | eth3 | L3 |

The impl7 driver registers a no-carrier eth1 with IFF_DONT_BRIDGE before switch registration. Explicit interface names in bp_parsing.c keep the native PHY, carrier, ethtool and SIOCSWANPORT path on LAN1. The marker /sys/class/net/eth1/xt8_reserved scopes user-space changes. Radios remain eth4, eth5 and eth6. The HND status routine reads ethN by interface index, so W0 uses index 0 even though LAN1 has logical switch port 8.

## AiMesh

The wired candidate is eth0. The LAN list uses eth2 and eth3. On v5.1 the tested wired node synchronized, served Wi-Fi clients and appeared in ASUS Router. One client run recorded 330 Mbit/s down and 516 Mbit/s up. These are observations from one setup.

During wireless failures, WPA completed before a local disconnect. The closed ASUS backhaul controller and wireless connection manager exchange action and band state. A local disconnect alone cannot establish which component chose it. DHCP deconfiguration can restore the default management address.

V6 checks the STA list after successful DPSTA setup in start_lan and start_lan_wl. On the marked node in DPSTA mode, with eth0 carrier explicitly zero and the original three-radio list still present, it selects dpsta. It leaves the selection alone when the carrier read fails. This tests a timing hypothesis. A later cable removal alone does not invoke this check.

To reproduce, capture the console privately from boot. Compare wired startup, cable removal, cable return and fresh wireless onboarding. Check for the xt8-v6 DPSTA correction message in syslog and compare WPA state, active path, lease and cfg_client PID around the first disruption. A missing correction message can mean the STA list was already correct.

## Source provenance

Both builds descend from GNUton tag 3004.388.11_1-gnuton1. Use the exact [v5.1 source](https://github.com/A-Kucherenko/XT8-NoWAN/tree/4cd237f3f46506489871c2234ac0cf5040e0b2a6) or [v6.0 source](https://github.com/A-Kucherenko/XT8-NoWAN/tree/6d95c8485172f699e47d3f4a02b4525366e60488). The default branch contains earlier firmware code. See .github/workflows/github-actions.yml at each revision for the build container and make rt-ax95q target under release/src-rt-5.02axhnd.675x.
