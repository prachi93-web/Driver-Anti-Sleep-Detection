
# 🚗 Driver Anti-Sleep Detection

**Arduino-based driver drowsiness detection system that alerts with buzzer and motor to prevent accidents.**

---

## 📌 Project Description

This project is designed to **detect driver drowsiness** and alert them instantly to prevent accidents. It uses an **IR eye-blink sensor** to monitor whether the driver’s eyes are open or closed.

* If the eyes remain closed for too long → the **buzzer** and **motor with wheel** are activated to wake up the driver.
* When the eyes open again → the system **resets automatically** and turns off the alerts.

This is a **low-cost, effective, and simple safety system** suitable for cars, trucks, and buses.

---

## 🛠️ Components Used

* Arduino Nano
* IR Eye-Blink Sensor
* Relay Module
* Buzzer
* Motor + Wheel (for vibration alert)
* 9V Batteries
* Switch
* Jumper Wires

---

## 🔄 Working Principle

1. **Eye sensor** detects whether eyes are open or closed.
2. If eyes remain closed → Arduino triggers **relay + buzzer**.
3. Relay activates the motor powered by a 9V battery → vibration alert.
4. System resets once the eyes are open again.

---

## 📸 Project Image

Here is the hardware setup:

![Driver anti sleep](https://github.com/user-attachments/assets/da7b78fa-1d15-4a34-9318-6248b82ebacb)


---

## 🚀 Future Scope

* Camera-based eye tracking using **OpenCV**.
* GSM module integration for **SMS alerts**.
* Seat vibration feedback for stronger alerts.
* Alcohol detection for extra safety.

---
## 🖥️ Software Used

* Arduino IDE
