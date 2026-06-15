# 🚫 ESP32-CAM No Parking Alert System

A low-cost, DIY surveillance solution built around the **$5 ESP32-CAM module** that detects unauthorized parking and sends real-time alerts.

---

## 📖 Overview

In today's world, the demand for smart surveillance systems is growing rapidly. Commercial solutions exist, but they come at a high cost. This project explores how far a $5 ESP32-CAM module can be pushed — building a functional **No Parking Alert System** that captures images, detects intrusions, and notifies users in real time.

---

## ✨ Features

- 📷 Live image capture using the ESP32-CAM module
- 🚗 Motion/vehicle detection in restricted parking zones
- 📲 Real-time alert notifications (email / Telegram / buzzer)
- 💡 Low-cost hardware — built around the ESP32-CAM (~$5)
- 🌐 Wi-Fi enabled — no extra microcontroller needed
- 🔋 Low power consumption

---

## 🛠️ Hardware Requirements

| Component | Description |
|---|---|
| ESP32-CAM | AI-Thinker module with OV2640 camera |
| FTDI Programmer | For flashing firmware (USB to Serial) |
| Jumper Wires | For connections |
| 5V Power Supply | Stable power source for the module |
| LED / Buzzer (optional) | Local alert indicator |

---

## 💻 Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software) (v1.8.x or later)
- ESP32 Board Package (via Arduino Boards Manager)
- Required Libraries:
  - `ESP32 Camera`
  - `WiFi.h`
  - `HTTPClient.h` or `UniversalTelegramBot` (for notifications)

---

## ⚙️ Setup & Installation

### 1. Install ESP32 Board in Arduino IDE

1. Go to **File → Preferences**
2. Add the following URL to "Additional Board Manager URLs":
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Go to **Tools → Board → Boards Manager**, search for `esp32`, and install.

### 2. Clone this Repository

```bash
git clone https://github.com/your-username/no-parking-esp32cam.git
cd no-parking-esp32cam
```

### 3. Configure Wi-Fi & Alert Settings

Open the main `.ino` file and update the following:

```cpp
const char* ssid     = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// For Telegram alerts
String BOTtoken = "YOUR_TELEGRAM_BOT_TOKEN";
String CHAT_ID  = "YOUR_CHAT_ID";
```

### 4. Flash the ESP32-CAM

Connect the FTDI programmer to the ESP32-CAM:

| ESP32-CAM | FTDI Programmer |
|---|---|
| GND | GND |
| 5V | VCC (5V) |
| U0R | TX |
| U0T | RX |
| IO0 | GND (for flash mode) |

Select **Board: AI Thinker ESP32-CAM** in Arduino IDE and upload the sketch.

> **Note:** Remove the IO0 → GND connection after flashing and press the reset button.

---

## 🚀 How It Works

1. The ESP32-CAM continuously monitors the designated no-parking zone.
2. When motion or a vehicle is detected in the frame, the system triggers.
3. A snapshot is captured and sent to the user via **Telegram / Email**.
4. An optional buzzer/LED provides a local alert.
5. The system resets and resumes monitoring.

---

## 📁 Project Structure

```
no-parking-esp32cam/
├── src/
│   └── no_parking.ino       # Main Arduino sketch
├── schematics/
│   └── wiring_diagram.png   # Circuit diagram
├── images/
│   └── demo.jpg             # Project demo image
└── README.md
```

---

## 📸 Demo

> *(Add a photo or GIF of your project in action here)*

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙋 Author

Made with ❤️ using an ESP32-CAM.  
Feel free to ⭐ this repo if you found it useful!
