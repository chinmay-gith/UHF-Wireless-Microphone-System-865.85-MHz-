# 📡 UHF Wireless Microphone System (865.85 MHz)

> A custom-built, long-range wireless audio link featuring an electret microphone front end, UHF transmitter, real-time OLED channel readout, and a custom receiver with a telescopic antenna.

![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)
![Band](https://img.shields.io/badge/Frequency-865.85%20MHz-blue?style=flat-square)
![Range](https://img.shields.io/badge/Range-100--250m-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📽️ Video Demo

https://github.com/user-attachments/assets/42e37a81-6d72-4970-9da7-82d518ed6837

---

## 🎯 Overview

This project is a point-to-point wireless microphone system operating in the UHF band. A condenser mic feeds the portable transmitter, sending clean, uncompressed audio to a custom speaker receiver unit equipped with an active frequency display and telescopic antenna for extended range.

| Specification | Value |
| --- | --- |
| **Operating Frequency** | 865.85 MHz UHF |
| **Tested Range** | 100 – 250 meters (open environment) |
| **Audio Quality** | Low noise floor, no perceptible transmission dropouts |
| **Display Interface** | OLED real-time frequency & channel display |
| **Firmware Stack** | Embedded C |
| **Build Date** | July 2026 |

---

## 📸 Gallery

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/05440f0e-970a-422e-903e-2cd14eedeeab" width="100%" alt="Transmitter OLED Display"/><br/>
      <b>Transmitter Unit</b><br/>OLED readout displaying live frequency & channel
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/9ca5c0e1-32ba-45b6-985d-4f0270fbfc5b" width="100%" alt="Transmitter Internal Assembly"/><br/>
      <b>Transmitter Internals</b><br/>RF module, MCU, power management & wiring
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/d58c2bfb-48e7-4b8e-8bcc-6d76eaee381b" width="100%" alt="Receiver Unit"/><br/>
      <b>Receiver Unit</b><br/>Speaker output, volume control & telescopic whip antenna
    </td>
  </tr>
</table>

---

## ✨ Key Features

- **Low-Noise Audio Transmission:** Clean audio pickup over 100–250 metres in open-air conditions.
- **Real-Time Display:** I2C OLED display providing real-time channel status (`UHF · CH · 865.85`).
- **Custom Hardware Integration:** Integrated condenser microphone pre-amp, custom RF tuning, and built-in loudspeaker driver.
- **Embedded C Firmware:** Lightweight control logic written for low power consumption and fast boot times.

---

## 🗂️ Repository Structure

```text
.
├── docs/
│   └── images/       # High-res project photos and media
├── schematic/        # Circuit schematics (Transmitter & Receiver)
├── ltspice/          # LTspice circuit simulation models
├── waveforms/        # Captured oscilloscope waveforms & test data
├── README.md
├── .gitignore
└── LICENSE
