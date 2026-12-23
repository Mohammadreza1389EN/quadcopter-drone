# 🚁 Smart Quadcopter Project
### C++ Flight Control System | ATmega2560 | ESP8266 Wi-Fi

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Arduino_Mega-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Communication-ESP8266-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/Control-PID-blue?style=for-the-badge" />
</p>

<p align="center">
  <b>A custom-built quadcopter controlled through a smartphone, without a traditional RC transmitter.</b>
</p>

---

## 📌 Overview

This project is my first custom-built quadcopter, developed using **C++** with a dedicated flight control system based on the **ATmega2560** microcontroller.

The system combines embedded programming, sensor processing, PID-based stabilization, wireless communication, and a custom mobile application.

The **ESP8266** provides Wi-Fi communication between the quadcopter and the smartphone, while the ATmega2560 handles the flight-control logic and sensor processing.

The project also includes a custom-designed frame, 3D-printed using ABS filament, and a separate gripper-equipped version.

## 📷 Project Gallery

<p align="center">
  <img src="https://asadidev.ir/images/quadcopter.jpg" alt="Smart Quadcopter" width="75%" />
</p>

## ⚙️ Hardware Specifications

| Category | Component | Specification |
|:---|:---|:---|
| **Flight Control** | Main Controller | ATmega2560 |
| **Communication** | Wi-Fi Module | ESP8266 |
| **Sensors** | IMU | MPU6050 (6-Axis Gyroscope & Accelerometer) |
| **Propulsion** | Motors | 4 × Brushless 1000KV |
| **Propulsion** | ESCs | 30A Brushless ESCs |
| **Propulsion** | Propellers | 9.5-inch |
| **Power System** | Battery | 3S LiPo, 2200mAh, 35C |
| **Structure** | Frame Material | 3D-Printed ABS |
| **Dimensions** | Frame Size | 49 × 49 cm |
| **Weight** | Final Weight | 1103g |
| **Navigation** | GPS | Basic Positioning Accuracy |

## 🧠 System Architecture

### 1. Flight Control

The ATmega2560 acts as the main flight controller and manages the core flight-control operations.

- IMU data processing
- PID-based flight stabilization
- Flight-control logic
- Motor-control management

### 2. Sensor Processing

The MPU6050 provides accelerometer and gyroscope measurements for the flight-control system.

GPS is also integrated to provide basic location information.

### 3. Wireless Communication

The ESP8266 establishes a Wi-Fi connection between the quadcopter and the mobile application.

- Wireless command communication
- Mobile-to-quadcopter data exchange
- System status communication

### 4. Mobile Application

A custom mobile application was developed to communicate with and control the quadcopter.

The application provides a smartphone-based interface instead of relying on a conventional RC transmitter.

## 🚀 Key Features

- Custom flight controller based on ATmega2560
- PID-based stabilization
- MPU6050 sensor integration
- ESP8266 Wi-Fi communication
- Smartphone-based control
- GPS location information
- 3D-printed ABS frame
- Additional gripper-equipped configuration

## 🧪 Development & Testing

The quadcopter was developed through multiple design, implementation, and testing stages.

- Built and tested multiple prototypes.
- Developed custom flight-control firmware in C++.
- Implemented wireless communication with ESP8266.
- Integrated sensor processing and PID-based stabilization.
- Tested different configurations and flight behavior.
- Achieved stable flight in the final version.

## 🔧 Future Improvements

Potential areas for further development include:

- Improving GPS positioning accuracy.
- Expanding telemetry capabilities.
- Improving software architecture and modularity.
- Enhancing sensor processing and system monitoring.

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/ATmega2560-1E90FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ESP8266-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/MPU6050-555555?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PID_Control-4169E1?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Wi--Fi-0088CC?style=for-the-badge&logo=wifi&logoColor=white" />
</p>
