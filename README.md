

https://github.com/user-attachments/assets/42e37a81-6d72-4970-9da7-82d518ed6837

# 📡 UHF Wireless Microphone System — 865.85 MHz

> A self-built wireless audio link — mic → UHF transmitter → custom receiver with OLED frequency readout — packed into a repurposed enclosure and field-tested to 250 metres.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Band](https://img.shields.io/badge/frequency-865.85%20MHz-blue)
![Range](https://img.shields.io/badge/range-100--250m-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 🎯 Overview

This project is a complete point-to-point wireless microphone system built
around a UHF RF front end. A condenser mic feeds the transmitter, which
sends clean audio to a custom receiver featuring a live OLED frequency/
channel display and a telescopic antenna for extended pickup.

| | |
|---|---|
| **Frequency** | 865.85 MHz |
| **Range** | 100 – 250 m (open environment, no perceptible noise) |
| **Display** | OLED — live frequency & channel |
| **Firmware** | Embedded C |
| **Built** | July 2026 |

---

## 📸 Gallery

**Receiver internals** — UHF RF module, MCU, and antenna coil packed into the enclosure:
<img width="260" height="541" alt="image" src="https://github.com/user-attachments/assets/9ca5c0e1-32ba-45b6-985d-4f0270fbfc5b" />


**Transmitter front panel** — speaker, status LED, and volume/tuning control:
<img width="443" height="628" alt="image" src="https://github.com/user-attachments/assets/d58c2bfb-48e7-4b8e-8bcc-6d76eaee381b" />

<img width="265" height="440" alt="image" src="https://github.com/user-attachments/assets/05440f0e-970a-422e-903e-2cd14eedeeab" />

**Receiver in hand** — OLED live readout showing `UHF · CH · 865.85`:

![Uploading image.png…]()


---

## ✨ Features

- 🔊 Clean UHF audio transmission at 865.85 MHz
- 📟 Real-time OLED frequency / channel readout
- 📡 Custom receiver with telescopic antenna
- 🎙️ Condenser microphone front end
- 📏 100–250 m range in open environments, no perceptible noise
- 🧠 Embedded C firmware

---

## 🗂️ Repository Structure

```
.
├── docs/
│   └── images/       # Project photos (see gallery above)
├── schematic/         # Circuit schematics (transmitter + receiver)
├── ltspice/           # LTspice simulation files
├── waveforms/         # Captured waveforms / scope shots / test data
├── README.md
├── .gitignore
└── LICENSE
```

---

## 🛠️ Tools & Components

UHF Module · OLED Display · Condenser Microphone · 865.85 MHz RF front end · Embedded C

---

## 📈 Results

Achieved clean audio transmission with **no perceptible noise** over a
**100–250 metre** range across open environments.

---

## 📄 License

Released under the [MIT License](./LICENSE).
