# XT8-NoWAN V6.1 — DNSSEC and manual firmware update protection (experimental)

Source base: XT8-NoWAN v6.0, commit `709e55060a2d5ef57cab363c5e4375238f0fa1df` (GNUton Merlin 3004.388.11). This is an independent recovery firmware, not an official ASUS or GNUton release.

## English
- Updated the DNSSEC root trust anchor to KSK-2024 (key tag 38696) using the upstream Merlin backport. The root began using it on 11 October 2026. See [IANA](https://www.iana.org/news/2026/root-zone-begins-using-new-ksk-2026).
- Added a read-only RT-AX95Q build marker in ROM, independent of the reserved Ethernet interface. The existing interface marker remains a fallback.
- Disabled known local scheduled and online firmware update paths and local AiMesh firmware-check/upgrade requests. Added a clear manual-update notice and release link in the web UI.
- Normal manual upload and existing firmware-image validation are unchanged. No PHY, DPSTA or Wi-Fi/backhaul behavior changes from v6.0.

**Validation:** exact source hashes verified; `git apply --check` and `git am` passed on v6.0; shell, host C guard, Makefile marker and JavaScript mock tests passed. A full RT-AX95Q build is being requested. Hardware validation is pending. A remote AiMesh update initiated by an unmodified parent is **not proven blocked**; do not initiate automatic or bulk node firmware updates from such a parent. This update is not a full backport of upstream 388.13_2 security changes.

**Compatibility:** only ASUS ZenWiFi XT8 V1 with Board ID RTAX95Q_2. XT8 V2 and unknown board revisions unsupported. Leave the failed 2.5 GbE WAN socket disconnected. LAN1 is gigabit WAN/wired backhaul. V5.1 remains the tested wired baseline; wireless backhaul and long-term stability are unconfirmed.

The [two-commit patch](patches/xt8-v6.0-dnssec-online-update-guard-v2.patch) applies to a clean v6.0 source checkout. This branch already contains its changes; do not apply it twice. Patch SHA-256: `703a44c93ac4dd400d9d84f0e129acbb4ad36dcac24e95aed03cd282d5dc0ad9`.

## Українською
- Оновлено кореневий ключ DNSSEC (KSK-2024, 38696) відповідно до upstream Merlin.
- Додано постійний маркер власної збірки в ROM та захист від відновлення несправного WAN через несумісні онлайн-оновлення.
- Вимкнено відомі локальні автоматичні перевірки прошивки та локальні запити оновлення AiMesh, додано попередження і посилання в інтерфейсі.
- Ручне завантаження та штатна перевірка образу не змінені. PHY, DPSTA, Wi-Fi та backhaul залишено як у V6.0.

**Статус:** експериментальна версія. Офлайн-перевірки патча, shell, C mock, Makefile та JavaScript пройдені; повну збірку запитано, фізичне тестування ще попереду. Не доведено блокування віддаленого оновлення вузла з немодифікованого головного маршрутизатора. Не запускайте його автоматично. Патч не є повним backport усіх оновлень безпеки GNUton beta 388.13_2.

Лише XT8 V1 RTAX95Q_2. V5.1 залишається перевіреною базою Ethernet backhaul. Відновлення лише за інструкціями проєкту; зберігайте резервну копію. Не використовуйте на XT8 V2 або невідомій ревізії.

[Репозиторій](https://github.com/A-Kucherenko/XT8-NoWAN) · [Релізи](https://github.com/A-Kucherenko/XT8-NoWAN/releases) · [Діагностика UART](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/4)
