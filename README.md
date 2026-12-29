<div align="center">

# 🛰️ BlueJammer

### Dual-Board RF Research Platform

*An embedded-systems & wireless-communication graduation project*

<img src="assets/bluejammer-3d.png" alt="BlueJammer 3D layout" width="620">

</div>

---

> [!WARNING]
> **Educational & research use only.** BlueJammer was built as a supervised academic project to study embedded systems and wireless communication in a controlled lab environment. Operating RF-jamming or signal-disruption equipment is **illegal in most countries** and can interfere with licensed and emergency communications. Nothing here is intended to encourage unlawful use. The authors take no responsibility for misuse.

---

## 📖 Overview

BlueJammer is a **dual-board RF research platform** that we designed and built end to end — from schematic and custom PCB to assembly and a browser-based control interface. The project was an opportunity to apply what we learned across **embedded systems, electronics, and wireless communication** on real hardware.

The platform pairs an **ESP32** as the main controller with an **AI-Thinker BW16 (RTL8720DN)** module, adds an OLED status display, and exposes a web dashboard for configuration.

## 🧩 Hardware

| Component | Role |
|-----------|------|
| **ESP32-WROOM-32U** | Main processing & RF subsystem management |
| **AI-Thinker BW16 (RTL8720DN)** | 5 GHz Wi-Fi access point + web control interface |
| **NRF24L01+ (×4)** | 2.4 GHz RF transceiver modules |
| **OLED Display (I²C)** | Live status readout |
| **Custom-etched PCB** | Hardware integration & interconnect |

**Interfaces:** UART · SPI · I²C

## ✨ Highlights

- Dual-board architecture with a dedicated controller and Wi-Fi subsystem
- Integration of up to four NRF24L01+ modules
- Browser-based control dashboard served by the BW16
- OLED status display
- Fully custom PCB — designed, etched, and hand-assembled
- End-to-end workflow: **schematic → PCB → firmware → web control**

## 🖼️ Gallery

<div align="center">

| Assembled device | Custom PCB |
|:---:|:---:|
| <img src="assets/bluejammer-device.jpg" width="340"> | <img src="assets/bluejammer-pcb.jpg" width="340"> |

</div>

<div align="center">
<img src="assets/bluejammer-hero.png" alt="BlueJammer key visual" width="460">
</div>

A one-page project brochure is included at [`assets/bluejammer-brochure.pdf`](assets/bluejammer-brochure.pdf).

## 👥 Team

- Hazem Elsayed Elsayed
- Mohammed Ehab Mohammed
- Nader Abdelbaset Abdelkhaleq
- Omar Ahmed Saeed

**Supervisor:** Assoc. Prof. Dr. Eng. Mohammed Torad

## 🙏 Acknowledgements

Special thanks to **Eng. Abdelrahman Amr** and **Eng. Ahmed Gamal Abdelaziz** for their technical support and great efforts in PCB manufacturing.

## 📜 License & Notice

See [`LICENSE`](LICENSE). This repository documents a completed academic project; it is shared as a portfolio/showcase and is provided for educational purposes only.
