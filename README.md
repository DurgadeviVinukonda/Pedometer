# 🚶 Pedometer using STM32F429ZIT6

## 📖 Project Overview
This project implements a **Pedometer (Step Counter)** using the STM32F429ZIT6 microcontroller and MPU6050 sensor.

The system detects human steps by analyzing acceleration data and displays the step count in real-time using **Tera Term** via UART.  
Additionally, **LED indicators** are used to provide visual feedback for detected steps.

---

## 🚀 Features
- Real-time step counting  
- Motion-based detection using accelerometer  
- UART output on Tera Term  
- LED indication for step detection  
- Lightweight embedded implementation  

---

## ⚙️ Working Principle
1. MPU6050 reads acceleration data (X, Y, Z)  
2. STM32 processes the data  
3. Step is detected when motion crosses a threshold pattern  
4. Step count is incremented  
5. LED blinks to indicate a detected step  
6. Result is displayed on Tera Term  

---

## 🖥️ Output (Tera Term)

Example output:
```
System Initialized
Step Count: 0
Step Count: 1
Step Count: 2
Step Count: 3
```

---

## 💡 LED Indication
- LED turns ON or blinks whenever a step is detected  
- Provides quick visual confirmation without checking terminal  

---

## 🔌 Hardware Used
- STM32F429ZIT6 Microcontroller  
- MPU6050 (Accelerometer + Gyroscope)  
- LEDs  
- Breadboard and wires  

---

## 🔗 Connections (I2C)

| MPU6050 | STM32 |
|--------|------|
| VCC    | 3.3V |
| GND    | GND  |
| SCL    | PA8  |
| SDA    | PC9  |

---

## 🛠️ Tools Used
- STM32CubeIDE  
- Embedded C  
- HAL Drivers  
- Tera Term  

---

## ▶️ How to Run
1. Open in STM32CubeIDE  
2. Build & flash the code  
3. Connect MPU6050 via I2C  
4. Connect LED to GPIO pin  
5. Open Tera Term (set baud rate, e.g., 115200)  
6. Observe step count and LED indication  

---

## 🎯 Applications
- Fitness tracking  
- Wearable devices  
- Health monitoring  

---
