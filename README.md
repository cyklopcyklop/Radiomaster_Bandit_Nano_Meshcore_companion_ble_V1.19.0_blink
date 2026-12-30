# MeshCore for RadioMaster Bandit Nano 868/915 MHz

MeshCore Companion (Bluetooth) v1.19.0. Uofficiel firmware / Unofficial firmware.

**Download: [Radiomaster_bandit_nano_meshcore_companion_ble_v1.19.0_blink_full.zip](https://github.com/cyklopcyklop/Radiomaster_Bandit_Nano_Meshcore_companion_ble_V1.19.0_blink/raw/main/Radiomaster_bandit_nano_meshcore_companion_ble_v1.19.0_blink_full.zip)**

[Dansk](#dansk) | [English](#english)

## Dansk

KUN til RadioMaster Bandit Nano 868/915 MHz (SX1276), både EU og USA.
Ikke til Bandit, Bandit Micro eller 2,4 GHz-modeller.

### Vigtigt

- Skru altid antennen på, før du tænder.
- Alt på enheden bliver slettet. Tag backup først, hvis du vil kunne gå tilbage.
- Brug på eget ansvar.

### Sådan flasher du

1. Sæt enheden til pc'en med et USB-datakabel.
2. Åbn https://espressif.github.io/esptool-js/ i Chrome eller Edge.
3. Tryk Connect, og vælg enheden (CP210x).
4. Tryk Erase Flash, og vent til den er færdig.
5. Pak zip-filen ud, vælg `.bin`-filen, sæt adressen til 0x0, og tryk Program.
6. Tag USB-stikket ud, og sæt det i igen.

### Kom i gang

1. LED'en blinker kort én gang ved opstart. Første start kan tage lidt tid.
2. Forbind med MeshCore-appen via Bluetooth. Koden står på skærmen.
3. Vælg navn og de radioindstillinger, dit lokale netværk bruger.
   Standard er EU (869 MHz). I USA skal du vælge en USA-indstilling, før du sender.

### Godt at vide

- LED'en blinker orange, når du får en privat besked eller kanalbesked.
  Ellers er den slukket.
- Skærmen slukker efter 15 sekunder. Joystick ned = tilbage.
- Sendestyrke: 20-27 dBm (standard 20 dBm = ca. 100 mW).
  Blæseren starter fra 24 dBm.
- Du skal selv overholde reglerne for frekvens, effekt og sendetid.

## English

ONLY for the RadioMaster Bandit Nano 868/915 MHz (SX1276), both EU and US.
Not for the Bandit, Bandit Micro or 2.4 GHz models.

### Important

- Always attach the antenna before powering on.
- Everything on the device is erased. Make a backup first if you want to go back.
- Use at your own risk.

### How to flash

1. Connect the device to your PC with a USB data cable.
2. Open https://espressif.github.io/esptool-js/ in Chrome or Edge.
3. Press Connect and select the device (CP210x).
4. Press Erase Flash and wait until it is done.
5. Unzip the download, choose the `.bin` file, set the address to 0x0 and press Program.
6. Unplug the USB cable and plug it in again.

### Getting started

1. The LED blinks once at power-on. The first start may take a little longer.
2. Connect with the MeshCore app over Bluetooth. The PIN is on the screen.
3. Set a name and the radio settings used by your local network.
   The default is EU (869 MHz). In the US, select a US preset before transmitting.

### Good to know

- The LED blinks orange for each private or channel message you receive.
  Otherwise it is off.
- The screen turns off after 15 seconds. Joystick down = back.
- Transmit power: 20-27 dBm (default 20 dBm = about 100 mW).
  The fan starts at 24 dBm.
- You are responsible for following local rules on frequency, power and airtime.

---

SHA-256 (`.bin`): `c81463e8a5888c740501fba9cccbf29fd5fa04a4dbcf3f426e43d31794e20cee`

Based on [MeshCore](https://github.com/meshcore-dev/MeshCore), MIT License.
