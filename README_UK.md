![XT8-NoWAN — відновлення ASUS ZenWiFi XT8 V1 після Kernel Panic](assets/XT8-NoWAN-social.png)

[![V5.1 завантажень](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FA-Kucherenko%2FXT8-NoWAN%2Freleases%2Fassets%2F875873715&query=%24.download_count&label=V5.1%20%D0%B7%D0%B0%D0%B2%D0%B0%D0%BD%D1%82%D0%B0%D0%B6%D0%B5%D0%BD%D1%8C&color=16877a)](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v5.1) [![V6.0 завантажень](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FA-Kucherenko%2FXT8-NoWAN%2Freleases%2Fassets%2F875874213&query=%24.download_count&label=V6.0%20%D0%B7%D0%B0%D0%B2%D0%B0%D0%BD%D1%82%D0%B0%D0%B6%D0%B5%D0%BD%D1%8C&color=2475b5)](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v6.0)

# ASUS ZenWiFi XT8 V1 — відновлення після відмови WAN PHY

[English](README.md) · [Встановлення та відновлення](INSTALL.md) · [Обмеження](KNOWN_ISSUES.md)

XT8-NoWAN відновлює роботу маршрутизатора, який під час запуску отримує Kernel Panic через несправний PHY порту WAN 2.5G. Прошивка пропускає ініціалізацію пошкодженого вузла й використовує **LAN1 як гігабітний WAN або Ethernet Backhaul**. Це дає змогу користуватися пристроєм без апаратного ремонту.

> **Тільки XT8 V1.** Перед прошиванням перевірте Board ID `RTAX95Q_2`. XT8 V2 не підтримується. Інші ревізії не перевірялися. Це незалежний неофіційний проєкт без підтримки ASUS чи GNUton.

[**Часті запитання про XT8-NoWAN у Q&A**](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/5). Як перевірити сумісність вашої ревізії XT8, прошити пристрій через вебінтерфейс і відновити його в Rescue Mode? У FAQ також пояснено, як підключити вузол AiMesh через Ethernet і що відомо про Wi-Fi Backhaul.

## Яку прошивку завантажити?

**Для маршрутизатора або вузла AiMesh з кабельним підключенням обирайте V5.1.** Обидві версії є попередніми релізами. Натисніть номер версії для опису або «Завантажити», щоб отримати образ.

| Версія | Коли обрати | Прошивка |
|---|---|---|
| [**V5.1**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v5.1) | На одному XT8 перевірено гігабітний WAN, DHCP, NAT, доступ до інтернету, синхронізацію AiMesh через кабель і роботу клієнтів Wi-Fi. | [**Завантажити V5.1 (.w)**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/download/v5.1/XT8-NoWAN-v5.1-RT-AX95Q_puresqubi.w) |
| [**V6.0**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/tag/v6.0) | Для діагностики вибору бездротового каналу AiMesh. Додано умовне коригування DPSTA та розширені журнали WPA і cfgsync. На пристрої ще не перевірено. | [**Завантажити V6.0 (.w)**](https://github.com/A-Kucherenko/XT8-NoWAN/releases/download/v6.0/XT8-NoWAN-v6.0-RT-AX95Q_puresqubi.w) |

Якщо V5.1 працює через кабель, залишайтеся на ній. V6.0 змінює вибір бездротового підключення вузла під час запуску мережі, коли на LAN1 немає зв’язку. **Бездротовий Backhaul не підтверджено в обох версіях.** Робота клієнтів Wi-Fi з підключеним кабелем вузлом підтверджує лише зв’язок клієнтів із вузлом. Довготривалу стабільність ще не оцінено.

Маєте запасний XT8 V1? [Запрошуємо протестувати Wi-Fi Backhaul на V6.0](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/3). У закріпленому дописі Firmware Testing є інструкції для запуску без кабелю й переходу з Ethernet на Wi-Fi, а також шаблон звіту. Поділіться результатами, навіть якщо вузол не підключився.

Перед прошиванням звірте [контрольну суму SHA-256](SHA256SUMS.txt) і прочитайте [інструкцію зі встановлення та відновлення](INSTALL.md). Для самостійної збірки виберіть [код відповідної версії](TECHNICAL.md#source-provenance). У головній гілці збережено старіший код прошивки.

## Як пройшло відновлення вашого XT8?

Пробували відновити ASUS ZenWiFi XT8 за допомогою XT8-NoWAN V5.1 або V6.0? [**Проголосуйте в опитуванні**](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/8) й поділіться результатами в коментарях. Якщо тестували обидві версії, проголосуйте за результат останньої перевірки, а в коментарі розкажіть, як працювала інша версія.

[Як вдалося відновити XT8 V1 із прошивкою V5.1](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/2) — перша історія в Success Stories. На цьому пристрої припинилися циклічні перезавантаження, LAN1 запрацював як гігабітний WAN, а вузол AiMesh синхронізувався через Ethernet. Під час одного тесту клієнт Wi-Fi отримав **330 Мбіт/с на завантаження та 516 Мбіт/с на віддачу**.

[Поділіться результатами на форумі](https://github.com/A-Kucherenko/XT8-NoWAN/discussions). Якщо XT8 знову працює, розкажіть про це в [Success Stories](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/categories/success-stories). Вкажіть версію прошивки, початкові симптоми та що вдалося перевірити. Якщо використовуєте AiMesh, уточніть, як вузол підключено до головного маршрутизатора — кабелем чи через Wi-Fi.

[Долучайтеся до обговорення XT8-NoWAN у General](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/7). Поділіться досвідом відновлення й щоденного використання ASUS ZenWiFi XT8. Що допомогло вам під час налаштування та як працює маршрутизатор зараз?

Якщо XT8 досі перезавантажується, зверніться до [Hardware Diagnostics](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/categories/hardware-diagnostics). Про помилки прошивки повідомляйте в [Issues](https://github.com/A-Kucherenko/XT8-NoWAN/issues). Перед публікацією вилучіть із журналів MAC-адреси, назви мереж, IP-адреси, паролі та ключі AiMesh.

[**Як розвивати XT8-NoWAN далі?**](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/6) Запропонуйте в Ideas, як покращити прошивку або спростити відновлення. Якщо вас цікавить підтримка іншої ревізії XT8, вкажіть її та опишіть симптоми. Поточні збірки призначені лише для XT8 V1 із Board ID `RTAX95Q_2`.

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

[Діагностика WAN PHY через UART у Hardware Diagnostics](https://github.com/A-Kucherenko/XT8-NoWAN/discussions/4). Запишіть у PuTTY один цикл завантаження від увімкнення до перезавантаження. Перевірте, чи після невдалої перевірки запуску процесорів у тому самому журналі з’являються `kernel BUG` у `phy_drv_sf2_serdes.c` і назва функції `dsl_runner_ext3_phy_init`.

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

<sub><a href="https://www.asus.com/networking-iot-servers/whole-home-mesh-systems/asus-zenwifi/asus-zenwifi-ax-xt8/">Фото пристрою © ASUS</a></sub>
