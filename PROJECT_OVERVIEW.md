# ORBITA: AI-Enabled Smart Organ Transport System
### Project Specification, Hardware Architecture, and Methodology Brief

---

## 1. Executive Summary & Clinical Context

Organ transplantation is a time-critical surgical intervention where the viability of donated organs depends on strict environmental stabilization during transit between donor and recipient hospitals. 

### The Problem
- **Limitations of Conventional Iceboxes:** In many regions (including across India), organs are transported in standard, passive hard-cooler iceboxes. These lack continuous temperature regulation, real-time observability, and handling trauma tracking. As ice melts or ambient temperatures fluctuate (often exceeding 35°C–40°C during Indian summers), organs risk warm ischemic decay ($>8^\circ\text{C}$) or irreversible frostbite crystallization ($<0^\circ\text{C}$).
- **The Cost Barrier:** Commercial automated hypothermic machine perfusion systems (e.g., TransMedics OCS, OrganOx) provide active control but cost upwards of **$40,000 to $80,000 (~₹35–₹65 Lakhs)** with expensive single-use disposable sets. They are inaccessible for most public and regional hospitals.

### The ORBITA Solution
**ORBITA** is an affordable, intelligent retrofit module designed to mount directly onto standard organ transport boxes. Built on the **ESP32 microcontroller**, it delivers:
1. Continuous multi-sensor environmental and kinematic monitoring.
2. Automated closed-loop thermoelectric (Peltier) cooling to preserve the optimal hypothermic preservation window ($2^\circ\text{C} - 8^\circ\text{C}$).
3. Cellular IoT (4G LTE) and GPS telemetry for hospital dashboard integration.
4. An analytical and predictive **Transport Risk Index (TRI)** that alerts surgical teams in advance if an organ is in danger of primary graft dysfunction (PGD).

---

## 2. System Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                          ORBITA SYSTEM STACK                           │
└────────────────────────────────────────────────────────────────────────┘

 [1. SENSOR SUITE]
  ├── 2× 7Semi DS18B20 Waterproof Probes (Core / Saline Container Temp)
  ├── DHT22 AM2302 (or SHT31) (Chamber Relative Humidity & Ambient Temp)
  ├── MPU-6050 3-Axis Accelerometer & Gyro (Shock > 2g & RMS Vibration)
  ├── Reed Switch 2×14mm + Neodymium Magnet (Lid Breach & Open Duration)
  ├── INA219 I2C Monitor (Battery Voltage, Current Draw & SoC)
  └── NEO-6M GPS with EPROM (Location, Speed, Route Tracking & ETA)
                             │
                             ▼
 [2. EDGE COMPUTE & ACTUATION - ESP32-WROOM-32 (38-Pin)]
  ├── FreeRTOS Task Scheduling (Dual-Core Processing)
  ├── Sensor Fusion, SSD1306 0.96" OLED Readout & 5V Active Buzzer (TRI > 50)
  ├── Edge Baseline TRI Computation
  └── Closed-Loop PWM PID Control via DFRobot Gravity 20A MOSFET
         │
         ├──► Pro-Range TEC1-12706 Peltier Module (6A) + Aluminum Heatsinks
         └──► 12V Dual Cooling Fans (Hot/Cold Side Dissipation)
                             │
                             ▼
 [3. CONNECTIVITY & TELEMETRY]
  └── A7672S 4G LTE GSM Modem (MQTT / HTTPS) [or ESP32 Wi-Fi for Bench Demo]
                             │
                             ▼
 [4. CLOUD & HOSPITAL DASHBOARD]
  ├── Cloud Real-Time Telemetry Broker & Anomaly Classifier
  ├── Predictive TRI Projection at Estimated Time of Arrival (ETA)
  └── Automated WhatsApp / SMS / Webhooks Alerting to Surgical Teams
```

---

## 3. Hardware Bill of Materials (Robu.in Shopping List)

All components are selected for high market availability on Robu.in, low power consumption, and affordability.

### Sensors (~₹1,326)

| Component | Qty | Functional Role | Est. Cost (INR) |
| :--- | :---: | :--- | :---: |
| **7Semi DS18B20 Waterproof Temperature Sensor Probe (1m)** | ×2 | Redundant core saline/organ temperature sensing (~₹291 each) | ~₹582 |
| **DHT22 AM2302 Digital Temperature & Humidity Sensor Module** *(or SHT31)* | ×1 | Chamber relative humidity and ambient baseline temperature | ~₹112 |
| **MPU-6050 3-Axis Accelerometer & Gyro Sensor** | ×1 | Drop/impact ($>2g$) and RMS road vibration sensing | ~₹154 |
| **NEO-6M GPS Module with EPROM** | ×1 | Live location, speed, route tracking, and ETA projection | ~₹279 |
| **INA219 I2C Bi-Directional Current & Power Monitoring Module** | ×1 | Battery voltage, current draw, and state of charge | ~₹100 |
| **Reed Switch 2×14mm Normally Open Magnetic Sensor (10 pcs)** | 1 pack | Lid breach/tamper count and open duration | ~₹99 |

### Compute, Cooling, Connectivity & Display (~₹4,630 with 4G / ~₹1,461 Wi-Fi Only)

| Component | Qty | Functional Role | Est. Cost (INR) |
| :--- | :---: | :--- | :---: |
| **ESP32-WROOM-32 38-Pin Development Board** | ×1 | Main dual-core FreeRTOS controller (sensor polling, PID loop, edge TRI, Wi-Fi) | ~₹449 |
| **Pro-Range TEC1-12706 40×40mm Thermoelectric Peltier Module (6A)** | ×1 | Active closed-loop cooling element | ~₹225 |
| **DFRobot Gravity MOSFET Power Controller (20A, 3.3V–10V logic)** | ×1 | PWM actuator driver to switch the 12 V Peltier from the ESP32 | ~₹479 |
| **4G LTE GSM Modem (A7672S)** *(optional—skip for a Wi-Fi bench demo)* | ×1 | Cellular 4G MQTT/HTTPS telemetry | ~₹3,169 |
| **LM2596 2A Buck Step-Down Converter Module (with LED Voltmeter)** | ×1 | Steps 12 V battery power down to 5 V for logic and sensors | ~₹129 |
| **0.96" Yellow-Blue I2C OLED Display Module (SSD1306)** | ×1 | Local live temperature and edge TRI readout | ~₹179 |

### Supporting Accessories to Add to Cart
- **18650 Li-ion Cells** (×3) + **3×18650 Series Cell Holder** (~₹129) + **3S 20A Li-ion BMS Board** — 12 V portable battery pack
- **Aluminum Heatsinks** (×2, 40×40 mm or larger) + **12 V Cooling Fans** (×2) + **Thermal Paste** — Required hot/cold side cooling for the Peltier
- **5 V Active Buzzer** — Local audible alarm when edge TRI > 50
- **Small Neodymium Magnet** — Triggers the lid-open reed switch
- **4.7 kΩ Resistor** — Pull-up resistor for the DS18B20 1-Wire bus
- **Jumper Wires, Breadboard / Perfboard, and Insulated Hard Box** — Wiring and prototype enclosure

> **Priced Robu.in Subtotal (incl. ~₹129 cell holder):** **~₹2,916** (Wi-Fi bench demo) or **~₹6,085** (full 4G LTE prototype), plus remaining supporting accessories.

---

## 4. Dataset Acquisition & Synthesis Strategy

Because clinical human organ transport telemetry is legally protected and unavailable in public databases, the project employs a **3-tier hybrid data engineering strategy**:

### Tier 1: Hardware-in-the-Loop (HIL) Empirical Logging
Construct physical prototype boxes and log multi-sensor runs using thermal surrogates (chilled saline bags, gel ice packs, or animal tissue):
- **Nominal Baseline:** Maintained at 2°C–6°C on road trips.
- **Thermal Stress Runs:** Peltier deactivated in high ambient temperatures (35°C–42°C) to record passive thermal decay curves.
- **Kinematic Stress Runs:** Controlled vehicle transit over potholes, sudden braking, and speed bumps.
- **Hermetic Breaches:** Periodic lid openings (5s to 60s) to observe convective heat influx.

### Tier 2: Thermodynamic Physics Simulation (Data Augmentation)
A Python-based kinetic simulator generates 100,000+ synthetic transport trajectories for training machine learning models:
1. **Newton’s Law of Cooling & Active Thermal Flux:**
   $$\frac{dT_{in}}{dt} = -k (T_{in} - T_{ambient}) + Q_{active}$$
2. **Kinematic Shocks:** Modeled via Poisson point processes with Gaussian acceleration amplitudes.
3. **Cold Ischemia Time (CIT) Decay Constants:** Scaled to clinical organ degradation curves.

### Tier 3: Cross-Domain Cold-Chain Benchmarks
Transfer learning using open-access biomedical logistics datasets:
- **WHO PQS Vaccine Cold-Chain Databases:** Time-Out-of-Refrigeration (TOR) curves for 2°C–8°C compliance.
- **Kaggle IoT Cold Chain Datasets:** Road vehicle vibration, ambient humidity, and transit telemetry.
- **Clinical Literature (UNOS / ISHLT / NOTTO):** Odds-ratio tables mapping Cold Ischemia Time to graft survival rates.

---

## 5. Transport Risk Index (TRI) Mathematical Model

The **Transport Risk Index (TRI)** provides a normalized score from **0 (Optimal Condition)** to **100 (Critical Graft Degradation / Non-Viable)**.

### Master Composite Equation
$$TRI(t) = \min\Big(100, \; \sum_{i=1}^4 w_i \cdot S_i(t)\Big)$$

$$TRI(t) = \min\Big(100, \; 0.40 \cdot S_{temp}(t) + 0.30 \cdot S_{time}(t) + 0.15 \cdot S_{shock}(t) + 0.15 \cdot S_{lid}(t)\Big)$$

---

### Component Formulations

#### 1. Thermal Degradation Penalty ($S_{temp}$)
Combines instantaneous piecewise temperature excursion ($\Delta T$) with cumulative thermal degree-minute debt above optimal storage ($4^\circ\text{C}$):

$$\Delta T(t) = \begin{cases} 
100, & T(t) \le 0^\circ\text{C} \quad \text{[Freezing / ice crystallization risk]} \\
0, & 2^\circ\text{C} \le T(t) \le 6^\circ\text{C} \quad \text{[Optimal hypothermic window]} \\
\frac{T(t) - 6}{2} \cdot 40, & 6^\circ\text{C} < T(t) \le 8^\circ\text{C} \quad \text{[Guarded thermal drift]} \\
40 + 60\left(1 - e^{-0.4(T(t)-8)}\right), & T(t) > 8^\circ\text{C} \quad \text{[Warm ischemic decay]}
\end{cases}$$

$$S_{temp}(t) = 0.70 \cdot \Delta T(t) + 0.30 \cdot D_{accum}(t)$$

$$D_{accum}(t) = \min\left(100, \; \lambda \int_0^t \max(0, \, T(\tau) - 6) \, d\tau\right)$$

#### 2. Cold Ischemia Time Exhaustion ($S_{time}$)
Represents non-linear cellular ATP exhaustion relative to the maximum allowable Cold Ischemia Time ($CIT_{max}$):

$$S_{time}(t) = 100 \times \left( \frac{t_{elapsed}}{CIT_{max}} \right)^2$$

- **Heart / Lung:** $CIT_{max} = 6 \text{ hours}$
- **Liver:** $CIT_{max} = 12 \text{ hours}$
- **Kidney:** $CIT_{max} = 30 \text{ hours}$

#### 3. Kinematic Shock & Vibration Penalty ($S_{shock}$)
Detects peak $g$-forces above tissue shear tolerance ($g_{thresh} = 2.0g$) plus continuous RMS road vibration:

$$S_{shock}(t) = \min\left(100, \; \mu \sum_{k=1}^{K} (g_k - 2.0)_+^2 + \nu \cdot \text{RMS}_{vib}\right)$$

Where $g_k = \frac{\sqrt{a_x^2 + a_y^2 + a_z^2}}{9.81\text{ m/s}^2}$ and $(x)_+ = \max(0, x)$.

#### 4. Lid Integrity & Tamper Penalty ($S_{lid}$)
Penalizes chamber exposure to airborne pathogens and convective ambient heat:

$$S_{lid}(t) = \min\Big(100, \; 30 \cdot N_{open} + 0.5 \cdot t_{open\_seconds}\Big)$$

---

### Clinical Risk Categorization

| TRI Range | Classification | Clinical Implications & Protocol |
| :---: | :---: | :--- |
| **0 – 24** | **OPTIMAL** | Environmental parameters within gold-standard targets. Normal surgical prep. |
| **25 – 49** | **GUARDED** | Minor thermal drift or elevated vibration. Telemetry inspection advised. |
| **50 – 74** | **ELEVATED** | Noticeable ischemic debt or extended transit. Surgical team alerted for post-reperfusion support. |
| **75 – 100** | **CRITICAL** | Severe thermal breach or $CIT_{max}$ exceeded. High likelihood of primary graft failure. |

---

## 6. Software Architecture & Telemetry Pipeline

### ESP32 Firmware (FreeRTOS Tasks)
1. **`Task_SensorPoll` (Core 0, 10 Hz):** Reads I2C (`MPU-6050`, `INA219`), 1-Wire (`7Semi DS18B20` with 4.7 kΩ pull-up), digital (`DHT22`), GPIO (`Reed Switch`), and UART (`NEO-6M GPS`).
2. **`Task_ThermalPID` (Core 0, 2 Hz):** Computes PWM duty cycle for the `DFRobot Gravity 20A MOSFET` driving the `TEC1-12706 Peltier` based on $e(t) = T_{target} - T_{actual}$.
3. **`Task_EdgeTRI` (Core 1, 0.2 Hz):** Computes edge TRI score, updates the `0.96" SSD1306 OLED`, and triggers the `5 V Active Buzzer` if $TRI > 50$.
4. **`Task_TelemetryUplink` (Core 1, 0.1 Hz):** Transmits compressed JSON payload via MQTT/HTTPS over the `A7672S 4G LTE GSM Modem` (or built-in ESP32 Wi-Fi for bench demos).

### Standard Telemetry JSON Payload Format
```json
{
  "device_id": "ORBITA-ESP32-001",
  "organ_type": "KIDNEY",
  "timestamp": 1728919200,
  "telemetry": {
    "temp_core_c": 4.1,
    "temp_ambient_c": 32.4,
    "humidity_pct": 88.5,
    "peak_g": 0.85,
    "rms_vib": 0.12,
    "lid_open_count": 0,
    "lid_is_open": false,
    "battery_pct": 92.4,
    "gps": {
      "lat": 12.9716,
      "lon": 77.5946,
      "speed_kmh": 64.2
    }
  },
  "analytics": {
    "elapsed_cit_hours": 3.2,
    "edge_tri": 12.4,
    "risk_level": "OPTIMAL"
  }
}
```

---

## 7. Collaborator Roles & Next Steps

| Workstream | Key Responsibilities | Primary Deliverables |
| :--- | :--- | :--- |
| **Embedded Hardware** | Breadboard prototyping, sensor wiring, power management | Working ESP32 prototype circuit with 12V battery integration |
| **Thermal & Mechanical** | Cold box chassis integration, Peltier heatsink airflow ducting | Insulated prototype chassis with Peltier mounting |
| **Firmware Development** | FreeRTOS tasks, PID temperature regulation, sensor drivers | Complete ESP32 C++/Arduino firmware codebase |
| **Data & AI Modeling** | Synthetic data generation, ML classifier tuning, TRI calibration | Validated Python ML pipeline and edge-optimized weights |
| **Web & Cloud Dashboard** | MQTT broker setup, web dashboard UI, SMS/WhatsApp alert hookups | Real-time tracking dashboard for hospital teams |
