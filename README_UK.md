# ASUS ZenWiFi XT8 V1 — відновлення після відмови WAN PHY

[English](README.md) · [Встановлення та відновлення](INSTALL.md) · [Обмеження](KNOWN_ISSUES.md)

XT8-NoWAN відновлює роботу маршрутизатора, який під час запуску отримує Kernel Panic через несправний PHY порту WAN 2.5G. Прошивка пропускає ініціалізацію пошкодженого вузла й використовує **LAN1 як гігабітний WAN або Ethernet Backhaul**. Це дає змогу користуватися пристроєм без апаратного ремонту.

> **Тільки XT8 V1.** Перед прошиванням перевірте Board ID `RTAX95Q_2`. XT8 V2 не підтримується. Інші ревізії не перевірялися. Це незалежний неофіційний проєкт без підтримки ASUS чи GNUton.

<p align="center"><a href="https://www.asus.com/networking-iot-servers/whole-home-mesh-systems/asus-zenwifi/asus-zenwifi-ax-xt8/"><img src="https://dlcdnimgs.asus.com/websites/global/products/lz1oss59xzvantj2/images/overview-zenfiwi1.png" width="300" alt="ASUS ZenWiFi AX (XT8)"></a><br><sub>Фото пристрою © ASUS</sub></p>

## Яку прошивку завантажити?

**Для маршрутизатора або вузла AiMesh з кабельним підключенням обирайте V5.1.** Обидві версії є попередніми релізами. Натисніть номер версії для опису або «Завантажити», щоб отримати образ.

| Версія | Коли обрати | Прошивка |
|---|---|---|
| [**V5.1**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v5.1) | На одному XT8 перевірено гігабітний WAN, DHCP, NAT, доступ до інтернету, синхронізацію AiMesh через кабель і роботу клієнтів Wi-Fi. | [**Завантажити V5.1 (.w)**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/download/v5.1/XT8-NoWAN-v5.1-RT-AX95Q_puresqubi.w) |
| [**V6.0**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v6.0) | Для діагностики вибору бездротового каналу AiMesh. Додано умовне коригування DPSTA та розширені журнали WPA і cfgsync. На пристрої ще не перевірено. | [**Завантажити V6.0 (.w)**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/download/v6.0/XT8-NoWAN-v6.0-RT-AX95Q_puresqubi.w) |

Якщо V5.1 працює через кабель, залишайтеся на ній. V6.0 змінює вибір бездротового підключення вузла під час запуску мережі, коли на LAN1 немає зв’язку. **Бездротовий Backhaul не підтверджено в обох версіях.** Робота клієнтів Wi-Fi з підключеним кабелем вузлом підтверджує лише зв’язок клієнтів із вузлом. Довготривалу стабільність ще не оцінено.

Перед прошиванням звірте [контрольну суму SHA-256](SHA256SUMS.txt) і прочитайте [інструкцію зі встановлення та відновлення](INSTALL.md). Для самостійної збірки виберіть [код відповідної версії](TECHNICAL.md#source-provenance). У головній гілці збережено старіший код прошивки.

## Початкова помилка в журналі UART

XT8 перезавантажувався ще до запуску вебінтерфейсу. Першою ознакою збою WAN PHY була невдала перевірка запуску процесорів. Нижче наведено вибрані рядки журналу зі скороченим шляхом до файлу.

```text
Verify that the processors are running: Failed
...
kernel BUG at .../phy_drv_sf2_serdes.c:204!
PC is at dsl_runner_ext3_phy_init+0x2f4/0x344
...
Kernel panic - not syncing: Fatal exception
Rebooting in 5 seconds..
```

Драйвер не дочекався завершення скидання зовнішнього PHY, і спрацювала [перевірка BUG_ON у рядку 204](https://github.com/A-Kucherenko/XT8-NoWAN/blob/4cd237f3f46506489871c2234ac0cf5040e0b2a6/release/src-rt-5.02axhnd.675x/shared/opensource/drv/phys/phy_drv_sf2_serdes.c#L204). XT8-NoWAN пропускає ініціалізацію несправного PHY та його SerDes, зберігаючи роботу внутрішнього комутатора. Саме по собі циклічне перезавантаження ще не підтверджує цю несправність.

## Підключення кабелів

| Порт | Призначення після відновлення |
|---|---|
| WAN 2.5G | Вимкнений. Залиште вільним |
| LAN1 | Кабель провайдера або Ethernet Backhaul до головного вузла AiMesh, до 1 Гбіт/с |
| LAN2 і LAN3 | Локальна мережа та керування пристроєм |

Збережено всі три радіомодулі Wi-Fi, індикацію стану WAN та оновлення через вебінтерфейс. Повернення на штатну прошивку може знову спричинити Kernel Panic.

[Технічний опис](TECHNICAL.md) · [Історія](CHANGELOG.md) · [Оригінальний README](README.upstream.md)

Модифікації відновлення — A-Kucherenko. Основа — Asuswrt-Merlin GNUton, Asuswrt-Merlin та вихідні коди ASUS. Авторські права зберігаються за відповідними авторами. Власницькі компоненти дозволено використовувати лише на оригінальних пристроях ASUSTeK. [Ліцензії](LICENSE) · [Обмеження](README.proprietary)
