![XT8-NoWAN — Kernel Panic recovery for ASUS ZenWiFi XT8 V1](assets/XT8-NoWAN-social.png)

[![V5.1 downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FA-Kucherenko%2FXT8-NoWAN%2Freleases%2Fassets%2F875873715&query=%24.download_count&label=V5.1%20downloads&color=16877a)](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v5.1) [![V6.0 downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FA-Kucherenko%2FXT8-NoWAN%2Freleases%2Fassets%2F875874213&query=%24.download_count&label=V6.0%20downloads&color=2475b5)](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v6.0)

# ASUS ZenWiFi XT8 V1 — Failed WAN PHY Recovery Firmware

[Українською](README_UK.md) · [Installation and recovery](INSTALL.md) · [Known issues](KNOWN_ISSUES.md)

XT8-NoWAN restores routing on a ZenWiFi XT8 V1 that panics while initializing its failed 2.5 GbE WAN PHY. It skips that hardware at boot and uses **LAN1 as the 1 GbE WAN or wired AiMesh uplink**. No board repair is required for this workaround.

> **XT8 V1 only.** Verify Board ID `RTAX95Q_2` before flashing. XT8 V2 is unsupported. Other revisions are untested. This unofficial project is independent of ASUS and GNUton.

[**XT8-NoWAN FAQ in Q&A**](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/5). Learn how to check whether your XT8 revision is supported, flash firmware through the web interface and recover the device in Rescue Mode. The FAQ also covers wired AiMesh setup and what we know about Wi-Fi backhaul.

## Which firmware should I download?

**Choose V5.1 for routing or wired AiMesh.** Both versions are pre-releases. Click a version for release notes or download the image directly.

| Version | When to choose it | Firmware |
|---|---|---|
| [**V5.1**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v5.1) | Tested on one XT8 with gigabit WAN, DHCP, NAT, internet access, wired AiMesh sync and Wi-Fi clients. | [**Download V5.1 (.w)**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/download/v5.1/XT8-NoWAN-v5.1-RT-AX95Q_puresqubi.w) |
| [**V6.0**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v6.0) | For testing wireless AiMesh uplink selection. Adds a conditional DPSTA correction and more detailed WPA and cfgsync logs. Hardware validation pending. | [**Download V6.0 (.w)**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/download/v6.0/XT8-NoWAN-v6.0-RT-AX95Q_puresqubi.w) |

If V5.1 works over Ethernet, keep it. V6.0 changes how a node selects its wireless uplink during network startup when LAN1 has no link. **Wireless backhaul is unconfirmed on both builds.** A Wi-Fi client connecting to a wired node only tests the client link. Long-term stability remains untested.

Have a spare XT8 V1? [Help test Wi-Fi Backhaul on V6.0](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/3). The pinned Firmware Testing post covers startup without a cable and switching from Ethernet to Wi-Fi. Use the report template to share your results, even if the node failed to connect.

Before flashing, verify the [SHA-256 checksum](SHA256SUMS.txt) and read [installation and recovery](INSTALL.md). To build locally, use the [release sources](TECHNICAL.md#source-provenance). The default branch contains older firmware code.

## How did your XT8 recovery go?

Did you try to recover your ASUS ZenWiFi XT8 with XT8-NoWAN V5.1 or V6.0? [**Vote in the recovery poll**](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/8) and share your results in the comments. If you tested both versions, vote for the outcome of your most recent test and describe how the other version worked in a comment.

[How V5.1 brought an XT8 V1 back online](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/2) is our first post in Success Stories. On this unit, the boot loop stopped, LAN1 worked as a gigabit WAN port and the AiMesh node synchronized over Ethernet. With that wired backhaul, a Wi-Fi client reached **330 Mbit/s down and 516 Mbit/s up** in one test.

[Share your results in Discussions](https://github.com/A-Kucherenko/XT8-NoWAN/discussions). If your XT8 is back online, post in [Success Stories](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/categories/success-stories). Include your firmware version, the original symptoms and what you tested. If you use AiMesh, tell us whether the node connects to the main router over Ethernet or Wi-Fi.

[Join the XT8-NoWAN conversation in General](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/7). Share your experience recovering your ASUS ZenWiFi XT8 and using it day to day. What helped you during setup, and how is your router working now?

Still stuck in a boot loop? Ask in [Hardware Diagnostics](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/categories/hardware-diagnostics). Report firmware bugs in [Issues](https://github.com/A-Kucherenko/XT8-NoWAN/issues). Remove MAC addresses, network names, IP addresses, passwords and AiMesh keys from logs before posting.

[**What should we improve in XT8-NoWAN?**](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/6) Share your ideas for firmware improvements or simpler recovery in Ideas. To request support for another XT8 revision, tell us which revision you have and describe the symptoms. Current builds are only for XT8 V1 with Board ID `RTAX95Q_2`.

## Original UART failure

The affected XT8 rebooted before the web interface became available. The first sign of the WAN PHY failure was the failed processor check. Selected lines from the boot log are shown below with the source path shortened.

```text
Verify that the processors are running: Failed
...
kernel BUG at .../phy_drv_sf2_serdes.c:204!
PC is at dsl_runner_ext3_phy_init+0x2f4/0x344
...
Kernel panic - not syncing: Fatal exception
Rebooting in 5 seconds..
```

[Diagnose the WAN PHY over UART in Hardware Diagnostics](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/4). Use PuTTY to capture one boot cycle from power-on to reboot. Check whether the failed processor check is followed by a `kernel BUG` in `phy_drv_sf2_serdes.c` and a reference to `dsl_runner_ext3_phy_init` in the same boot log.

The driver timed out waiting for the external PHY to reset and hit [BUG_ON at line 204](https://github.com/A-Kucherenko/XT8-NoWAN/blob/4cd237f3f46506489871c2234ac0cf5040e0b2a6/release/src-rt-5.02axhnd.675x/shared/opensource/drv/phys/phy_drv_sf2_serdes.c#L204). XT8-NoWAN skips the faulty PHY and its SerDes path while keeping the internal switch active. A reboot loop alone does not identify this fault.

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

<sub><a href="https://www.asus.com/networking-iot-servers/whole-home-mesh-systems/asus-zenwifi/asus-zenwifi-ax-xt8/">Product image © ASUS</a></sub>
