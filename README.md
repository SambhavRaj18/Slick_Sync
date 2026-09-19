<div align="center">

# Slick_Sync
### Real-Time Firebase Cloud-Synchronized IoT Engine & Multimodal Biometric Appliance Hub

[![Python](https://img.shields.io/badge/Python-3.9%20%7C%203.10%20%7C%203.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime%20Database-FFA611?logo=firebase&logoColor=white)](https://firebase.google.com/)
[![Microcontroller](https://img.shields.io/badge/Firmware-ESP8266%20NodeMCU-red?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Computer Vision](https://img.shields.io/badge/Vision-OpenCV%20%7C%20MediaPipe%20%7C%20YOLOv8-green?logo=opencv&logoColor=white)](https://opencv.org/)
[![Voice Engine](https://img.shields.io/badge/TTS-Windows%20SAPI5%20COM-lightblue?logo=windows&logoColor=white)](https://learn.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

<p align="center">
  An event-driven IoT automation engine linking <b>Firebase Realtime Database</b>, <b>ESP8266 Microcontrollers</b> (featuring high-impedance floating-logic relay actuation), <b>Computer Vision Face Biometrics</b>, <b>MediaPipe Hand Landmarks</b>, and <b>Multithreaded Speech NLP</b>.
</p>

</div>

---

## 📌 Architectural Overview

**Slick_Sync** is an end-to-end cloud-synchronized automation framework. It allows physical appliances to be triggered concurrently through cloud events (Firebase Realtime Database), local vision biometric presence (face recognition & gaze detection), hand gesture dynamics, multi-threaded SAPI5 voice commands, or RESTful API web calls.

```
+---------------------------------------------------------------------------------------------------+
|                                     INGESTION & EVENT SOURCES                                     |
|                                                                                                   |
|  [ Firebase RTDB ]        [ Web Dashboard ]        [ RGB Camera Feed ]     [ Acoustic Mic Array ] |
|  /devices node stream     Flask REST & CORS        Face Recog & MediaPipe  SpeechRecog & SAPI5    |
+----------|------------------------|------------------------|-------------------------|------------+
           |                        |                        |                         |
           v                        v                        v                         v
+---------------------------------------------------------------------------------------------------+
|                              MULTITHREADED PYTHON DISPATCH HUB                                    |
|                                                                                                   |
|  • Firebase Event Listener (`db.reference('/devices').listen`)                                    |
|  • Vision Pipeline: Biometric Identity Match + Hand Openness Normalization                        |
|  • Voice Engine: Thread-Safe Direct COM SAPI5 Speech Synthesizer                                  |
|  • Auto-Reconnecting Serial Bus (`serial_lock` protected COM dispatcher)                          |
+---------------------------------------------------|-----------------------------------------------+
                                                    |
                                                    | 9600 Baud UART Serial Bridge
                                                    v
+---------------------------------------------------------------------------------------------------+
|                            ESP8266 HIGH-IMPEDANCE FIRMWARE ENGINE                                 |
|                                                                                                   |
|  • 3.3V to 5V Floating-Logic Tri-State Relay Switching (INPUT = High-Z OFF / OUTPUT LOW = ON)    |
|  • Zero-Glitch Boot Protection (Prevents spurious relay clicking during MCU startup)              |
+---------------------------------------------------|-----------------------------------------------+
                                                    |
                 +-----------------+----------------+-----------------+-----------------+
                 | Pin D5 (GPIO14) | Pin D6 (GPIO12)| Pin D7 (GPIO13) | Pin D1 (GPIO5)  |
                 v                 v                v                 v                 v
            [ Relay 1 ]       [ Relay 2 ]      [ Relay 3 ]       [ Relay 4 ]       [ Status LED ]
              (Rock)            (Moon)           (Dog)             (Fan)
```

---

## ⚡ Core Engineering Highlights

### 1. High-Impedance Floating-Logic ESP8266 Firmware
Standard 5V active-LOW optocoupled relay boards often malfunction when driven directly by 3.3V logic (such as ESP8266 GPIOs) because a 3.3V `HIGH` is insufficient to fully close the optocoupler circuit ($5\text{V} - 3.3\text{V} = 1.7\text{V}$, causing leakage current and stuck relays).

**The Slick_Sync Firmware Solution:**
- **State ON (`1`):** `pinMode(pin, OUTPUT); digitalWrite(pin, LOW);` $\to$ Sinks relay coil cathode to GND.
- **State OFF (`0`):** `pinMode(pin, INPUT);` $\to$ Tri-states the pin to High Impedance (High-Z). The relay module's internal 5V pull-up safely turns off the optocoupler with zero reverse-leakage and zero startup glitching.

### 2. Real-Time Cloud Synchronization
- Listens to Firebase Realtime Database paths (`/devices/rock`, `/devices/moon`, `/devices/dog`, `/devices/fan`).
- Propagates changes made anywhere in the world to physical microsecond relays in $< 50\text{ ms}$.

### 3. Face Biometrics & MediaPipe Dynamic Gestures
- Integrates `face_recognition` (dlib 128D facial embeddings) and YOLOv8 to grant appliance access only to verified users.
- Computes Euclidean distances across 21 hand landmarks to normalize gesture dynamics for touchless control.

### 4. Multithreaded COM SAPI5 Speech Engine
- Uses direct Windows SAPI5 via `win32com.client` initialized with `pythoncom.CoInitialize()`.
- Delivers zero-latency spoken auditory status feedback without blocking the 30 FPS OpenCV video pipeline or Firebase listeners.

---

## 🔌 Hardware Schematics & Pin Mapping

| MCU Pin | ESP8266 GPIO | Target Appliance | Protocol Packet | Firmware Mode (ON / OFF) |
| :---: | :---: | :--- | :---: | :--- |
| **D5** | `GPIO 14` | **Relay 1 ("Rock")** | `A1` / `A0` | `OUTPUT LOW` / `INPUT (High-Z)` |
| **D6** | `GPIO 12` | **Relay 2 ("Moon")** | `B1` / `B0` | `OUTPUT LOW` / `INPUT (High-Z)` |
| **D7** | `GPIO 13` | **Relay 3 ("Dog")**  | `C1` / `C0` | `OUTPUT LOW` / `INPUT (High-Z)` |
| **D1** | `GPIO 5`  | **Relay 4 ("Fan")**  | `D1` / `D0` | `OUTPUT LOW` / `INPUT (High-Z)` |

---

## 📡 Serial Protocol Reference

Packets are transmitted as 2-character ASCII strings terminated with a newline (`\n`):

| Packet | Command Action |
| :---: | :--- |
| `A1` / `A0` | Turn Relay 1 (Rock) **ON** / **OFF** |
| `B1` / `B0` | Turn Relay 2 (Moon) **ON** / **OFF** |
| `C1` / `C0` | Turn Relay 3 (Dog) **ON** / **OFF** |
| `D1` / `D0` | Turn Relay 4 (Fan) **ON** / **OFF** |

---

## 📂 Repository Structure

```
Slick_Sync/
│
├── Slick_Sync.py                 # Full master daemon (Firebase + Vision + SAPI5 + ESP8266 Serial)
├── slicksyncwithoutesp.py        # Cloud + Vision simulation daemon (running without physical ESP)
├── slick_esp/
│   └── slick_esp.ino             # Production ESP8266 C++ firmware with High-Z floating logic
├── relay_test_esp8266/
│   └── relay_test_esp8266.ino    # Diagnostic relay switching firmware
├── requirements.txt              # Production dependency lockfile
├── face.pt                       # Pre-trained YOLOv8 facial detection weights
├── serviceAccountKey.json        # [GIT-IGNORED] Firebase Admin SDK Service Account credentials
└── README.md                     # Comprehensive architecture and hardware documentation
```

---

## 🚀 Quickstart & Deployment

### 1. Hardware Setup & Firmware Flashing
1. Connect your **ESP8266 NodeMCU** to your computer via USB.
2. Open `slick_esp/slick_esp.ino` in the Arduino IDE.
3. Select board **NodeMCU 1.0 (ESP-12E Module)** and your COM Port.
4. Upload the sketch. The serial monitor will output `Slick Sync Ready. Floating-Logic Active.` at 9600 baud.

### 2. Software Installation
```bash
# Clone the repository
git clone https://github.com/SambhavRaj18/Slick_Sync.git
cd Slick_Sync

# Create and activate virtual environment
python -m venv venv
.\venv\Scripts\activate   # Windows

# Install required dependencies
pip install -r requirements.txt
```

### 3. Firebase Configuration
1. Place your Firebase Admin SDK service account key as `serviceAccountKey.json` in the root directory.
2. Ensure your Firebase Realtime Database rules allow read/write access to the `/devices` node:
```json
{
  "rules": {
    "devices": {
      ".read": true,
      ".write": true
    }
  }
}
```

### 4. Run the Automation Engine
```bash
python Slick_Sync.py
```
*To test without an active ESP8266 hardware connection, run `python slicksyncwithoutesp.py`.*

---

## 🔒 Security & Safe Practice

- **Credential Isolation:** `serviceAccountKey.json` is protected via `.gitignore` to prevent credential leakage.
- **Auto-Recovery Serial Bridge:** The communication bus detects USB disconnects and automatically attempts reconnection without crashing background event listeners.

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
