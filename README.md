<div align="center">

<img src="assets/hero.svg" alt="HomeOS — Local-first, AI-ready smart home operating system" width="100%" />

<br />

[![ESP32](https://img.shields.io/badge/ESP32-Firmware-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/en/products/socs/esp32)
[![C++](https://img.shields.io/badge/C%2B%2B-Firmware-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Kotlin](https://img.shields.io/badge/Kotlin-Android_App-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Version](https://img.shields.io/badge/Version-2.2_LTS-2DD4BF?style=for-the-badge)](#current-release)
[![Local First](https://img.shields.io/badge/Local--First-No_Cloud_Needed-22D3EE?style=for-the-badge)](#why-homeos)

**HomeOS is a local-first, AI-ready smart-home operating system** built around
ESP32 room controllers and an Android app. Your lights and appliances are
controlled over your own Wi-Fi network — fast, private, and still working
even when the internet goes down.

[Features](#features) · [How it works](#how-it-works) · [Getting started](#getting-started) ·
[API reference](#api-reference) · [Hardware](#hardware) · [Roadmap](#roadmap)

</div>

---

## Why HomeOS

Most smart-home products stop working the moment the cloud or your internet
connection does. HomeOS takes the opposite approach:

- **Local-first** — the Android app talks directly to the ESP32 controller on
  your home network. No cloud account sits in the middle of core control.
- **Physical switches always work** — wall switches and app control stay in
  sync, so the room never depends on a phone.
- **Remembers its state** — relay states are saved on the device and restored
  after a power cut.
- **AI-ready architecture** — a clean local API and device discovery lay the
  foundation for automation and AI features on top.

## Features

| Feature | Details |
| --- | --- |
| **6 relay outputs** | Control up to six lights / appliances per room controller |
| **6 physical switch inputs** | Debounced wall-switch control that stays in sync with the app |
| **State memory** | Relay states persist in flash (`Preferences`) and restore after power loss |
| **HTTP API** | Simple REST-style endpoints for control, status and device info |
| **UDP discovery** | Devices answer `DISCOVER_HOMEOS` broadcasts on port `4210`, so apps can find them automatically |
| **mDNS** | Reach the controller at `http://homeos.local` without remembering its IP |
| **Wi-Fi auto-reconnect** | The controller keeps trying to rejoin your network and shows status on its LED |
| **Device diagnostics** | `/info` reports version, device ID, IP, signal strength, uptime and free RAM |
| **Android app** | Kotlin + Jetpack Compose app with one-tap ON/OFF control for all six relays |

## How it works

<div align="center">
  <img src="assets/architecture.svg" alt="HomeOS architecture: Android app to ESP32 controller over the local network" width="100%" />
</div>

<br />

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/app-preview.svg" alt="HomeOS Android app preview (illustrative)" width="82%" />
      <br /><sub><b>Android app</b> — illustrative preview of the 6-relay control screen</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/controller.svg" alt="HomeOS ESP32 room controller illustration" width="100%" />
      <br /><sub><b>ESP32 room controller</b> — illustrative diagram, not a wiring guide</sub>
    </td>
  </tr>
</table>

1. The **ESP32 room controller** joins your Wi-Fi network and starts its local
   HTTP server, UDP discovery listener and mDNS name (`homeos.local`).
2. The **Android app** sends simple HTTP requests such as `/r1on` and `/r1off`
   to switch relays.
3. **Wall switches** toggle the same relays directly on the device, so manual
   and app control never fight each other.
4. Every change is **saved to flash**, so the room comes back exactly as you
   left it after a power cut.

## Current release

**ESP32 Room Controller v2.2 LTS** — the current firmware lives in
[`01_Firmware/ESP32_Room_Controller_V2.2_LTS`](01_Firmware/ESP32_Room_Controller_V2.2_LTS).
The earlier stable v1.0 firmware and the Android app source are kept under
[`Firmware/`](Firmware) for reference.

## Getting started

### 1. Flash the firmware

1. Open `01_Firmware/ESP32_Room_Controller_V2.2_LTS/src/main.cpp` in the
   Arduino IDE or PlatformIO with ESP32 board support installed.
2. Set **your own** Wi-Fi name and password in the `ssid` / `password` values
   near the top of the file. Never publish real credentials in a public repo.
3. Select your ESP32 board and upload the firmware.
4. Open the serial monitor at `115200` baud — the controller prints its IP
   address once it joins your network.
5. Visit `http://homeos.local/` (or the printed IP) — you should see
   `HomeOS V2.2 Online`.

### 2. Run the Android app

- The app source is in
  [`Firmware/ESP32_Room_Controller_V1/Android/HomeOS_App_V0.1`](Firmware/ESP32_Room_Controller_V1/Android/HomeOS_App_V0.1)
  (Kotlin + Jetpack Compose) — open it in Android Studio and run it on your phone.
- A ready-to-try preview build is also included in this repository: extract
  the preview archive with your file manager and install the APK inside.
  Only install APKs from sources you trust.

### 3. Control your room

Use the app buttons, your wall switches, or call the API directly:

```bash
curl http://homeos.local/r1on     # Relay 1 ON
curl http://homeos.local/r1off    # Relay 1 OFF
curl http://homeos.local/status   # All relay states as JSON
curl http://homeos.local/info     # Device diagnostics as JSON
```

## API reference

Base address: `http://homeos.local` (or the controller's local IP).

| Endpoint | Method | Response |
| --- | --- | --- |
| `/` | `GET` | Plain-text online message |
| `/status` | `GET` | JSON with `relay1` … `relay6` boolean states |
| `/info` | `GET` | JSON: device, version, ID, name, IP, RSSI, uptime, free RAM |
| `/r1on` … `/r6on` | `GET` | Switches the relay ON, returns `ON` |
| `/r1off` … `/r6off` | `GET` | Switches the relay OFF, returns `OFF` |

**Discovery:** send the UDP broadcast message `DISCOVER_HOMEOS` to port
`4210`; each controller replies with its device ID and IP address as JSON.

> **Security note:** the local API currently has no authentication, by design
> for a trusted home network. Keep controllers on your private LAN, change
> the default Wi-Fi credentials in the firmware before use, and do not expose
> the controller directly to the internet.

## Hardware

| Function | ESP32 GPIO |
| --- | --- |
| Relay 1 – 6 | `23, 22, 21, 19, 18, 5` |
| Wall switch 1 – 6 | `32, 33, 27, 14, 12, 13` |
| Status LED | `2` |

> ⚠️ **Safety first:** relays switching mains electricity can be dangerous.
> Use properly rated, isolated relay modules, keep mains wiring enclosed,
> and get qualified help if you are unsure. The diagrams in this README are
> illustrations, not wiring instructions.

## Repository structure

```text
HomeOS/
├── assets/                     # README images and diagrams
├── 01_Firmware/
│   └── ESP32_Room_Controller_V2.2_LTS/
│       └── src/main.cpp        # Current v2.2 LTS firmware
├── Firmware/
│   └── ESP32_Room_Controller_V1/
│       ├── Firmware/           # Stable v1.0 ESP32 firmware (.ino)
│       └── Android/            # Android app source (Kotlin / Compose)
└── README.md
```

## Roadmap

Planned directions for HomeOS — ideas in progress, not yet released:

- [ ] Multi-room support with several controllers in one app
- [ ] Named devices and rooms instead of Relay 1–6
- [ ] Scenes and schedules (for example, "Movie night" or "Good morning")
- [ ] Smarter automation rules, then AI-assisted suggestions on top of the local API
- [ ] A cleaner project layout with tagged releases and pre-built firmware

## Author

Built by **[Adhyayan](https://github.com/dk6393416-code)** — embedded systems,
Android and AI-ready smart-home experiments.

If you find HomeOS interesting, a ⭐ on the repository genuinely helps and
motivates the next release.

## License

No license has been added yet. Please ask the author before reusing this
code in your own project.
