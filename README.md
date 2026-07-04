# Decodelabs-internship-
# 🌱 ESP32 Automated Irrigation Controller

An IoT-based Automated Irrigation Controller developed using the ESP32 microcontroller. The system continuously monitors soil moisture and automatically controls a water pump through a relay based on predefined moisture thresholds.

This project is simulated using **Wokwi**.

---

## 📌 Features

- Monitors soil moisture continuously.
- Automatically turns the pump ON when soil is dry.
- Turns the pump OFF when sufficient moisture is detected.
- Displays moisture percentage and pump status through Serial Monitor.
- Uses non-blocking programming with `millis()`.

---

## 🛠 Components Used

- ESP32 Dev Module
- Potentiometer (simulates soil moisture sensor)
- LED (simulates relay/pump)
- 220Ω Resistor
- Jumper Wires
- Wokwi Simulator

---

## ⚙ Working Principle

1. The potentiometer simulates the soil moisture sensor.
2. ESP32 reads the analog value from GPIO 34.
3. The analog value is converted into a moisture percentage.
4. If moisture is below **30%**, the pump turns **ON**.
5. If moisture rises above **45%**, the pump turns **OFF**.
6. The Serial Monitor continuously displays:
   - ADC Value
   - Moisture Percentage
   - Soil Status
   - Pump Status

---

## 📷 Circuit Diagram

> Add your Wokwi circuit screenshot here.

Example:

![Circuit Diagram]<img width="482" height="395" alt="image" src="https://github.com/user-attachments/assets/66cb315a-56ad-4880-8994-16e653ee8b10" />


---

## 🔌 Pin Connections

| Component | ESP32 Pin |
|----------|-----------|
| Potentiometer Output | GPIO 34 |
| LED / Relay | GPIO 18 |
| VCC | 3.3V |
| GND | GND |

---

## 📈 Moisture Logic

| Moisture | Status | Pump |
|----------|--------|------|
| <30% | Dry | ON |
| 30–70% | Normal | Previous State |
| >70% | Wet | OFF |

---

## 📟 Sample Serial Output

```
===================================
AUTOMATED IRRIGATION CONTROLLER
===================================

ADC Value : 3150
Moisture : 23%
Status : DRY
Pump : ON
-----------------------------------

ADC Value : 1450
Moisture : 74%
Status : WET
Pump : OFF
```

---

## 🚀 How to Run

1. Open the project in Wokwi.
2. Start the simulation.
3. Rotate the potentiometer to simulate soil moisture.
4. Observe:
   - LED ON → Pump ON
   - LED OFF → Pump OFF
5. Open the Serial Monitor to view live readings.

---

## 🔮 Future Improvements

- Real soil moisture sensor
- Relay module with DC water pump
- Wi-Fi monitoring using ESP32
- Blynk IoT dashboard
- MQTT communication
- Mobile application
- Automatic irrigation scheduling
- Data logging to cloud

---

## 🎯 Applications

- Smart Agriculture
- Home Gardens
- Greenhouses
- Plant Monitoring Systems
- Precision Farming

---

## 👩‍💻 Author

**Harshini Muppidi**

Electronics and Communication Engineering (ECE)
