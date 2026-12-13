# Installing and recovering XT8-NoWAN

## Identify the device first

Check the bottom label for XT8 V1 and confirm **RTAX95Q_2** in the boot log or a previously saved board identification record. The firmware model name RT-AX95Q alone is insufficient. Stop if the ID is unknown or different. XT8 V2 is unsupported.

1. Save the configuration, a recovery image and the ASUS Firmware Restoration utility before disconnecting the network. Keep a local copy of v5.1. Use stable power and a direct cable to LAN2 or LAN3.
2. Download the matching **.w** and SHA256SUMS.txt from the same release. Extract the image first if using an Actions archive. Check the .w bytes, not the ZIP. In PowerShell run `Get-FileHash .\XT8-NoWAN-v5.1-RT-AX95Q_puresqubi.w -Algorithm SHA256` or use the v6.0 filename. On Linux run `sha256sum -c SHA256SUMS.txt` with the release-specific file. Stop on mismatch.
3. If the router boots, open its local ASUS administration page. Under **Administration → Firmware Upgrade**, choose manual upload and select the verified .w file. If rejected, stop and check the revision and file. Do not bypass image validation.
4. Keep power connected through writing and reboot. Reconnect locally when startup finishes. Keep the original WAN socket empty. In router mode connect the ISP cable to LAN1. For AiMesh use one cable from the parent LAN to LAN1. Check the negotiated rate, internet access and client connectivity.
5. Before another update, confirm the new image includes this board workaround. Stock firmware can reinitialize the failed PHY.

## If normal startup fails

Use the [ASUS Rescue Mode instructions](https://www.asus.com/support/faq/1000814/) and the utility for the correct hardware revision. The generic ASUS guide uses another model as its example.

1. Turn the unit off. Connect the PC directly to LAN2 or LAN3. Temporarily disable other network adapters. Set Ethernet IPv4 to `192.168.1.10` with mask `255.255.255.0`. Leave gateway and DNS empty.
2. Hold Reset while powering on. Release it when rescue mode is indicated by slow flashing or the serial boot log shows the recovery TFTP server. Confirm the PC has an active Ethernet link.
3. In Firmware Restoration select the verified v5.1 image and start the upload. Leave power connected until recovery and reboot finish. Restore automatic IP settings and re-enable the other adapters.
4. If the utility reports an invalid IP, check the active wired adapter and link first. If the image is rejected or rescue mode is unavailable, stop. Preserve the boot log privately. Bootloader acceptance of custom images can vary.

## Коротко українською

Перевірте XT8 V1 та точний Board ID. Збережіть резервну копію, образ v5.1 й утиліту ASUS. Підключіть ПК до LAN2 або LAN3. Звірте SHA-256 файлу .w за командою вище. У вебінтерфейсі відкрийте **Адміністрування → Оновлення прошивки** й виберіть ручне завантаження. Зачекайте до завершення перезапуску, зберігаючи живлення.

Якщо пристрій не завантажується, задайте ПК адресу та маску з розділу Rescue Mode. Утримуйте Reset під час увімкнення до ознаки режиму відновлення, потім відпустіть кнопку. Передайте перевірений образ v5.1 через Firmware Restoration. Після перезапуску поверніть автоматичне отримання IP. Якщо утиліта відхиляє файл, зупиніться та перевірте ревізію.
