# TIGA: A Wrist-Worn Health Tracker for Older Adults (Breadboard Architecture)
### Breadboard architecture: the pre-PCB prototype (Proto 5, firmware v8)

Christine Pamela · Selangor, Malaysia · November 2026
Status: living document. New sections are added as the build grows. Revision log at the end.

---

## Abstract

TIGA is a wrist-worn tracker that reads heart rate, blood oxygen, motion, pressure and location, and sends them to a phone app that family can watch. It is built first for one person, a 67-year-old woman with diabetes. This paper describes the breadboard prototype that exists today: what it is for, how each part works, how the parts are wired, what the firmware and app do, what has been verified and what has not, and what must change before a printed circuit board (PCB). It is written so that someone with the parts and this document can build the same prototype from scratch.

TIGA does not measure glucose. It is not a medical device.

## 1. Purpose

The wearer should feel capable and calm. The family should feel reassured without having to ask. That means the watch shows the time and the major readings at a glance, raises an alert on a fall or a sustained abnormal heart rate, and keeps a record the wearer can show a doctor. The design rules are in `../design.md`. This paper covers how the machine works.

The watch works as a digital watch on its own, but it is meant to be paired with the phone app. The phone holds the history, the reports and the family alerts. The watch holds the sensors.

## 2. System overview

Three parts, one direction of data.

```
 sensors ──I²C/UART/ADC──▶ ESP32-S3 firmware ──BLE notify, 1 Hz──▶ phone PWA ──▶ reports, Telegram alerts
                               │
                               ├─ screen, buttons, buzzer, vibration motor
                               └─ on-board log (flash) and snapshot (NVS)
```

1. **The watch** reads sensors, decides what is happening (worn, still, a possible fall, a heart rate alarm), shows it, and logs it.
2. **The link** is Bluetooth Low Energy. The watch sends one 20-byte packet per second. The phone does not control the watch yet.
3. **The phone app** is a single-file progressive web app. It stores five-minute summaries, draws the views, builds reports, and sends Telegram messages to family.

Nothing goes through a cloud server owned by TIGA. The Telegram bot token and chat ID live on the phone only.

## 3. Hardware

| Part | Role | Notes |
|---|---|---|
| LilyGO T-Display-S3 | Brain, screen, USB-C, battery charger | ESP32-S3R8, 16 MB flash, 1.9" 170×320 ST7789 |
| MPU6050 | Accelerometer and gyro: steps, stillness, falls | I²C 0x68, AD0 to GND |
| BMP280 | Air pressure: altitude, floors | I²C 0x76, SDO to GND, CSB to 3V3 |
| MAX30102 | Optical pulse: heart rate, SpO2, worn detection | I²C 0x57, INT unused |
| NEO-6M | GPS position | UART, not I²C |
| LM393 piezo module | Tap and knock detection | analog out A0 |
| 2 tactile buttons | Scroll and select | active-low |
| Passive buzzer | Audible alert | driven with tone() |
| Vibration motor | Silent alert | switched by a 2N2222 |
| 3.7 V 1000 mAh LiPo | Power | slide switch on the positive lead |

How each sensor works, in one line each:

- **MPU6050** measures acceleration on three axes. Steps are peaks in the acceleration magnitude. A fall is a spike followed by stillness. Stable means little movement for a while.
- **BMP280** measures air pressure. Pressure falls about 12 Pa per metre of climb, so a change in pressure gives a change in height, and a run of changes gives floors.
- **MAX30102** shines red and infrared light into the finger or wrist and measures how much comes back. Each heartbeat pulses the blood volume, so the infrared signal ripples at the pulse rate. Oxygenated and deoxygenated blood absorb red and infrared differently, and the ratio of the two gives SpO2.
- **NEO-6M** listens to satellites and reports position, time and satellite count. It needs sky. Indoors it usually has no fix.
- **Piezo** produces a voltage when it is flexed. A tap is a short spike.

## 4. Connections

![Signal wiring](proto3-schematic.svg)

**Figure 1.** Signal wiring. Source: `proto3-schematic.svg`.

### 4.1 Pins

| Function | GPIO | Notes |
|---|---|---|
| I²C SDA | 18 | shared by MPU6050, BMP280, MAX30102, 100 kHz |
| I²C SCL | 17 | shared |
| GPS TX to module RX | 43 | cross-over: watch TX goes to GPS RX |
| GPS RX from module TX | 44 | |
| Piezo A0 | 01 | ADC1 channel 0 |
| BTN1 (scroll) | 21 | hold 3 s: sleep. Also the wake pin |
| BTN2 (select) | 16 | hold 3 s: session reset. Both together: export |
| Buzzer | 13 | through 100 Ω |
| Vibration motor | 12 | through 1 kΩ to the 2N2222 base |
| LCD power | 15 | must be HIGH when running on battery |
| Backlight | 38 | HIGH is on |
| Battery sense | 04 | internal divider, ADC |

Older notes in the repo give the piezo as GPIO02. The firmware uses GPIO01 (`#define PIEZO_PIN 1`). GPIO01 is correct.

### 4.2 Motor driver

The motor draws more current than a pin can give, so a transistor switches it. GPIO12 goes through 1 kΩ to the base of a 2N2222. The motor's positive lead goes to 3V3, its negative lead to the collector, and the emitter to GND. A 1N4148 diode sits across the motor with its banded end on the positive side. It absorbs the voltage spike when the motor switches off. Without it the spike can damage the transistor or reset the board. With the flat side facing you, the 2N2222 pins read E, B, C from left to right.

### 4.3 Power

The LiPo plugs into the T-Display's battery connector. A slide switch sits in the positive lead only, so it cuts the battery while USB still charges the cell. The rail measures 3.24 V. Each I²C sensor has a 0.1 µF capacitor at its power pins, and a 100 µF capacitor sits near the MAX30102, whose LEDs draw pulsed current.

### 4.4 Rules for the wiring

- Run all three I²C sensors on the same two wires. Their addresses differ, so they do not collide.
- Keep sensor wires short. Long breadboard wires caused one I²C lockup.
- The dev board has no I²C pull-up resistors. The breakout boards are assumed to carry them. This has not been measured. A PCB must add 4.7 kΩ pull-ups explicitly.
- The GPS cross-over trips people up. Watch TX goes to GPS RX, and watch RX goes to GPS TX.

## 5. Firmware

Firmware v8 lives in `proto5/`. It is an Arduino sketch plus four headers.

| File | Job |
|---|---|
| `tiga_main_v8.ino` | Setup, sensor loops, screen, alarms, serial output |
| `tiga_ble.h` | BLE service and the 20-byte packet |
| `tiga_log.h` | CSV log in flash (FFat), one row every 10 s |
| `tiga_persist.h` | Snapshot to NVS every 60 s, dumped at boot |
| `tiga_secrets.h` | WiFi name and password. Never committed. Copy from `tiga_secrets.example.h` |

### 5.1 Behaviour

- **Boot.** WiFi connects once to fetch the time over NTP, then switches off. After that, time comes from the on-chip clock.
- **Heart rate.** The MAX30102 FIFO is drained at 100 Hz. Beats are found with SparkFun's `checkForBeat`. The sensor's built-in averaging is off (`sampleAverage = 1`) because setting it to 4 stopped beat detection.
- **Worn.** The watch counts as worn when the infrared level stays above 20000 for 3 seconds.
- **SpO2.** Computed as 110 − 25R over a window of 400 samples, re-evaluated every 100 samples. R is the red-to-infrared ratio. This is a rough linear approximation and is not calibrated.
- **Heart rate alarm.** A time-based emergency after 15 seconds of abnormal rate.
- **Falls.** A suspected fall is logged as `[FALL?]` and counted.
- **Serial.** A text summary plus one `[JSON]` line every 5 seconds.
- **Storage.** The flash log can be dumped over USB by sending `d` on the serial port. The NVS snapshot is printed at boot.

### 5.2 Build settings

- Board: LilyGo T-Display-S3. USB CDC On Boot: Enabled.
- Partition scheme: "16M Flash (3MB APP/9.9MB FATFS)". The log uses FFat, not LittleFS.
- ESP32 Arduino core 3.3.x.
- Libraries: SparkFun MAX3010x 1.1.2, TinyGPSPlus, Adafruit BMP280, MPU6050 (Electronic Cats), TFT_eSPI with the T-Display-S3 setup.

### 5.3 The BLE packet

Device name `TIGA-1`. Service `4fafc201-1fb5-459e-8fcc-c5c9c331914b`. Characteristic `beb5483e-36e1-4688-b7f5-ea07361b26a8`. One notification per second, 20 bytes.

| Byte | Field |
|---|---|
| 0 | Heart rate |
| 1 | SpO2 |
| 2 | SpO2 valid |
| 3–4 | Steps (u16) |
| 5–6 | Altitude × 10 (i16) |
| 7 | Floors |
| 8 | Battery % |
| 9 | Worn |
| 10 | Falls |
| 11 | Stable |
| 12 | GPS fix |
| 13 | Satellites |
| 14–15 | Pressure × 10 (u16) |
| 16 | Packet version (8) |
| 17–18 | Taps (u16) |
| 19 | Status bits: b0 MPU, b1 MAX, b2 BMP, b3 piezo, b4 flash log |

## 6. Phone app

The app is `app-pwa/v06/index.html`, one file of plain JavaScript with a manifest and a service worker. It runs in a browser and installs to the home screen.

- **Connection.** Web Bluetooth. Android and desktop use Chrome or Edge. iPhone has no Web Bluetooth in Safari, so it needs the Bluefy browser.
- **Data.** Every source (live Bluetooth, the USB log, CSV, demo mode) is turned into one record shape, `tiga/1`, so every view works on any source. History is kept as five-minute buckets in the browser's local storage. Demo data is never saved.
- **Alerts.** SOS is a two-second hold with a ten-second cancel window. Alerts go to a Telegram chat through the Bot API. Telegram answers `/update`, `/status` and `/hr` only while the app is open.
- **Reports.** CSV, Share, Email and Print.
- **Self-test.** 36 checks, shown two ways: a plain view for the wearer and a detailed view for the builder. Eight of them need firmware v8.1.
- **USB log.** Downloaded over Web Serial.

The v2 app does not yet follow `../design.md`. It is too large, too round and too colourful. Fixing that is the next task.

## 7. What is verified

| Item | State |
|---|---|
| v8 compiles, runs, shows readings | Verified |
| Flash log writes and dumps over USB | Verified |
| BLE connects from Bluefy to the app | Verified |
| Heart rate on a finger | Verified, but only on a finger, and spikes are not checked against a reference |
| Pressure, motion, GPS (outdoors) | Seen working |
| SpO2 | Plausible numbers, not calibrated |
| Heart rate on a wrist | Not tested |
| Fall detection on real falls | Not tested. Expected to miss some |
| Battery life | Not measured. Estimated 12–18 hours |
| Telegram alerts end to end | Works while the app is open |

## 8. Limits and risks

1. **Wrist signal.** A finger gives a strong optical signal. A wrist gives a much weaker one, and motion adds noise. Everything heart-related must be retested on the wrist.
2. **SpO2 is not calibrated.** Treat it as a trend, not a measurement.
3. **Falls.** The detector was tuned on deliberate drops, not real falls.
4. **Battery.** Always-on display and a 100 Hz sensor loop are expensive. The target is 24–48 hours.
5. **Breadboard.** Loose jumpers cause odd faults. One I²C lockup happened. Do not read a glitch as a design flaw before checking the wires.
6. **Alerts depend on the phone.** If the app is closed or the phone is out of range, nothing is sent.
7. **iPhone.** Bluetooth works only through Bluefy.
8. **Not medical.** TIGA does not measure glucose and must not be used to make treatment decisions.

## 9. Dos and don'ts

**Do**
- Set GPIO15 HIGH at start-up, or the screen stays dark on battery.
- Keep `tiga_secrets.h` out of git. It is listed in `.gitignore`.
- Put the slide switch on the positive lead only.
- Test on a wrist as soon as the case allows.
- Change a shared WiFi password if it was ever committed.

**Don't**
- Don't set MAX30102 `sampleAverage` above 1 without retesting heart rate.
- Don't power the motor from a GPIO pin.
- Don't leave out the flyback diode.
- Don't use LittleFS with this partition scheme.
- Don't put the Telegram token or chat ID in the repo.
- Don't trust SpO2 or fall results as clinical facts.

## 10. Building it from scratch

1. Install the Arduino IDE, the ESP32 core 3.3.x, and the libraries in 5.2.
2. Select the board and the partition scheme from 5.2. Turn on USB CDC On Boot.
3. Wire the three I²C sensors to GPIO18 and GPIO17, powered from 3V3 and GND, with a 0.1 µF capacitor at each.
4. Wire the GPS, piezo, buttons, buzzer and motor driver as in Figure 1 and section 4.
5. Connect the battery through the slide switch.
6. Copy `tiga_secrets.example.h` to `tiga_secrets.h` and fill in the WiFi name and password.
7. Open `proto5/tiga_main_v8.ino` and upload.
8. Open the serial monitor at the board's default speed. Check that each status bit in the summary is on.
9. Host `app-pwa/v06/` over HTTPS, open it in Chrome (or Bluefy on iPhone), and tap Connect.
10. Press a finger on the MAX30102. After about 3 seconds the watch counts as worn and heart rate appears.

## 11. Path to PCB

The breadboard proves the idea. A board must make it small, repeatable and reliable.

- **No LilyGO.** The T-Display-S3 is a dev board and too big for a wrist. The custom board carries the processor itself (an ESP32-S3 module), its own display, charger, battery gauge and sensors, all placed by us.
- **Display first.** The display size decides the board size and the watch face canvas. Faces are designed to that screen, and the screen is picked so the faces work. Target: a rectangle, smaller than the LilyGO and less square than a phone-style watch. Pixel size to be decided.

- **Form.** Rectangular (decided). About 35×40 mm or smaller, all surface-mount, with the battery and charger built in.
- **Electrical fixes.** Add 4.7 kΩ I²C pull-ups. Add a 10 kΩ and 0.1 µF filter on the piezo input. Add a battery fuel gauge instead of the crude voltage reading.
- **Battery.** Move from 1000 mAh to about 200–300 mAh so the watch is wearable. Re-measure runtime.
- **Charging.** USB-C at first. Wireless charging later.
- **Case.** 3D print first.
- **Sensor ideas for a later proto.** Light sensor (BH1750), contactless temperature (MLX90614), skin conductance. Humidity and O2 sensors are dropped.
- **Software later.** Over-the-air updates. Analog watch faces.
- **Order.** Ten boards first. Bare boards printed locally in Malaysia are under RM100 for ten. Assembly cost is not yet known. Prefer a vendor that prints and assembles in one order. Budget is open, so spend only where a test needs it.

Order of work: clean up the app, run hardware and software tests, draw the schematic and bill of materials in KiCad, choose a vendor, build a watch for testing with Agnes.

## 12. Revision log

| Date | Change |
|---|---|
| 2026-11-27 | First version. Covers Proto 5, firmware v8, PWA v2 (app-pwa/v06). |

## References

1. S. Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System*, 2008. Inspiration for the form of this paper.
2. LilyGO T-Display-S3 documentation.
3. Datasheets: MPU6050, BMP280, MAX30102, u-blox NEO-6M, LM393.
4. SparkFun MAX3010x library, `checkForBeat`.