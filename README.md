# ORBITA: AI-Enabled Smart Organ Transport System

An open-source, low-cost intelligent retrofit module for conventional organ preservation and transport boxes. Powered by an **ESP32 microcontroller**, multi-sensor IoT telemetry (Temperature, Humidity, Kinematic Shock, GPS, Lid-open tampering, and Battery SoC), active thermoelectric cooling (Peltier), and a mathematically formulated **Transport Risk Index (TRI)**.

---

## 🌐 Live GitHub Pages Demo
The project page and interactive simulator are hosted at:  
👉 **`https://aaron0745.github.io/ORBITA_Methodology/`**

---

## 📌 Project Overview
Organ transplantation requires continuous preservation within a narrow hypothermic window ($2^\circ\text{C} - 8^\circ\text{C}$, ideally $4^\circ\text{C}$). In many healthcare systems, including India, passive iceboxes lack real-time observability, dynamic temperature regulation, and predictive degradation alerting, while commercial machine perfusion systems are prohibitively expensive ($40,000–$80,000+).

**ORBITA** bridges this gap as an affordable retrofit system with core Robu.in electronics starting at **~₹2,916** (Wi-Fi bench demo) or **~₹6,085** (with A7672S 4G LTE modem), plus supporting accessories.

---

## 🛠️ Hardware Bill of Materials (Robu.in Shopping List)

### 1. Sensors (~₹1,326)
| Component | Qty | Technical Purpose | Approx Cost (INR) |
|---|---|---|---:|
| **7Semi DS18B20 Waterproof Temperature Sensor Probe (1m)** | ×2 | Redundant core saline/organ temperature sensing (~₹291 each) | ~₹582 |
| **DHT22 AM2302 Digital Temperature & Humidity Sensor Module** *(or SHT31)* | ×1 | Chamber relative humidity and ambient baseline temperature | ~₹112 |
| **MPU-6050 3-Axis Accelerometer & Gyro Sensor** | ×1 | Drop/impact (> 2 g) and RMS road vibration sensing | ~₹154 |
| **NEO-6M GPS Module with EPROM** | ×1 | Live location, speed, route tracking, and ETA projection | ~₹279 |
| **INA219 I2C Bi-Directional Current & Power Monitoring Module** | ×1 | Battery voltage, current draw, and state of charge | ~₹100 |
| **Reed Switch 2×14mm Normally Open Magnetic Sensor (10 pcs)** | 1 pack | Lid breach/tamper count and open duration | ~₹99 |

### 2. Compute, Cooling, Connectivity & Display (~₹4,630 with 4G / ~₹1,461 Wi-Fi Only)
| Component | Qty | Technical Purpose | Approx Cost (INR) |
|---|---|---|---:|
| **ESP32-WROOM-32 38-Pin Development Board** | ×1 | Main dual-core FreeRTOS controller (sensor polling, PID loop, edge TRI, Wi-Fi) | ~₹449 |
| **Pro-Range TEC1-12706 40×40mm Thermoelectric Peltier Module (6A)** | ×1 | Active closed-loop cooling element | ~₹225 |
| **DFRobot Gravity MOSFET Power Controller (20A, 3.3V–10V logic)** | ×1 | PWM actuator driver to switch the 12 V Peltier from the ESP32 | ~₹479 |
| **4G LTE GSM Modem (A7672S)** *(optional—skip for Wi-Fi bench demo)* | ×1 | Cellular 4G MQTT/HTTPS telemetry | ~₹3,169 |
| **LM2596 2A Buck Step-Down Converter Module (with LED Voltmeter)** | ×1 | Steps 12 V battery power down to 5 V for logic and sensors | ~₹129 |
| **0.96" Yellow-Blue I2C OLED Display Module (SSD1306)** | ×1 | Local live temperature and edge TRI readout | ~₹179 |

### 3. Supporting Accessories
- **18650 Li-ion Cells** (×3) + **3×18650 Series Cell Holder** (~₹129) + **3S 20A Li-ion BMS Board** — 12 V portable battery pack
- **Aluminum Heatsinks** (×2, 40×40 mm or larger) + **12 V Cooling Fans** (×2) + **Thermal Paste** — Required hot/cold side cooling for the Peltier
- **5 V Active Buzzer** — Local audible alarm when edge TRI > 50
- **Small Neodymium Magnet** — Triggers the lid-open reed switch
- **4.7 kΩ Resistor** — Pull-up resistor for the DS18B20 1-Wire bus
- **Jumper Wires, Breadboard / Perfboard, and Insulated Hard Box** — Wiring and prototype enclosure

**Priced Core Totals (incl. ~₹129 Cell Holder):** **~₹2,916** (Wi-Fi bench demo) | **~₹6,085** (Full 4G prototype) *(+ remaining accessories)*

---

## 📐 Transport Risk Index (TRI) Model

The **Transport Risk Index (TRI)** is calculated continuously as a composite score:

$$TRI(t) = \min\Big(100, \; 0.40 \cdot S_{temp}(t) + 0.30 \cdot S_{time}(t) + 0.15 \cdot S_{shock}(t) + 0.15 \cdot S_{lid}(t)\Big)$$

- **$S_{temp}(t)$**: Thermal penalty combining instantaneous piecewise deviation from $[2^\circ\text{C}, 6^\circ\text{C}]$ and cumulative degree-hour thermal debt.
- **$S_{time}(t) = 100 \times (t / CIT_{max})^2$**: Quadratic exhaustion of cellular viability against organ Cold Ischemia Time limits (Heart: 6h, Liver: 12h, Kidney: 30h).
- **$S_{shock}(t)$**: Accumulated impact forces exceeding $2.0g$.
- **$S_{lid}(t)$**: Cumulative penalty for unauthorized lid openings and ambient air breaches.

---

## 🚀 How to Enable GitHub Pages
1. Push this repository to GitHub on branch `main`.
2. Go to **Settings** > **Pages** in the repository.
3. Under **Build and deployment > Source**, select **Deploy from a branch**.
4. Choose Branch: **`main`** and Folder: **`/ (root)`**, then click **Save**.
5. Your webpage will be live in 1–2 minutes!
