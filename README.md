# Alcohol Detector using Arduino and MQ-3 Sensor

![Platform](https://img.shields.io/badge/Platform-Arduino%20Uno-00979D?logo=arduino&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-MQ--3%20Alcohol%20Gas-blue)
![Display](https://img.shields.io/badge/Display-16%C3%972%20LCD%20(LM016L)-lightgrey)

A real-time alcohol vapor detection and monitoring system built with an **Arduino Uno** and an **MQ-3** gas sensor. It continuously samples alcohol concentration, displays live status on a **16×2 LCD**, and triggers visual (**LED**) and auditory (**buzzer**) alerts when readings cross a predefined threshold.

---

## Overview

Alcohol impairment poses significant safety risks on roads, in workplaces, and in public venues. This project implements a compact, low-cost prototype capable of detecting alcohol vapor levels in real time and delivering immediate feedback through a simple, user-friendly interface.

### Key Objectives
- Detect alcohol vapor reliably in public, workplace, and road-safety contexts.
- Provide real-time monitoring with immediate audio-visual alert feedback.
- Offer an accessible, easy-to-read interface for quick interpretation.
- Serve as a flexible platform adaptable for sobriety screening and personal use.

---

## Hardware Prototype

![Hardware Prototype](assets/hardware_prototype.jpg)

---

## Required Components

| Component | Specification / Notes | Qty |
| :--- | :--- | :---: |
| **Arduino Uno** | ATmega328P microcontroller board | 1 |
| **MQ-3 Gas Sensor Module** | Analog alcohol vapor sensor (`VCC`, `GND`, `OUT`) | 1 |
| **16×2 LCD Display** | `LM016L` (operated in 4-bit mode) | 1 |
| **Potentiometer (`RV1`)** | 10 kΩ (for LCD contrast adjustment) | 1 |
| **Buzzer** | Auditory alert indicator | 1 |
| **LEDs (`D1`, `D2`)** | Red (alert) & Green (normal status) | 2 |
| **Resistors (`R1`, `R2`)** | `100 Ω` shown in schematic; `1 kΩ` listed in parts list (verify with build) | 2 |
| **Breadboard** | Solderless prototyping board | 1 |
| **Power Supply** | 5V DC (via USB or regulated supply) | 1 |
| **Connecting Wires** | Jumper wires | As needed |

---

## Circuit Diagram & Pin Mapping

![Circuit Diagram](assets/circuit_diagram.png)

### Arduino Uno Connections

| Peripheral | Component Pin | Arduino Uno Pin | Notes |
| :--- | :--- | :--- | :--- |
| **MQ-3 Sensor** | `VCC` | `5V` | Power |
| | `GND` | `GND` | Ground |
| | `OUT` | `A0` | Analog concentration signal |
| **16×2 LCD (`LM016L`)** | `VSS` (Pin 1) | `GND` | Ground |
| | `VDD` (Pin 2) | `5V` | Power |
| | `VEE` (Pin 3) | `RV1` Wiper | Contrast control (`10 kΩ` pot between `5V` & `GND`) |
| | `RS` (Pin 4) | `D2` | Register Select |
| | `RW` (Pin 5) | `GND` | Write-only mode |
| | `E` (Pin 6) | `D3` | Enable |
| | `D4` (Pin 11) | `D4` | Data line 4 (4-bit mode) |
| | `D5` (Pin 12) | `D5` | Data line 5 |
| | `D6` (Pin 13) | `D6` | Data line 6 |
| | `D7` (Pin 14) | `D7` | Data line 7 |
| **Red LED (`D1`)** | Anode (`+`) | `D9` | Alert indicator (cathode to `GND` via `R1`) |
| **Green LED (`D2`)** | Anode (`+`) | `D8` | Safe/normal indicator (cathode to `GND` via `R2`) |
| **Buzzer** | Positive (`+`) | `D13` | Audio alarm (negative to `GND`) |

> **Note:** LCD pins `D0`–`D3` (Pins 7–10) remain unconnected because the display runs in 4-bit mode.

---

## Working Principle

1. **Sensing:** The MQ-3 sensor detects changes in ambient alcohol vapor concentration and outputs a corresponding analog voltage signal.
2. **Conversion & Processing:** The Arduino Uno reads the analog signal on pin `A0`, digitizes it via its built-in ADC, and maps it to a readable alcohol level value.
3. **Threshold Check:** The processed reading is continuously compared against a predefined threshold configured in the firmware.
4. **Feedback & Alerting:**
   - **LCD (`LM016L`)** continuously displays the welcome screen (`Welcome To / Alcohol Detector`) and real-time status/concentration readings.
   - When concentration exceeds the threshold, the system triggers the **red LED** and **buzzer**; under normal conditions, the **green LED** indicates safe status.

---

## Getting Started

### Prerequisites
- [Arduino IDE](https://www.arduino.cc/en/software)
- Built-in **`LiquidCrystal`** library (included with Arduino IDE)
- *(Optional)* **Proteus** for circuit simulation using the `LM016L` and `MQ-3` models

### Setup & Upload
1. Assemble the hardware on the breadboard following the **Pin Mapping** table above.
2. Connect the Arduino Uno to your computer via USB.
3. Open the Arduino sketch (`.ino`) in the Arduino IDE and confirm the pin definitions match your wiring (`A0`, `D2`–`D9`, `D13`).
4. Select **Board:** `Arduino Uno` and the corresponding **Port**.
5. Click **Upload**.
6. Rotate the **10 kΩ potentiometer (`RV1`)** until the LCD text appears crisp and clearly readable.
7. Allow the MQ-3 sensor to stabilize briefly after power-up, then calibrate the detection threshold against clean ambient air before testing.

---

## Observations & Limitations

- **Real-Time Responsiveness:** The prototype delivered immediate LCD updates and prompt visual/audio alerts upon detecting alcohol vapor.
- **Calibration Sensitivity:** Accurate, repeatable readings depend heavily on careful threshold calibration to minimize reading discrepancies.
- **Environmental Effects:** Fluctuations in **ambient temperature and humidity** can affect MQ-3 stability and accuracy.
- **Response Delay:** External environmental conditions can occasionally introduce detection delay or redundant readings, which require recalibration and careful threshold tuning.

---

## Applications

- **Road Safety & Sobriety Screening:** Preliminary breath-testing support for traffic enforcement to deter drunk driving.
- **Law Enforcement Support:** Supplementary screening tool in alcohol-related investigations.
- **Venue & Workplace Safety:** Entry-point screening at events, sports venues, and industrial facilities.
- **Research & Data Collection:** Low-cost platform for studying alcohol vapor response and consumption patterns.

---

## Future Improvements

- Add a temperature and humidity sensor (e.g., DHT11/DHT22) to compensate for environmental drift in MQ-3 readings.
- Calibrate outputs against a certified reference instrument for quantitative BAC estimation.
- Move the circuit from a breadboard prototype to a custom PCB with a compact enclosure.

---

