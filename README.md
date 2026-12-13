# ASUS ZenWiFi XT8 V1 — Failed WAN PHY Recovery Firmware

[Українською](README_UK.md) · [Installation and recovery](INSTALL.md) · [Known issues](KNOWN_ISSUES.md)

XT8-NoWAN restores routing on a ZenWiFi XT8 V1 that panics while initializing its failed 2.5 GbE WAN PHY. It skips that hardware at boot and uses **LAN1 as the 1 GbE WAN or wired AiMesh uplink**. No board repair is required for this workaround.

> **Only for XT8 V1 with Board ID `RTAX95Q_2`.** XT8 V2 is unsupported. Other revisions are untested. The original WAN socket stays unavailable. This independent project is unofficial and is not endorsed by ASUS or GNUton.

## Choose a build

| Build | Intended use | Evidence |
|---|---|---|
| **v5.1** | Baseline for routing and Ethernet Backhaul | Tested on the affected unit with DHCP, NAT, internet access, wired AiMesh sync and Wi-Fi clients |
| **v6.0 — Ethernet Backhaul Recovery Edition** | Pre-release for diagnosing wireless uplink selection | Built and inspected. Hardware validation pending |

Binary releases are pending licensing review. [Source revisions](TECHNICAL.md#source-provenance) · [Image SHA-256 checksums](SHA256SUMS.txt)

**Wireless AiMesh Backhaul remains unconfirmed.** Client Wi-Fi works with a wired uplink on v5.1. Long-term stability is still under evaluation. Choose v5.1 for the tested wired setup.

## Connect the cables

| Socket | Function after recovery |
|---|---|
| WAN 2.5G | Disabled. Leave empty |
| LAN1 | WAN or Ethernet Backhaul, up to 1 Gbit/s |
| LAN2 and LAN3 | Wired LAN and local management |

The firmware keeps all three Wi-Fi radios, restores WAN link reporting and retains the firmware update interface. A stock update can bring back the boot panic. Read the [recovery procedure](INSTALL.md) before updating.

[Technical notes](TECHNICAL.md) · [Development history](CHANGELOG.md) · [Upstream README](README.upstream.md)

## Credits and licensing

Recovery modifications by A-Kucherenko. Based on [GNUton’s Asuswrt-Merlin](https://github.com/gnuton/asuswrt-merlin.ng), [Asuswrt-Merlin](https://github.com/RMerl/asuswrt-merlin.ng) and ASUS source releases. Original authors retain their rights. See [LICENSE](LICENSE), [proprietary component restrictions](README.proprietary) and individual source notices. Proprietary components are restricted to original ASUSTeK hardware.
