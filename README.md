# 🚨 Motorcycle Forward Collision Warning System (FCW)

## 📌 Overview
This project implements a **low-cost Forward Collision Warning (FCW) system for motorcycles**, aiming to enhance rider safety in urban traffic environments.

The system continuously measures the distance to obstacles in front of the vehicle using an **ultrasonic sensor**, processes the data in real time with an **STM32 microcontroller**, and provides **visual and audible warnings** when a potential collision risk is detected.

> 🎯 Target: Affordable, compact, and reliable collision warning solution for motorcycles.

---

## 🧠 System Architecture
![System Block Diagram](Images/system_block.png)

**Main components:**
- **MCU:** STM32F103C8T6 (ARM Cortex-M3)
- **Distance Sensor:** HC-SR04 Ultrasonic Sensor
- **Display:** LCD1602 with I2C module
- **Warning Devices:** LED (Green/Red) & Buzzer
- **Programming & Debug:** ST-Link V2

---

## ⚙️ Hardware Components
| Component | Description |
|---------|------------|
| STM32F103C8T6 | 32-bit MCU, 72MHz |
| HC-SR04 | Ultrasonic distance sensor (2–400 cm) |
| LCD1602 + I2C | Distance & status display |
| LED | Visual warning |
| Buzzer | Audible warning |
| ST-Link V2 | Flash & debug firmware |

---

## 🧩 Software & Tools
- **IDE:** STM32CubeIDE
- **Configuration:** STM32CubeMX
- **Language:** C (Embedded)
- **Libraries:** STM32 HAL Drivers
- **Communication:** GPIO, Timer, I2C

---

## 🔄 Working Principle
1. STM32 triggers the HC-SR04 ultrasonic sensor.
2. The echo pulse width is measured using a timer (µs precision).
3. Distance is calculated:
Distance (cm) = (Time × 0.034) / 2
4. System compares distance with safety threshold.
5. Warning is activated:
- ✅ Safe distance → Green LED ON
- ⚠️ Dangerous distance → Red LED + Buzzer ON
6. Distance & status are displayed on LCD.

---

## 🖥️ Demo & Results
| State | Behavior |
|------|---------|
| Safe Zone (>50 cm) | Green LED, No sound |
| Danger Zone (<50 cm) | Red LED + Buzzer |

![Real Demo](Images/real_demo.jpg)

---

## 📊 Experimental Results
- **Measurement range:** 2 cm – 400 cm
- **Accuracy:** ±3 mm (short range)
- **Response time:** Real-time
- **System stability:** Stable in continuous operation

---

## 🚀 Future Improvements
- Replace ultrasonic sensor with **Radar**
- Add **vehicle speed-based TTC calculation**
- Integrate **wireless communication (BLE/WiFi)**
- Apply **Automotive Functional Safety concepts**

---

## 📂 Project Structure
```text
Core/        → Application code
Drivers/     → STM32 HAL drivers
Hardware/    → Schematic & hardware images
Images/      → Demo & diagrams
Report/      → Full technical report
📄 Documentation
📘 Full technical report:
Embedded System – Collision Warning Report
👨‍💻 Author
Dương Quốc Thịnh
GitHub: https://github.com/YounqThjnk187
LinkedIn: https://www.linkedin.com/in/thjnk-younq-a9bb92380/
Email: duongthinh1807@gmail.com
⭐ If you find this project useful, feel free to give it a star!
