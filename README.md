# Alexa Voice-Controlled LED Scene System 🎙️💡

![MCU](https://img.shields.io/badge/MCU-ESP32--S3-blue)
![Voice](https://img.shields.io/badge/voice-Amazon%20Alexa-00caff)
![Cloud](https://img.shields.io/badge/cloud-SinricPro-orange)
![IDE](https://img.shields.io/badge/IDE-Arduino%20IDE%202-teal)
![License](https://img.shields.io/badge/license-MIT-green)

Control 4 LEDs in smart scenes using Amazon Alexa voice commands, an ESP32-S3 and the SinricPro cloud bridge.

> "Alexa, turn on Party Mode" → the LEDs chase in sequence

## Table of contents

1. [Demo videos](#demo-videos)
2. [Scenes](#scenes)
3. [How it works](#how-it-works)
4. [Hardware](#hardware)
5. [Wiring](#wiring)
6. [Software setup](#software-setup)
7. [Alexa setup](#alexa-setup)
8. [Troubleshooting](#troubleshooting)
9. [Tech stack](#tech-stack)
10. [Repository structure](#repository-structure)
11. [Future upgrades](#future-upgrades)
12. [Authors](#authors)
13. [License](#license)

## Demo videos

| Scene | Video |
|---|---|
| All Lights | [Watch](https://github.com/Anuva01/alexa-led-scene-controller/blob/main/all%20lights.mp4) |
| Movie Mode | [Watch](https://github.com/Anuva01/alexa-led-scene-controller/blob/main/movie%20mode.mp4) |
| Party Mode (chase) | [Watch](https://github.com/Anuva01/alexa-led-scene-controller/blob/main/party%20mode%20.mp4) |

## Scenes

| Voice command | What happens |
|---|---|
| "Alexa, turn on All Lights" | All 4 LEDs ON |
| "Alexa, turn off All Lights" | All 4 LEDs OFF |
| "Alexa, turn on Movie Mode" | LED1 + LED4 only (ambient) |
| "Alexa, turn on Party Mode" | LEDs chase one by one |
| "Alexa, turn off Party Mode" | All LEDs OFF |

## How it works

```mermaid
flowchart LR
    A["Alexa (voice command)"] --> B["SinricPro cloud"]
    B --> C["ESP32-S3 (WiFi, WebSocket)"]
    C --> D["4 LEDs (GPIO 5, 6, 9, 10)"]
```

Each scene is a **Switch** device in SinricPro. When you speak a command, Alexa sends it to the SinricPro cloud, and the cloud passes it to the ESP32-S3 over a WebSocket connection. The ESP32-S3 then sets the LED pattern for that scene.

## Hardware

| Part | Cost |
|---|---|
| ESP32-S3 Dev Board | ₹1100 |
| LEDs x4 (any colour) | ₹20 |
| 220Ω resistors x4 | ₹10 |
| Jumper wires | ₹50 |
| Breadboard | ₹80 |
| **Total** | **about ₹1260** |

## Wiring

| ESP32-S3 pin | Component |
|---|---|
| GPIO 5 | 220Ω → LED1 anode |
| GPIO 6 | 220Ω → LED2 anode |
| GPIO 9 | 220Ω → LED3 anode |
| GPIO 10 | 220Ω → LED4 anode |
| GND | All LED cathodes (shared rail) |

### Build photo

![ESP32-S3 on a breadboard with LEDs and 220 ohm resistors](docs/images/breadboard_setup.jpg)

## Software setup

### 1. Install Arduino IDE 2
Download it from [arduino.cc/en/software](https://www.arduino.cc/en/software).

### 2. Add ESP32 board support
**File → Preferences → Additional boards manager URLs**, then add:

```
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

Then open **Tools → Board → Boards Manager**, search for **esp32** (by Espressif Systems) and install it.

### 3. Install libraries
**Tools → Manage Libraries**, then install:

- **SinricPro** by Boris Jaeger (install all dependencies when asked)

### 4. SinricPro setup
1. Sign up free at [sinric.pro](https://sinric.pro).
2. Create 3 **Switch** devices: **All Lights**, **Movie Mode**, **Party Mode**.
3. Copy the **App Key**, **App Secret** and all 3 **Device IDs**.

### 5. Configure credentials
1. Copy the `credentials.h` template and fill in your values (WiFi name and password, SinricPro App Key, App Secret and the 3 Device IDs).
2. **Never commit the filled version.** `credentials.h` is listed in `.gitignore` so Git will skip it.

### 6. Upload
1. Select the board: **ESP32S3 Dev Module**.
2. Hold **BOOT**, press **RST**, release **BOOT**, then click **Upload**.
3. Press **RST** after the upload completes.

## Alexa setup

1. Open the Alexa app → **More → Skills & Games**.
2. Search for **SinricPro** and enable the skill.
3. Sign in with your SinricPro account.
4. All 3 scenes appear automatically in Alexa.

## Troubleshooting

- **Upload fails or the board is not found:** hold **BOOT**, press **RST**, release **BOOT**, and upload again. Try a different USB cable, since some cables only charge.
- **Board does not run after upload:** press **RST** once the upload finishes.
- **Alexa says the device is not responding:** check that the ESP32-S3 is powered and connected to WiFi (the ESP32 uses a **2.4 GHz** network, not 5 GHz), and that the device shows as online in the SinricPro dashboard.
- **Alexa cannot find the devices:** make sure the SinricPro skill is enabled and linked, then say "Alexa, discover devices".
- **Nothing happens but the device is online:** check that the 3 Device IDs in `credentials.h` match the ones in your SinricPro dashboard exactly.
- **An LED never lights:** check its direction (the longer leg is the anode and goes toward the resistor and GPIO pin) and that all cathodes share the GND rail.

## Tech stack

- **Hardware:** ESP32-S3
- **Cloud:** SinricPro WebSocket bridge
- **Voice:** Amazon Alexa
- **Protocol:** WiFi, WebSocket
- **IDE:** Arduino IDE 2

## Repository structure

```
alexa-led-scene-controller/
├── <sketch>.ino          # the Arduino sketch
├── credentials.h         # your private keys (NOT committed, listed in .gitignore)
├── docs/images/          # photos of the build
├── all lights.mp4        # demo videos
├── movie mode.mp4
├── party mode .mp4
├── .github/
│   ├── ISSUE_TEMPLATE/bug_report.md
│   └── pull_request_template.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
└── README.md
```

## Future upgrades

- [ ] Add a relay module to control a real AC lamp
- [ ] RGB LED color control by voice
- [ ] DHT11 sensor: automatic scene based on temperature
- [ ] OTA firmware updates

## Authors

| Name | Field | Location | GitHub |
|---|---|---|---|
| Anuva | Electronics Engineering, Embedded Systems | Indore, India | [Anuva01](https://github.com/Anuva01) |
| Shweta Awasthi | Electronics Engineering, Embedded Systems | Indore, India | [shwetaawasthi08](https://github.com/shwetaawasthi08) |

## License

Released under the [MIT License](LICENSE).
