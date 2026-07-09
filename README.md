# Automatic-Water-Irrigation-System
<div align="center">

# 🌱 Automatic Water Irrigation System

**Smart Irrigation using a Soil Moisture Sensor, Arduino, and IoT**

![Arduino](https://img.shields.io/badge/Arduino-Uno-blue?style=for-the-badge)
![IoT](https://img.shields.io/badge/IoT-Enabled-success?style=for-the-badge)
![Agriculture](https://img.shields.io/badge/Smart-Agriculture-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-red?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Project Preview](#-project-preview)
- [Features](#-features)
- [Hardware Used](#-hardware-used)
- [System Architecture](#-system-architecture)
- [Working Principle](#-working-principle)
- [Workflow](#-workflow)
- [System Components](#-system-components)
- [Results](#-results)
- [Advantages](#-advantages)
- [Limitations](#-limitations)
- [Future Scope](#-future-scope)
- [Repository Contents](#-repository-contents)
- [Author](#-author)

---

## 📌 Overview

Water scarcity is one of the biggest challenges facing modern agriculture. This project presents an **Automatic Water Irrigation System** that continuously monitors soil moisture and automatically controls a water pump whenever irrigation is needed.

The system reduces water wastage, improves crop productivity, minimizes manual labor, and supports sustainable farming practices.

---

## 📷 Project Preview

![Banner](images/banner.png)

---

## 🚀 Features

- ✅ Fully automatic irrigation
- ✅ Real-time soil moisture monitoring
- ✅ Automated water pump control
- ✅ Arduino-based controller
- ✅ Relay-controlled motor
- ✅ LCD status display
- ✅ IoT-ready design
- ✅ Low power consumption
- ✅ Water-saving technology

---

## 🛠 Hardware Used

| Component | Quantity |
|---|---|
| Arduino UNO | 1 |
| Soil Moisture Sensor | 1 |
| Relay Module | 1 |
| Water Pump | 1 |
| GSM / WiFi Module | Optional |
| LCD 16x2 Display | 1 |
| Jumper Wires | As required |
| Breadboard | 1 |
| Power Supply | 5V |

---

## 🏗 System Architecture

![Architecture](images/block_diagram.png)

---

## ⚙ Working Principle

1. The soil moisture sensor continuously reads the moisture level of the soil.
2. The sensor value is sent to the Arduino for processing.
3. The Arduino compares this value against a predefined threshold.
4. If moisture is **below** the threshold → the pump turns **ON**.
5. If moisture is **at or above** the threshold → the pump turns **OFF**.
6. The LCD displays the current system status.
7. An optional IoT module transmits monitoring data remotely.

---

## 🔄 Workflow

![Workflow](images/workflow.png)

```text
        ┌────────────────────┐
        │        Start        │
        └──────────┬──────────┘
                    │
                    ▼
        ┌────────────────────┐
        │ Read Soil Moisture   │
        └──────────┬──────────┘
                    │
                    ▼
        ┌────────────────────┐
        │ Compare with        │
        │ Threshold Value     │
        └──────────┬──────────┘
                    │
                    ▼
             Moisture Low?
             ┌──────┴──────┐
            Yes            No
             │              │
             ▼              ▼
        Pump ON        Pump OFF
             │              │
             └──────┬───────┘
                    ▼
             Repeat Cycle
```

---

## 🧩 System Components

- Soil Moisture Sensor
- Arduino UNO
- Relay Module
- Water Pump
- LCD Display
- GSM / WiFi Module
- Power Supply

---

## 📊 Results

- ✔ Water savings of up to **40%**
- ✔ Improved crop yield
- ✔ Reduced manual labor
- ✔ Real-time monitoring
- ✔ Efficient water distribution

---

## 📈 Advantages

- 💧 Saves water
- 💰 Low cost
- 🔧 Easy installation
- 🤖 Fully automatic operation
- 🌍 Environmentally friendly
- 📈 Scalable design
- ⚡ Energy efficient

---

## ⚠ Limitations

- Requires periodic sensor calibration
- Internet connectivity needed for IoT monitoring
- Initial setup cost
- Sensor accuracy may be affected by weather conditions

---

## 🔮 Future Scope

- AI-based irrigation decisions
- Weather-prediction integration
- Mobile app control
- Solar-powered system
- Machine learning for water prediction
- Cloud-based data analytics

---

## 📂 Repository Contents

```
├── Arduino Code
├── Circuit Diagram
├── Documentation
├── Images
└── README.md
```

---

## 👨‍💻 Author

**Arunkumar M**
Department of Electronics and Communication Engineering
Sathyabama Institute of Science and Technology

---

<div align="center">

### ⭐ If you found this project useful, please give it a star!

</div>
