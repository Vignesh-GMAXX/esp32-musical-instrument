# ESP32 Musical Instrument

A 14-key digital instrument built on the ESP32, plus a Wi-Fi "song guide" that lights an LED above each key to teach simple melodies.

| Sketch | What it does |
|---|---|
| [`esp32_multi_mode_instrument`](esp32_multi_mode_instrument/esp32_multi_mode_instrument.ino) | Real-time audio synthesis over I²S with five instrument modes (Flute, Piano, Guitar, Bell, Drums), an SSD1306 OLED, volume and power buttons |
| [`esp32_led_guide_v5`](esp32_led_guide_v5/esp32_led_guide_v5.ino) | Hosts a web page on the ESP32; pick a song on your phone and the 14 LEDs show which key to press next |

The two sketches run on two separate ESP32 boards and share the same 14-key layout (C4 to C6).

---

## 1. Multi-mode instrument

### How it works

- **No stored audio.** Every sample is synthesised on the fly at 44.1 kHz from sine waves, harmonics, noise, envelopes, simple filters and soft clipping, then streamed over I²S to a MAX98357A amplifier that drives the speaker.
- **Five modes**, cycled by the mode button: Flute → Piano → Guitar → Bell → Drums → Flute.
- **14 active-LOW key inputs** with internal pull-ups. In the melodic modes they play notes; in Drums mode they trigger 14 different drum voices.
- **Volume** 0–10 in software (scales the samples before I²S); 0 is silence.
- **Power button** stops all sounds, sends silence, blanks the OLED and ignores input until pressed again.
- **OLED** shows the current instrument, volume level and bar, and the last key or drum pad played.

### Key mapping

| Key | GPIO | Note | Frequency | Drum voice |
|---:|---:|---|---:|---|
| 1 | 4 | C4 | 261.63 Hz | Kick |
| 2 | 5 | D4 | 293.66 Hz | Snare |
| 3 | 6 | E4 | 329.63 Hz | Closed hat |
| 4 | 7 | F4 | 349.23 Hz | Clap |
| 5 | 8 | G4 | 392.00 Hz | Mid tom |
| 6 | 9 | A4 | 440.00 Hz | Low tom |
| 7 | 10 | B4 | 493.88 Hz | High tom |
| 8 | 11 | C5 | 523.25 Hz | Rimshot |
| 9 | 12 | D5 | 587.33 Hz | Crash |
| 10 | 13 | E5 | 659.25 Hz | Ride |
| 11 | 14 | F5 | 698.46 Hz | Cowbell |
| 12 | 15 | G5 | 783.99 Hz | Open hat |
| 13 | 21 | A5 | 880.00 Hz | Tambourine |
| 14 | 38 | C6 | 1046.50 Hz | Shaker |

Each key input should pull its GPIO to GND when pressed or touched.

### Wiring

**MAX98357A I²S amplifier**

| MAX98357A | ESP32 |
|---|---|
| DIN | GPIO16 |
| BCLK | GPIO18 |
| LRC / WS | GPIO17 |
| VIN | 5 V or 3.3 V |
| GND | GND |
| SD | 3.3 V (or per your module) |
| Speaker + / − | Speaker terminals |

**SSD1306 OLED, 128×64, I²C address `0x3C`**

| OLED | ESP32 |
|---|---|
| VCC | 3.3 V |
| GND | GND |
| SDA | GPIO25 |
| SCL | GPIO26 |

**Buttons** (each between the GPIO and GND; no external pull-ups needed)

| Button | GPIO |
|---|---|
| Instrument / mode | 23 |
| On / off | 27 |
| Volume up | 32 |
| Volume down | 33 |

All grounds (ESP32, amplifier, OLED, keys, buttons) must be common.

> **Pin caveats.** On many classic ESP32 boards GPIO6–GPIO11 are wired to the SPI flash, so using them for keys can break booting or uploading; if that happens, move those keys to free GPIOs and edit the `sensorPins` array. GPIO38 is input-only and may lack an internal pull-up on some variants; add an external pull-up to 3.3 V if key 14 is unreliable.

### Libraries

Install from the Arduino Library Manager:

- Adafruit GFX Library
- Adafruit SSD1306

`driver/i2s.h`, `Wire.h` and `WiFi.h` come with the ESP32 Arduino core.

---

## 2. LED song guide (Wi-Fi)

### How it works

The ESP32 joins your Wi-Fi network (or phone hotspot) and serves a small web app. Open the board's IP address in a browser, choose a song and press Play; the LED above each key lights in time to show which key to press.

Songs included: Jingle Bells, Happy Birthday, Twinkle Twinkle Little Star, Mary Had a Little Lamb, Ode to Joy.

### Wiring

Each LED: anode → 220 Ω resistor → GPIO; cathode → GND. Written for a standard 38-pin ESP32 DevKit.

| LED / key | Note | GPIO |
|---:|---|---:|
| 1 | C4 | 13 |
| 2 | D4 | 12 |
| 3 | E4 | 14 |
| 4 | F4 | 27 |
| 5 | G4 | 26 |
| 6 | A4 | 25 |
| 7 | B4 | 33 |
| 8 | C5 | 32 |
| 9 | D5 | 23 |
| 10 | E5 | 22 |
| 11 | F5 | 21 |
| 12 | G5 | 19 |
| 13 | A5 | 5 |
| 14 | C6 | 18 |

### Setup

1. Open `esp32_led_guide_v5/esp32_led_guide_v5.ino` and set your network:
   ```cpp
   const char* WIFI_SSID     = "YOUR_WIFI_SSID";
   const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
   ```
2. Upload, then open the Serial Monitor at **115200 baud** and wait for the line `IP: 192.168.x.x`.
3. Open that address on a phone or laptop on the same network.

If Wi-Fi fails to connect, the sketch keeps running without web control.

### Web API

| Endpoint | Action |
|---|---|
| `GET /` | Web app page |
| `GET /play` | Start or resume the current song |
| `GET /pause` | Pause |
| `GET /next` | Skip to the next song and play it |
| `GET /song?i=N` | Select song `N` (0–4) and play it |
| `GET /status` | Current state as JSON |

---

## Building and uploading

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and the **esp32** board package (Boards Manager → "esp32 by Espressif Systems").
2. Install the libraries listed above (instrument only).
3. **File → Open** the `.ino` inside the sketch's folder, pick your ESP32 board and port, and click **Upload**.

With `arduino-cli`:

```bash
arduino-cli core install esp32:esp32
arduino-cli lib install "Adafruit GFX Library" "Adafruit SSD1306"
arduino-cli compile --fqbn esp32:esp32:esp32 esp32_multi_mode_instrument
arduino-cli upload  --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 esp32_multi_mode_instrument
```

Change the `--fqbn` to match your board (for example `esp32:esp32:esp32s3`).

## Repository layout

```
esp32-musical-instrument/
├── esp32_multi_mode_instrument/
│   └── esp32_multi_mode_instrument.ino   # synthesiser + OLED + buttons
└── esp32_led_guide_v5/
    └── esp32_led_guide_v5.ino            # Wi-Fi LED song guide
```
