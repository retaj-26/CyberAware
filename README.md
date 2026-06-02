# 📡 ESP32 WiFi Captive Portal + Alert System

![ESP32](https://img.shields.io/badge/ESP32-IoT-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-educational-green?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Arduino-red?style=for-the-badge)
![Security](https://img.shields.io/badge/cybersecurity-lab-orange?style=for-the-badge)

---

## ⚠️ Educational Cybersecurity Project

This project simulates a **WiFi captive portal system** using an ESP32 device in a controlled lab environment.

It creates a local WiFi access point with a login-style page and sends user input to a Telegram bot for monitoring and educational cybersecurity analysis.

---

## ✨ Features

- 📶 ESP32 SoftAP (Fake WiFi Network)
- 🌐 Captive Portal Web Interface (Login-style UI)
- 📲 Sends captured form data to Telegram bot
- 🔔 LED + Buzzer alert system
- 🔁 DNS redirection (all domains → portal page)
- 📱 Mobile-optimized UI (iOS-style design)
- 🧠 IoT + Cybersecurity simulation

---

## 🧠 How It Works

### 1️⃣ Network Creation
ESP32 creates a WiFi network: 
#### Free Network

---

### 2️⃣ Captive Portal Redirection
Any connected device is automatically redirected to a login page using DNS spoofing (simulation).

---

### 3️⃣ User Input
The user enters:

- Name  
- Phone number  

---

### 4️⃣ Data Flow
The entered data is sent to a Telegram bot for logging and monitoring.

---

### 5️⃣ Alert System
ESP32 triggers:

- 💡 LED alert
- 🔊 Buzzer alarm (beep pattern)

---

## 🔌 Hardware Requirements

- ESP32 Dev Board
- LED
- Buzzer (Active or Passive)
- 220Ω Resistor (recommended for LED)
- Jumper wires
- Breadboard (optional)

---

## ⚡ Pin Configuration

| Component | ESP32 Pin |
|----------|----------|
| LED (+)  | GPIO 23  |
| LED (-)  | GND      |
| Buzzer   | GPIO 22  |
| Buzzer GND | GND    |

---

## 🧩 Wiring Diagram

```text
ESP32

GPIO 23  ───► LED (+)
GND      ───► 220Ω ───► LED (-)

GPIO 22  ───► Buzzer (I/O)
GND      ───► Buzzer (GND)
3V      ───► Buzzer (VCC)
