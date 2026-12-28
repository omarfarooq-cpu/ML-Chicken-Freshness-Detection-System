# ML-Based Chicken Freshness Detection System — Sha's Det™

> Real-time FoodTech gas sensing and optical analysis system for chicken freshness classification using Raspberry Pi Pico 2 W, gas sensors, machine learning, and custom PCB design.

[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%20Pico%202%20W-C51A4A?logo=raspberrypi&logoColor=white)](#hardware)
[![Firmware](https://img.shields.io/badge/Firmware-MicroPython-2B2728?logo=micropython&logoColor=white)](#technologies-used)
[![PCB Design](https://img.shields.io/badge/PCB-KiCad-314CB0?logo=kicad&logoColor=white)](#project-status)
[![Status](https://img.shields.io/badge/Status-Prototype%20Completed-success)](#project-status)
[![Award](https://img.shields.io/badge/QUEST%20INNOVATE%20'26-1st%20Prize%20(%E2%82%B93%2C000)-gold)](#recognition)

---

## Overview

**Sha's Det™** is an embedded FoodTech flagship project aimed at non-destructive, real-time chicken freshness assessment. By combining multi-gas sensing (**MQ3** and **MQ137**), optical/IR-based sample detection, and on-device machine learning inference on a **Raspberry Pi Pico 2 W**, the system classifies poultry samples across raw and cooked freshness states and communicates results through a 16×2 I2C LCD, status LEDs, and an active buzzer.

---

## Recognition

- **1st Prize (₹3,000)** — *QUEST INNOVATE '26*, SRMIST Vadapalani
- **Future Entrepreneur of the Year 2026** — *MSME Chamber of India*
- **Incubation** — Flagship project of **Sha's Det™**, incubated at **AIC–CIIC** (Atal Incubation Centre – Crescent Innovation & Incubation Council)

---

## Key Features

- **Multi-class freshness classification:**
  - Fresh Raw Detection
  - Fresh Cooked Detection
  - Spoiled Raw Detection
  - Spoiled Cooked Detection
- **Machine learning integration** for gas-sensor pattern classification
- **Real-time monitoring** with IR-based sample detection
- **Immediate multi-modal feedback** via 16×2 I2C LCD display, LED alert indicators, and active buzzer alerts

---

## Hardware

| Component | Role |
|---|---|
| **Raspberry Pi Pico 2 W** | Main microcontroller & ML inference platform |
| **MQ3 Gas Sensor** | Gas sensing (volatile/alcohol-related spoilage indicators) |
| **MQ137 Gas Sensor** | Gas sensing (ammonia-related spoilage indicators) |
| **IR Sensor** | Sample presence detection |
| **16×2 I2C LCD** | Live freshness status readout |
| **LEDs** | Visual alert indicators |
| **Active Buzzer** | Audible spoilage alert |

---

## Repository Structure

```text
ML-Chicken-Freshness-Detection-System/
├── Firmware     # Placeholder file (full firmware upload pending)
├── main.py      # Placeholder file (MicroPython entry point upload pending)
└── README.md    # Project documentation
```

> **Note:** `Firmware` and `main.py` are currently committed as placeholder files while the MicroPython firmware, ML model assets, and KiCad PCB design files are finalized and prepared for release.

---

## Technologies Used

- **MicroPython** — Embedded firmware development
- **Machine Learning** — Sample freshness classification
- **KiCad** — Custom schematic and PCB design
- **Embedded Systems & FoodTech Gas Sensing**

---

## Project Status

- [x] Prototype Completed
- [x] Machine Learning Integrated
- [ ] PCB Design In Progress
- [ ] Full Firmware & KiCad Source Upload to Repository

---

## Team

- **Mohamed Omar Farooq** (CTO, Sha's Det™)
- **Gouse**
- **Muzahid**
- **Yasmin**

---

## Author

**Mohamed Omar Farooq**  
B.Tech ECE, B.S. Abdur Rahman Crescent Institute of Science and Technology · CTO at Sha's Det™

- LinkedIn: [linkedin.com/in/mohamed-omar-farooq-693630300](https://www.linkedin.com/in/mohamed-omar-farooq-693630300/)
- Portfolio: [farooqengineertech.netlify.app](https://farooqengineertech.netlify.app)
- GitHub: [@omarfarooq-cpu](https://github.com/omarfarooq-cpu)
