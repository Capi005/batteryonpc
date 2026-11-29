<p align="center">
  <a href="https://batteryonpc.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img alt="BatteryOnPC" src="assets/logo.png" width="380">
    </picture>
  </a>
</p>

<h3 align="center">Your controller, mouse, keyboard and headset battery, always in the Windows taskbar.</h3>

<p align="center">
  <a href="https://batteryonpc.com"><b>Website</b></a> ·
  <a href="https://batteryonpc.com/compatibility">Compatible devices</a> ·
  <a href="https://batteryonpc.com/faq">FAQ</a> ·
  <a href="../../issues/new/choose">Request a device</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img alt="BatteryOnPC icons in the Windows taskbar, the tooltip shows a wireless mouse at 35%" src="assets/screenshot-taskbar.png" width="346">
  &nbsp;
  <img alt="BatteryOnPC low battery notification for a DualSense at 40%" src="assets/screenshot-notification.png" width="379">
</p>

BatteryOnPC is a small Windows 10 and 11 app that keeps the battery level of your game controllers, mice, keyboards and headsets in the taskbar, with one icon per device, and warns you before a battery dies.

Windows shows no battery level at all for PlayStation and Nintendo controllers, and shows the Xbox controller's level only in places you have to open (Settings, the Xbox Accessories app, the Game Bar). Steam shows it only while Steam is running. BatteryOnPC keeps it in view, whatever you are playing.

Mice, keyboards and headsets have a different problem: their battery usually lives inside each brand's software (Logitech G HUB, Razer Synapse, Corsair iCUE, SteelSeries GG), which runs all day just to show a percentage. BatteryOnPC reads many of them directly, so all your batteries sit side by side, with one color code and one set of alerts.

> This repository is the public home of BatteryOnPC: documentation, changelog, device requests and bug reports. The app itself is closed source.

## What's new

- **2.0.29, over 990 models.** About 250 more, most of them read exactly the way the brand's own software reads them: Rapoo mice and keyboards, CHERRY keyboards, Glorious, Lemokey and SCYROX mice, Lenovo Legion M600, JBL Quantum 520 to 950X, HyperX Pulsefire Haste 2 Pro, Haste 2 Mini, Haste 2 S and Fuse, the Alloy Rise 75 keyboard, HyperX Cloud Flight 2 and Cloud MIX 2, Sony INZONE H7, Audeze Maxwell 2 ANC, Turtle Beach Stealth Pro, GameSir Cyclone 3 and G7 Pro S.
- **2.0.28, one-click updates.** When a new version is out, "Update" appears at the bottom left of the window: one click, and the app updates and restarts, keeping your settings and license.
- **2.0.27, more JBL Quantum headsets.** Quantum 350, 360P, 360X, 600, 800, 910P and 910X, and the Quantum TWS earbuds, read the way JBL QuantumENGINE reads them.

Updates install in one click. Full history in the [changelog](CHANGELOG.md).

## Features

- **One taskbar icon per device**, tinted by level: green from 50%, orange from 25%, red below 25%. Grey when the device is off or out of range, a "?" when it is detected but does not report its battery.
- **Notifications** at the threshold you choose (5 to 50%, set per device), on connection and disconnection, an optional reminder while the battery stays low, and "fully charged" once per real charge.
- **Headsets, mice and keyboards next to your controller**: Logitech, Razer, Corsair, SteelSeries, HyperX, Astro, Sony INZONE, Audeze and more, each with its own icon and its own alert threshold.
- **No vendor suite needed** to see those batteries: G HUB, Synapse, iCUE or SteelSeries GG can stay closed for the devices BatteryOnPC reads.
- **Runtime estimate** for PlayStation and Nintendo controllers.
- **Passive reading** for PlayStation, Xbox and Nintendo controllers: the app never sends them a command, so no input lag and no game losing the controller mid-match.
- **Works alongside Steam and DS4Windows.**
- **Several controllers at once**, each with its own icon ([how to add a second one](https://batteryonpc.com/guides/track-a-second-controller)).
- **DualSense mute button**: it can mute and unmute your PC microphone (off by default).
- **11 languages**: English, French, Spanish, Italian, German, Dutch, Arabic, Russian, Hindi, Chinese, Japanese.
- **One-click updates**: when a new version is out, "Update" appears at the bottom left of the window.

## Screenshots

<p align="center">
  <img alt="Overview tab with a DualSense at 40% and a wireless mouse at 35%" src="assets/screenshot-overview.png" width="800"><br>
  <sub>Overview: every device you track, with its level.</sub>
</p>

<p align="center">
  <img alt="Devices tab with the tracked devices, the scan for new devices and the anonymous diagnostics option" src="assets/screenshot-devices.png" width="800"><br>
  <sub>Devices: controllers are detected automatically; mice, keyboards and headsets are added here.</sub>
</p>

<p align="center">
  <img alt="Notifications tab with the alert threshold, connection, full charge and reminder settings" src="assets/screenshot-notifications.png" width="800"><br>
  <sub>Notifications: separate settings for the controller and for each added device.</sub>
</p>

## Supported devices

Over 990 models, each read with its brand's own protocol: the one its official software uses, or the one of a public project, model by model. The up-to-date list is on [batteryonpc.com/compatibility](https://batteryonpc.com/compatibility).

How each brand reports its battery, the real precision and the models that cannot be read: [Logitech](https://batteryonpc.com/compatibility/logitech) · [Razer](https://batteryonpc.com/compatibility/razer) · [Corsair](https://batteryonpc.com/compatibility/corsair) · [SteelSeries](https://batteryonpc.com/compatibility/steelseries) · [HyperX](https://batteryonpc.com/compatibility/hyperx) · [Sony](https://batteryonpc.com/compatibility/sony) · [ASUS ROG](https://batteryonpc.com/compatibility/asus) · [MSI](https://batteryonpc.com/compatibility/msi) · [Keychron](https://batteryonpc.com/compatibility/keychron) · [ATK, VXE and VGN](https://batteryonpc.com/compatibility/atk-vxe) · [Pulsar](https://batteryonpc.com/compatibility/pulsar) · [G-Wolves](https://batteryonpc.com/compatibility/g-wolves) · [WLMOUSE](https://batteryonpc.com/compatibility/wlmouse) · [LAMZU](https://batteryonpc.com/compatibility/lamzu) · [Rapoo](https://batteryonpc.com/compatibility/rapoo) · [MCHOSE](https://batteryonpc.com/compatibility/mchose) · [Darmoshark](https://batteryonpc.com/compatibility/darmoshark) · [JBL](https://batteryonpc.com/compatibility/jbl) · [Audeze](https://batteryonpc.com/compatibility/audeze)

### Controllers

Detected automatically:

| Brand | Models | Battery level |
|---|---|---|
| Sony | DualSense, DualSense Edge, DualShock 4, DualShock 4 (V2), DualShock 4 USB wireless adaptor. Over USB, Bluetooth or the adaptor. DualShock 3 with the DsHidMini driver | Percentage |
| Microsoft | Xbox Series X\|S, Xbox One, Xbox Elite Series 2, Xbox Elite, Xbox 360 (wireless receiver), third-party XInput controllers that report their level (PowerA, PDP…). Up to 4 at once | 4 steps: empty, low, medium, full |
| Nintendo | Switch Pro Controller, Joy-Con (L), Joy-Con (R), SNES, N64 and Sega Genesis controllers (Switch Online) | Coarse steps: full, medium, low, critical |
| GameSir | Cyclone 2, Cyclone 3, G7 Pro 8K, G7 Pro S, K2 8K and Nova 2 Lite (Windows sees them as Xbox controllers; the real level comes from GameSir's own channel) | Percentage |
| HORI, PDP, Turtle Beach | Wireless HORIPAD for Steam, Wireless Switch Pad, REALMz and Afterglow wireless controllers, over Bluetooth | Level reported by the controller |

Added once from the app's Devices tab:

| Brand | Models |
|---|---|
| Valve | Steam Controller (2015 and 2026), over USB or its wireless Puck |
| 8BitDo | SF30 Pro, SN30 Pro, Pro 2, Pro 3, Ultimate 2 Wireless, Ultimate 3, in D mode |
| Flydigi | Apex 5, Vader 5 Pro, Apex 6, Apex 6 Pro |
| SCUF | Envision Pro, Envision Pro V2, on their receiver |
| MSI | Force GC300 Wireless, on its receiver |
| ASUS | ROG Raikiri II Xbox Wireless, ROG Raikiri II Pro PC, on their receiver |

- **Xbox:** XInput, the Windows route for Xbox controllers, only reports four steps, so every XInput tool shows the same four. Over Bluetooth, Windows Settings shows a finer percentage.
- **Nintendo:** these controllers include their level in their reports only once a program such as Steam has switched them to full mode. Before that, they appear with a "?".

### Mice, keyboards and headsets

| Type | Brands |
|---|---|
| Headsets (140+) | Logitech G, Astro, Razer, Corsair, SteelSeries, HyperX, Sony INZONE, Sony PULSE, Audeze, MCHOSE, JBL, Turtle Beach, ASUS ROG, Skullcandy, MSI, and office headsets from Lenovo, Jabra and Poly |
| Mice (680+) | Logitech (G and MX series), Razer, SteelSeries, Corsair, HyperX, Sony INZONE, ASUS ROG and TUF, MSI, Lenovo Legion, Rapoo, Darmoshark, MCHOSE, Keychron, Lemokey, Glorious, SCYROX, G-Wolves, WLMOUSE, ATK, VXE, VGN, Pulsar, LAMZU, Finalmouse, Kysona, Hitscan, Attack Shark, AJAZZ, Delux, Vancer, LunaFury, Motospeed and Game Factor |
| Keyboards (120+) | Logitech (G and MX series), Razer, Corsair, ASUS ROG, MSI, HyperX, CHERRY, Rapoo, MonsGeek, ATK, VGN, VXE, AULA, MCHOSE, Attack Shark and Womier |
| Anything else | Any device that reports its battery over standard Bluetooth or HID |

They are read model by model, each with its brand's own protocol. Add them from the app: right-click the taskbar icon, then **Add a device (beta)**, or use **Scan for devices** in the Devices tab. Each one gets its own taskbar icon, with the same color code and the same alerts as your controller.

<details>
<summary><b>Headsets</b></summary>

- **Logitech G** (receiver): G733 Lightspeed, G935, G933, G533, G535 Lightspeed, PRO X Wireless, PRO X 2 Lightspeed, G522 Lightspeed, PRO X 3 Lightspeed, G325 Lightspeed, G930, G735
- **Astro** (base station): A50 (Gen 5), A50 X, A50 (Gen 4)
- **Razer** (receiver): Nari, Barracuda X (2021), BlackShark V2 Pro (2023), BlackShark V2 Pro for PlayStation, Barracuda, Barracuda Pro, BlackShark V2 HyperSpeed, Barracuda X Chroma, Kraken V4, Kraken V4 Pro, Kraken Kitty V3 Pro, Barracuda X (2022), BlackShark V2 Pro for Xbox, BlackShark V3 X HyperSpeed, BlackShark V3 X HyperSpeed for Xbox, BlackShark V3 X HyperSpeed for PlayStation, Barracuda V2 X
- **Corsair** (receiver): Void Wireless, Void Pro Wireless, Void RGB Elite Wireless, HS70 Wireless, HS70 Pro Wireless, Virtuoso RGB Wireless XT, Virtuoso RGB Wireless SE, Void Wireless V2, Virtuoso Max Wireless, HS80 Max Wireless, Virtuoso RGB Wireless, HS80 RGB Wireless, Void Max Wireless, Void Max Wireless for Xbox, HS80 Max Wireless for Xbox, Virtuoso Max Wireless for Xbox
- **SteelSeries** (receiver): Arctis 1 Wireless, Arctis 1 Wireless (Xbox), Arctis 7, Arctis 7 (2019), Arctis 7P, Arctis 7X, Arctis 9, Arctis Pro Wireless, Arctis 7+, Arctis 7P+, Arctis 7X+, Arctis Nova 7, Arctis Nova 7X, Arctis Nova 7P, Arctis Nova 7 Gen 2, Arctis Nova 5, Arctis Nova 5X, Arctis Nova 3P Wireless, Arctis Nova 3X Wireless, Arctis Nova Pro Wireless, Arctis Nova Pro Wireless (Xbox), Arctis GameBuds, Arctis GameBuds (Xbox), Arctis Nova Elite, Arctis Nova Pro Omni
- **HyperX** (receiver): Cloud II Wireless, Cloud Alpha Wireless, Cloud Flight, Cloud Flight for PS, Cloud Flight S, Cloud III Wireless, Cloud III S Wireless, Cloud II Core Wireless, Cloud Stinger 2 Wireless, Cloud Alpha 2, Cloud Flight 2, Cloud MIX 2
- **Sony INZONE** (receiver): INZONE H5, INZONE Buds, INZONE H9, INZONE H9 II, INZONE H7
- **Sony** (receiver): PULSE 3D, PULSE Elite
- **Audeze** (receiver): Maxwell (PlayStation), Maxwell (Xbox), Maxwell 2 (PlayStation), Maxwell 2 (Xbox), Maxwell 2 ANC (PlayStation), Maxwell 2 ANC (Xbox)
- **MCHOSE** (receiver): X9 Wireless, V9 Turbo+, V9 Pro Wireless, V9 Turbo, V9 Pro 2, R9
- **JBL** (receiver): Quantum 910 Wireless, Quantum 810 Wireless, Quantum 610 Wireless, Quantum 360 Wireless, Quantum 800, Quantum 350 Wireless, Quantum 360P Wireless, Quantum 360X Wireless, Quantum 600, Quantum 910P Wireless, Quantum 910X Wireless, Quantum TWS, Quantum TWS Air, Quantum 520, Quantum 520X, Quantum 650, Quantum 650X, Quantum 850, Quantum 950, Quantum 950X
- **Turtle Beach** (base station): Stealth Pro
- **ASUS** (receiver): ROG Delta II, ROG Pelta, ROG Cetra SpeedNova
- **Skullcandy** (receiver): PLYR, Crusher PLYR 720
- **MSI** (receiver): Immerse GH50 Wireless
- **Office** (USB or Bluetooth): Lenovo Wireless VoIP, Jabra Evolve2 (Link 390), Jabra Evolve2 (Link 380), Jabra Evolve2 65 Flex, Poly Voyager 8200 UC, Jabra Evolve3 75, Poly Voyager Focus 2, Poly Voyager 4300 UC, Poly Voyager Free 60, Poly Voyager Surround 80, Poly Voyager Surround 85, Poly Voyager Legend 30, Poly Voyager Legend 50

</details>

<details>
<summary><b>Mice</b></summary>

- **Logitech** (receiver or Bluetooth): G PRO X Superlight, G PRO X Superlight 2, G PRO Wireless, G903 Lightspeed, G703 Lightspeed, G502 Lightspeed, G502 X Lightspeed, G502 X Plus, G900 Chaos Spectrum, G305 Lightspeed, G304 Lightspeed, G604 Lightspeed, G403 Wireless, G603 Lightspeed, G303 Shroud Edition, MX Master 2S, MX Master 3, MX Master 3 for Mac, MX Master 3S, MX Anywhere 2S, MX Anywhere 3, MX Anywhere 3S, MX Vertical, MX Ergo, M720 Triathlon, M585 Multi-Device, M590 Multi-Device, Lift, Signature M650, Signature M750, M705 Marathon, M510, M310, M185, MX Master, MX Anywhere 2, Anywhere MX, Performance MX, MX Air, MX Revolution, VX Revolution, MX 1100, MX620, MX610, VX Nano, V400, V450, V450 Nano, V550 Nano, LX5, LX7, G7, G700, G700s, M550, EX100, M30, M305, M350, Pebble M350, M505, M515, M325, M525, M345, M187, M600, M150, M235, T650 (touchpad), Wireless Touchpad
- **Razer** (receiver or Bluetooth): Viper V4 Pro, Viper V3 Pro, Viper V3 HyperSpeed, Viper V2 Pro, Viper Ultimate, Viper Mini SE, DeathAdder V4 Pro, DeathAdder V3 Pro, DeathAdder V3 HyperSpeed, DeathAdder V2 Pro, DeathAdder V2 X HyperSpeed, Basilisk Ultimate, Basilisk V3 Pro, Basilisk V3 Pro 35K, Basilisk V3 X HyperSpeed, Basilisk X HyperSpeed, Basilisk Mobile, Naga Pro, Naga V2 Pro, Naga V2 HyperSpeed, Naga Epic Chroma, Naga Epic, Cobra Pro, Orochi V2, Atheris, Pro Click, Pro Click Mini, Pro Click V2, Pro Click V2 Vertical Edition, Mamba Wireless, Mamba Chroma, Mamba (2012), Lancehead Wireless, Lancehead, Ouroboros, Cobra HyperSpeed, Turret Mouse
- **SteelSeries** (receiver): Aerox 3 Wireless, Aerox 5 Wireless, Aerox 9 Wireless, Prime Wireless, Prime Mini Wireless, Rival 3 Wireless, Rival 3 Wireless Gen 2, Rival 650 Wireless, Aerox 3 Wireless Gen 2, Rival Pro
- **Corsair** (receiver): Ironclaw RGB Wireless, Ironclaw Wireless SE, Dark Core RGB Pro, Dark Core RGB Pro SE, Harpoon RGB Wireless, Harpoon V2 Wireless, Dark Core RGB, Dark Core RGB SE, Darkstar Wireless, M75 Wireless, M75 Air Wireless, M65 RGB Ultra Wireless, Nightsabre Wireless, Sabre RGB Pro Wireless, Scimitar RGB Elite Wireless, Scimitar Elite Wireless SE, Katar Pro Wireless
- **HyperX** (receiver): Pulsefire Dart, Pulsefire Saga Pro, Pulsefire Haste 2 Wireless, Pulsefire Haste 2 Core Wireless, Pulsefire Haste Wireless, Pulsefire Haste 2 Pro, Pulsefire Haste 2 Mini, Pulsefire Haste 2 S, Pulsefire Fuse Wireless
- **Sony INZONE** (receiver): INZONE Mouse-A
- **ATK** (receiver): A9, Mice with an 8K dongle (8000 Hz), A9 Air, A9 Mini, A9 NB, A9 NB Ultra, A9 Nearlink, A9 Plus Nearlink, A9 Pro Max, A9 SE Nearlink, A9 Ultimate, A9 Ultra, A9 Ultra Max 2.0, A9 Ultra Max 2.0 Tri-Mode, A9 X, F1 Pro, F1 Pro Max, F1 Ultimate, F1 Ultimate 2.0, F1 Ultra, F1 Ultra Max 2.0, F1 Extreme, F1 Leviatan, X1 Pro, X1 Pro Max, X1 Ultra, X1 Ultimate, X1 Ultimate 2.0, X1 Ultra Max 2.0, X1 Extreme, X1 Extreme 2.0, X1 Extreme GT, X1 Lite, X1E, X1 S Nearlink, X1 SE Nearlink, Z1 Pro, Z1 Pro Max, Z1 Ultra, Z1 Ultimate 2.0, U2, U2 Mini, U2 Mini 2.0, U2 Nearlink, U2 Plus Nearlink, U2 SE Nearlink, U2 Pro Max, U2 Ultra, U2 Ultimate, U2 Ultimate 2.0, U2 Ultra Max 2.0, Y9 Pro Max, Y9 Nearlink, Y9 Plus Nearlink, Y9 SE Nearlink, Y9 Ultimate, Fierce X, Ghost Extreme, Ghost Ultimate, Duckbill Ultra, Duckbill Extreme, Zero, Zero EX, Dragonfly F1 Pro, Dragonfly F1 Pro Max, Dragonfly F1 MOBA, Dragonfly F1S, Dragonfly F1 V2 Nearlink, Dragonfly F1 V2 Plus Nearlink, Dragonfly F1 V2 SE Nearlink, Dragonfly F1 V2 Pro Max, A9 Ultimate 3.0, A9 Mini Ultimate, A9 Pro Max 2.0 NK, A9 Pro, X1, U2 Pro, Y9 Pro, Dragonfly F1 V2 Pro, X1 Nearlink 8K, A9 Ultimate Nearlink, F1 Nearlink, A9 Plus NK, A9 Ultimate+, A9 Air+, A9 Ultra Max 2.0+, A9 3.0 NK, A9 SE 3.0 NK, A9 Plus 3.0 NK, A9 Pro Max 3.0 NK, X1 SE NK, X1 Air+, X1 Ultimate 2.0+, X1 Ultra Max 2.0+ Tri-Mode, F1 V3 Ultimate, F1 V3 Ultimate+, F1 V3 Ultra Max, U2 Plus NK, Zero+, Phantom Ultimate, X1 V3 SE NK
- **VXE** (receiver): Dragonfly R1 Pro, R1 SE+, R1, R1 SE, R1 Pro Max, R1 NearLink, R1S+, R1 S NearLink, R1 Ultra, R2, R2 SE, R2 Plus, R2 Pro Max, X3, X3 Pro, X3 Turbo, MAD R, MAD R+, MAD R Major, MAD R Major+, V3 Plus, R1 NK, R1 S NK, R1 Pro Max 2.0 NK, R2 SE NK, R1 Ultra Pro
- **Kysona** (receiver): M600
- **Pulsar** (receiver): X2 V2, X2H, X2A, Xlite V3, Xlite V4, X2 V3, X2H V3, X2A V3, X3, X3 LHD, Feinmann F01, eS Xlite, ZywOo The Chosen Mouse (1st generation), X2 CrazyLight, Xlite CrazyLight, X2H CrazyLight, X2N CrazyLight, X3 CrazyLight, X3 LHD CrazyLight, X2F, TenZ Signature Edition, TenZ Signature Edition 2.0, ZywOo The Chosen Mouse Gen.2, ZywOo The Chosen Mouse Gen.3, Feinmann F01 Noctua Edition, eS FS-1, JV-X, Susanto-X, Susanto-X 2.0, Jinggg-X, BUZZ-X, STA-X, CARPE-X
- **WLMOUSE** (receiver): Beast MAX 8K, Beast X Pro 8K, Beast X 8K, Sword X 8K, Miao 8K, HUAN, Strider, Ying, Beast Mini, Beast Mini Pro
- **LAMZU** (receiver): Maya X, Maya X V2, Maya, MAYA M, TACHI, Tachi Lite, INCA, PARO, THORN, THORN V2, Atlantis, Atlantis OG Champion, Atlantis Mini
- **Finalmouse** (receiver): Ultralight X, Starlight X
- **G-Wolves** (receiver): HTS Plus, HTS Plus Pro, HTS Plus ACE, HTS Ultra, HT-S2, HT-S2 Pro, HTX, HTX ACE, HTX Mini, HTXU, HTM Plus, HTR, HTR Pro, HSK Pro, HSK Pro 2.0, HSK Pro ACE, HSK Plus, HSK Plus ACE, HSK Lite, Fenrir, Fenrir Asym, Fenrir Pro, Fenrir Max, Lycan, VUK, WARG, HTX Mini Asym, Fenrir Max Asym, VUK Mini
- **Hitscan** (receiver): Hyperlight
- **Glorious** (receiver): Model O Wireless, Model O- Wireless, Model D Wireless, Model D- Wireless, Model O 2 PRO (4K/8K), Model D 2 PRO (1K), Model D Pro Wireless, Model O Wireless Classic, Model O 2 Wireless, Model D 2 Wireless, Model I 2 Wireless, Model O 2 Mini Wireless
- **Attack Shark** (receiver): R5 Ultra, X11, V3 Pro, R1
- **Delux** (receiver): M600 Pro
- **Vancer** (receiver): Akitsu Medium 3950
- **LunaFury** (receiver): LUNA33 (8K receiver)
- **VGN** (receiver): Dragonfly 3 Master, Dragonfly 3 MasterGT, Dragonfly 3 MINI SE+, Dragonfly F1 V2 SE+, Dragonfly F2 MasterGT, Dragonfly F2 Turbo, Dragonfly F2 Turbo+, Dragonfly Y2 V2 MasterGT, G1, G2
- **Darmoshark** (receiver): M2, M2 Pro, M2 SE, M2 Ultra, M2EX, M3, M3 8K, M3 V2, M3 Pro, M3 Pro Max, M3 Ultra, M3 Micro, M3 Micro Pro, M3 Micro V2, M3 Micro V2S, M3S, M3S Pro, M3S Max, M3XS, M3XS Pro, M4, M5, M5 V2, M5 V2S, M5 Pro, M5 Air, M5 Air V2, M5 Air V2S, M6, M6 Ultra, M9, M9 Pro, N3, N3 Pro, N5, N7, N7 Max
- **Motospeed** (receiver): X5
- **MCHOSE** (receiver): M7 Ultra, G7, L7 Pro, A5 V2 Ultra, A5 V3, A5 V3 Ultra+, A7, A7 Pro, A7 Ultra, A7 Magnetic, A7 V2, A7 V2 Pro, A7 V2 Pro+, A7 V2 Ultra, A7 V2 Ultra+, A7 V3, A7 V3 Pro, A7 V3 Pro+, A7 V3 Ultra, A7 V3 Ultra+, A7 V3-X, A7X Ultra, AX5 V2, G3 S, G3 V3, K5 Pro, K5 Ultra, K5 V2, K7 Ultra, K7 V2 Pro, K7 V2 Pro+, K7 V2 Ultra, K7 V2 Ultra+, L7, L7 Pro+, L7 Ultra, L7 Ultra+, M7, M7 Pro, R7 Ultra, V7, V7 Pro
- **Keychron** (receiver): M5, M1, M1 8K, M2, M2 4K, M2 8K, M2 Mini, M2 Mini 8K, M3, M3 4K, M3 8K, M3 Mini, M3 Mini 4K, M3 Mini 8K, M3 V2, M4 4K, M4 8K, M5 SE, M6, M6 4K, M6 8K, M6 SE, M6 HE 8K, M7, M7 8K, M8, M8 HE, G3, G3 HE, G3 Air, G4, G4 HE, G5, G5 HE, G9 HE 8K, G10 HE, T1 HE, LM7, LM7 Ultra, G7 HE 8K, G13 HE 8K
- **Lemokey** (receiver): G1, G2, G4, G4 Ultra, LM7 Air, LM7 Air HE, LM7 HE, LM9 Ultra+, LM9 Ultra HE
- **ASUS** (receiver): ROG Gladius III Wireless AimPoint, ROG Gladius III Wireless, ROG Chakram X, ROG Chakram, ROG Harpe Ace Aim Lab Edition, ROG Keris Wireless AimPoint, ROG Keris Wireless, ROG Spatha X, ROG Pugio II, ROG Strix Impact II Wireless, TUF Gaming M4 Wireless, TX Gaming Mouse, TX Gaming Mouse Mini, ROG Harpe Ace Extreme, ROG Harpe Ace Mini, ROG Keris II Ace, ROG Keris II Origin, ROG Strix Impact III Wireless, ROG Harpe II Ace
- **AJAZZ** (receiver): AJ159 APEX
- **Game Factor** (receiver): MOW800
- **MSI** (receiver): Versa Pro Wireless, Versa 300 Elite Wireless, Versa Wireless MLG Edition, Versa 300 Wireless 8K, Versa Wireless 8K Draco Epic Edition, Clutch GM31 Lightweight Wireless, Clutch GM41 Lightweight Wireless, Clutch GM41 Lightweight Wireless STALKER 2 Edition, Clutch GM51 Lightweight Wireless
- **Lenovo** (receiver): Legion M600, Legion M600s, Legion M600s Qi
- **SCYROX** (receiver): V6, V6S, V8S, V12L, V12L-U, V12M, V12M-U
- **Rapoo** (receiver): B10, C10-L, C10-M, M30 Smart, M180, M180 Silent, M360 Smart, MT550, MT560, MT750, MT760, MT760 Infinity, MT760 Mini, MT760 NL, MT760AI, V20 Pro 4K, V20W, V30 Pro 4K, V30W, V200 Pro, V200 Pro 4K, V200W, V300 Pro, V300 Pro 4K, V300W, V350W, VT0, VT0 4K, VT0 Air Max, VT0 Air Max Master V2, VT0 Max, VT0 Max Master, VT0 Mini, VT0 Mini 4K, VT0 Pro 4K, VT1, VT1 Air Max, VT1 Max, VT1 Pro, VT1 Pro Max, VT1S Max V2, VT1S V2, VT2, VT2 Air Max Master V2, VT2 Max, VT2 Max V2, VT2 Pro, VT2 Pro 4K, VT2 V2, VT2K Max, VT2S Max V2, VT2S V2, VT3, VT3 Air Max V2, VT3 Max, VT3 Max Master V2, VT3 Max V2, VT3 Pro, VT3 Pro Max, VT3 Pro V2, VT3 V2, VT3S, VT3S 4K, VT3S Air Max, VT3S Air Max Master V2, VT3S Air Max V2, VT3S Max, VT3S Max Master, VT3S Max Master V2, VT3S Max V2, VT3S Pro V2, VT3S V2, VT4 Max V2, VT4 V2, VT6, VT6 Max, VT7, VT7 Air Max V2, VT7 Max, VT7 Max Master V2, VT7 Max V2, VT7 Pro V2, VT7 Ultra NL, VT7 V2, VT7S Air Max V2, VT7S Max Master V2, VT7S Max V2, VT7S Pro V2, VT7S V2, VT7SE, VT8 Max V2, VT8 V2, VT9, VT9 4K, VT9 Air, VT9 Air Lite, VT9 Air Lite 4K, VT9 Air Max V2, VT9 Max, VT9 Max Master V2, VT9 Max V2, VT9 Pro, VT9 Pro 4K, VT9 Pro Mini, VT9 Pro Mini 4K, VT9 Pro V2, VT9 V2, VT9S, VT9S 4K, VT9S Air Max V2, VT9S Max Master V2, VT9S Max V2, VT9S Pro V2, VT9S V2, VT350 Pro, VT350S, VT950 Pro, VT950 Pro 4K, VT960 Pro, VT960 Pro 4K

</details>

<details>
<summary><b>Keyboards</b></summary>

- **Logitech** (receiver or Bluetooth): G915 Lightspeed, G915 TKL, G915 X, G913 Lightspeed, G913 TKL, G715, PRO X 60, MX Keys, MX Keys S, MX Keys Mini, MX Mechanical, MX Mechanical Mini, Craft, Ergo K860, Wave Keys, POP Keys, K380, K780 Multi-Device, K800, K400 Plus, K360, G613 Lightspeed, MK540 Advanced, MK710, EX110, S510, K550, EX100, MK300, N545 (number pad), K340, MK700, K350, MK320, K520, K270, K230, K400, MK270, K830, K375s, K470
- **Razer** (receiver or Bluetooth): BlackWidow V3 Pro, BlackWidow V3 Mini HyperSpeed, BlackWidow V4 Mini HyperSpeed, BlackWidow V4 TKL HyperSpeed, DeathStalker V2 Pro, DeathStalker V2 Pro TKL, Joro
- **Corsair** (receiver): K57 RGB Wireless, K63 Wireless, K100 RGB Air Wireless, K70 Core RGB TKL Wireless, K70 RGB Pro Mini Wireless, K65 Plus Wireless, MAKR 75 Wireless, MAKR PRO 75
- **ASUS** (receiver): ROG Azoth, ROG Azoth Extreme, ROG Azoth X, ROG Strix Scope II 96 Wireless, ROG Strix Scope II 96 RX Wireless, ROG Strix Scope RX TKL Wireless Deluxe, ROG Falchion, ROG Falchion RX Low Profile
- **MonsGeek** (receiver): M1 V5 HE, M1 V5 TMR
- **ATK** (receiver): A87 Pro, A98, S87, V100, V100 Pro, YOGO Q75, YOGO 75, YOGO 75 Pro, Z87, S99, TV88, TV99, TV108
- **VGN** (receiver): S87, V87, V87 Pro, V98 Pro, V98 Pro V2
- **VXE** (receiver): VXE75, VXE75 V2, V75 Pro, M75A
- **Attack Shark** (receiver): K86, X86
- **AULA** (receiver): F75, F87, F87 Pro (first revision), F99 Pro
- **MCHOSE** (receiver): G75 PRO
- **Womier** (receiver): 75 TMR
- **MSI** (receiver): Strike Pro Wireless, Strike 700 Wireless 8K HE
- **HyperX** (receiver): Alloy Rise 75 Wireless
- **CHERRY** (receiver): MX Board 2.0S, MX Board 2.0S Pro, MX Board 3.0S, MX Board 3.0S Pro, MX Board 8.2 TKL, MX Board 8.3 TKL, MX Board 10.1, MX LP 2.1 Compact, MX LP 6.1 Compact, K63W Pro, PIXIU 75, PIXIU 98, PIXIU 99
- **Rapoo** (receiver): A67, A83, A83 Air, E9950L, G67, K67, R67, V700DIY-75, V700DIY-87, V700DIY-98, X80

</details>

This list is given in good faith but is not a guarantee: a firmware, a hardware revision or a manufacturer driver can change what a device reports.

## Your device is not read?

Open a [device request](../../issues/new/choose). The most useful details:

1. The exact model, and how it is connected (USB, receiver or Bluetooth).
2. Its hardware IDs: Device Manager › your device › Properties › Details › Hardware Ids. The lines look like `HID\VID_xxxx&PID_xxxx`.
3. What the app shows: nothing, a grey icon or a "?".

With anonymous diagnostics left on in the app, the same technical sheet is sent automatically (model and technical identifiers, never personal data). Every update widens compatibility.

## Download and price

- **Windows 10 and 11 (x64).** The installer is about 60 MB, with everything bundled (.NET included).
- **€7.89, one-time purchase.** Lifetime license for one PC at a time, no subscription. The license can move to a new PC once every 15 days.
- Get it on **[batteryonpc.com](https://batteryonpc.com)**. Payment by Stripe; the download link arrives right after payment.

## Privacy

Battery reading happens on your PC, with no account and no tracking. The app goes online only to activate and check its license, look for updates and, unless you turn it off, send anonymous device reports (model and technical identifiers, never personal data) that help extend compatibility.

## FAQ

**Does it work with DS4Windows and Steam?**
Yes. Reading is passive, so it never fights them for the controller. See [Using BatteryOnPC alongside DS4Windows](https://batteryonpc.com/guides/use-batteryonpc-with-ds4windows).

**Does it add input lag?**
No. With PlayStation, Xbox and Nintendo controllers the app only listens: it never sends them a command.

**Do I still need G HUB, Synapse or iCUE?**
Not for the battery of the devices in the list: BatteryOnPC reads the level itself. Keep the suite if you rely on its lighting, equalizer or firmware updates. More in [mouse and headset battery without G HUB, Synapse or iCUE](https://batteryonpc.com/articles/battery-without-g-hub-synapse-icue).

**My headset appears twice in the list.**
That is normal: a gaming headset often shows up twice in Windows ("Game" and "Chat"), and only one of the two carries the battery level. Add that one.

**Why only four steps for my Xbox controller?**
XInput, the Windows route for Xbox controllers, reports four levels (empty, low, medium, full). The gain is the permanent icon and the warning, not extra precision.

**How does it compare with Windows, Steam or DS4Windows?**
Side by side here: [every way to check a controller battery on PC, compared](https://batteryonpc.com/articles/controller-battery-pc-methods-compared).

**Is it open source?**
No. This repository holds the documentation, the changelog and the issue tracker. BatteryOnPC is made by an independent developer in France.

**Mac, Linux, Steam Deck?**
Windows 10 and 11 only.

## Support

- Bug or device request: [open an issue](../../issues/new/choose).
- License, payment or anything private: contact@batteryonpc.com. Never post your license key or purchase email in a public issue.
