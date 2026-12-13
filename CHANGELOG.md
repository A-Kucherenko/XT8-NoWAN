# XT8-NoWAN development history

| Version | Change and observed result |
|---|---|
| [V1](https://github.com/A-Kucherenko/XT8-NoWAN/commit/8452a1f9f) | Removed the failing WAN PHY and SerDes from the board configuration. The remaining interfaces shifted down one position. |
| V2 | Adapted ASUS interface lists to shifted names. Wireless onboarding could start, followed by repeated sync and DHCP events. |
| [V3](https://github.com/A-Kucherenko/XT8-NoWAN/commit/078890455a992d5244012b16d58c21a1b8ca343f) | Reserved virtual eth0 to restore radio numbering. The placeholder lacked the physical WAN role ioctl. |
| [V4](https://github.com/A-Kucherenko/XT8-NoWAN/commit/a5245a7dbbd6332a2bc7f74f150355f341c219c3) | Moved WAN to LAN1 and reserved eth1. Gigabit routing worked. ATE queried the wrong interface for W0. |
| [V5.1](https://github.com/A-Kucherenko/XT8-NoWAN/commit/4cd237f3f46506489871c2234ac0cf5040e0b2a6) | Restored W0 index zero and added RAM/console diagnostics. Ethernet AiMesh and client Wi-Fi tested on the affected unit. |
| [V6.0 pre-release](https://github.com/A-Kucherenko/XT8-NoWAN/commit/6d95c8485172f699e47d3f4a02b4525366e60488) | Added a conditional DPSTA check and expanded tracing. Wireless recovery and Ethernet regression tests remain open. |
