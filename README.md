# 🚴 Smart Bike Fall Detection and Accident Alert System

<p align="center">
  <img src="images/project-banner.png" alt="Smart Bike Accident Alert System" width="100%">
</p>

<h2 align="center">Detect Accidents. Alert Instantly. Save Lives.</h2>

<p align="center">
  <img src="https://img.shields.io/badge/Theme-Protecting%20Two--Wheeler%20Riders-2563EB?style=for-the-badge">
  <img src="https://img.shields.io/badge/ESP32-IoT-0EA5E9?style=for-the-badge&logo=espressif">
  <img src="https://img.shields.io/badge/GPS-NEO--6M-16A34A?style=for-the-badge">
  <img src="https://img.shields.io/badge/GSM-SIM800L-F59E0B?style=for-the-badge">
</p>

---

## 1. 🎯 THEME AND PROBLEM

**Selected Challenge Theme: Protecting Two-Wheeler Riders and Pedestrians**

Road accidents are a major concern, especially for two-wheeler riders. During an accident, the rider may become unconscious or unable to contact family members or emergency services.

Delayed emergency communication can make it difficult for victims to receive timely assistance.

### Problem Statement

Traditional motorcycles do not generally have an automatic accident detection and emergency notification system. There is a need for an affordable smart system that can detect potential bike falls and notify emergency contacts with location information.

### Our Goal

To develop an IoT-based motorcycle safety system that detects potential accidents and automatically sends emergency alerts with GPS location information.

---

## 2. 💡 SOLUTION OVERVIEW

The **Smart Bike Fall Detection and Accident Alert System** is an IoT-based safety solution developed using an ESP32 microcontroller.

The system integrates an MPU6050 accelerometer and gyroscope sensor to monitor bike movement, acceleration and tilt.

When a potential accident is detected, the NEO-6M GPS module retrieves the geographical coordinates, and the SIM800L GSM module sends an emergency SMS containing a Google Maps location link to registered emergency contacts.

### Key Features

- Automatic potential accident detection.
- Continuous movement and tilt monitoring.
- GPS-based location retrieval.
- Emergency SMS notification.
- Google Maps location sharing.
- ESP32-based embedded system.
- Automatic notification to registered contacts.

### Hardware Components

| Component | Function |
|---|---|
| ESP32 DevKit | Main microcontroller |
| MPU6050 | Accelerometer and gyroscope |
| NEO-6M GPS | Location tracking |
| SIM800L GSM | Emergency SMS |
| 18650 Battery | Power supply |
| LM2596 | Voltage regulation |

---

## 3. ⚙️ HOW IT WORKS

### System Architecture

```text
         SMART BIKE
              |
              v
        MPU6050 SENSOR
      (Acceleration / Tilt)
              |
              v
            ESP32
              |
      ACCIDENT DETECTION
              |
              v
          GPS MODULE
           NEO-6M
              |
      LOCATION RETRIEVAL
              |
              v
          GSM MODULE
           SIM800L
              |
              v
        EMERGENCY SMS
              |
              v
      REGISTERED CONTACTS
              |
              v
       GOOGLE MAPS LINK
```

### Working Process

**Step 1 – System Initialization**

The ESP32 initializes the MPU6050, GPS and GSM modules.

**Step 2 – Motion Monitoring**

The MPU6050 continuously monitors acceleration and bike orientation.

**Step 3 – Accident Detection**

The ESP32 analyzes sensor readings and checks for sudden impact and significant tilt using predefined threshold values.

**Step 4 – GPS Location Retrieval**

When a potential accident is detected, the NEO-6M GPS module retrieves the geographical coordinates.

**Step 5 – Emergency Notification**

The SIM800L GSM module sends an emergency SMS to the registered contact number.

**Step 6 – Location Sharing**

The emergency message includes a Google Maps link containing the retrieved latitude and longitude.

### Circuit Connections

**MPU6050 to ESP32**

| MPU6050 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

**NEO-6M GPS to ESP32**

| GPS | ESP32 |
|---|---|
| TX | GPIO 16 |
| RX | GPIO 17 |
| GND | Common GND |
| VCC | Suitable module supply |

**SIM800L to ESP32**

| SIM800L | ESP32 |
|---|---|
| TXD | GPIO 26 |
| RXD | GPIO 27 |
| GND | Common GND |
| VCC | External regulated 4.0V supply |

> ⚠️ **Power Warning:** SIM800L requires a stable power supply capable of handling approximately 2A peak current. Never connect it directly to the ESP32 3.3V output. Ensure common ground and compatible UART signal levels.

---

## 4. 🚀 SETUP AND RUN

### Software Requirements

- Arduino IDE
- ESP32 Board Package
- TinyGPSPlus Library
- Arduino C++
- USB Cable

### Installation Steps

**Step 1:** Download Arduino IDE.

https://www.arduino.cc/en/software

**Step 2:** Install the ESP32 board package.

**Step 3:** Open Arduino IDE Library Manager and install:

`TinyGPSPlus by Mikal Hart`

**Step 4:** Connect the hardware according to the circuit connections.

**Step 5:** Configure the emergency contact number in the Arduino program.

```cpp
String emergencyNumber = "+91XXXXXXXXXX";
```

Replace the placeholder with the intended emergency contact number.

**Step 6:** Upload the program to ESP32.

**Step 7:** Open Serial Monitor at 115200 baud.

**Step 8:** Verify the MPU6050, GPS and GSM modules individually before integrated testing.

---

## 5. 🔩 DATA OR COMPONENTS AND COST

### Bill of Materials

| Component | Quantity | Estimated Cost |
|---|---:|---:|
| ESP32 DevKit | 1 | ₹450 |
| MPU6050 | 1 | ₹150 |
| NEO-6M GPS | 1 | ₹350 |
| SIM800L GSM | 1 | ₹450 |
| 18650 Battery | 1 | ₹150 |
| LM2596 Buck Converter | 1 | ₹100 |
| Connecting Wires | 1 Set | ₹100 |
| SIM / Recharge Allowance | 1 | ₹100 |
| **Total Estimated Cost** | | **₹1,850** |

*Note: These are approximate estimates. Actual prices may vary depending on suppliers and component availability.*

### Data Collected

| Module | Data |
|---|---|
| MPU6050 | Acceleration and orientation |
| NEO-6M | Latitude and longitude |
| SIM800L | GSM communication status |
| ESP32 | Sensor processing and control |

The current prototype uses sensor readings and predefined threshold-based accident detection.

---

## 6. 📊 RESULTS AND TESTING

### Testing Procedure

| Test Case | Expected Result |
|---|---|
| MPU6050 Initialization | Sensor detected |
| GPS Communication | GPS data received |
| GSM Communication | AT command response |
| Normal Bike Movement | No emergency alert |
| Simulated Impact and Tilt | Potential accident detected |
| GPS Location Retrieval | Coordinates obtained |
| SMS Notification | Emergency message delivered |

### Sample Emergency SMS

```text
🚨 EMERGENCY ALERT!

Possible bike accident detected.

Location:

https://maps.google.com/?q=LATITUDE,LONGITUDE
```

*The coordinates above are placeholders.*

### Limitations

- GPS reception may be weak indoors.
- GSM communication depends on network availability.
- Threshold-based detection may generate false alerts.
- Detection accuracy requires further calibration.
- The prototype is not a certified emergency safety device.

---

## 7. 🎥 DEMO AND PITCH LINKS

### Project Demonstration

| Resource | Link |
|---|---|
| Project Demo Video | Add Google Drive Video Link |
| Pitch Deck | Add PDF / PPT Link |
| Circuit Diagram | Add Circuit Diagram Link |
| Complete Project ZIP | Add Google Drive ZIP Link |

### Demo Video Structure

- **First 20 Seconds:** Explain the road safety problem.
- **Next 70 Seconds:** Demonstrate the working hardware and accident detection.
- **Last 30 Seconds:** Show emergency SMS and GPS location sharing.

**Maximum video duration: 2 minutes.**

---

## 8. 👩‍💻 TEAM

### Project Team and Contributions

| Team Member | Role | Contributions |

| **Suhita D** | Team Leader & Project Coordinator | Project planning, team coordination, problem identification and overall project management. |
| **Swetha S** | Hardware Integration & Testing | Hardware component connections, circuit assembly, sensor integration and prototype testing. |
| **Sowmiya V** | Research & Documentation | Research, technical documentation, project report preparation and presentation design. |
| **Jothshana K** | Embedded System & IoT Developer | ESP32 programming, MPU6050 integration, GPS and GSM communication, accident detection logic and system integration. |


### Technologies Used

- ESP32
- Embedded C / C++
- Arduino IDE
- IoT Technology
- GPS Technology
- GSM Communication
- MPU6050 Sensor

---

## 🔮 FUTURE ENHANCEMENTS

- Machine learning-based accident classification.
- Mobile application integration.
- Real-time GPS tracking.
- Cloud-based accident data storage.
- Emergency cancellation button.
- Automatic emergency calling.
- Improved detection accuracy.

---

## 🏁 CONCLUSION

The Smart Bike Fall Detection and Accident Alert System demonstrates how IoT and embedded technologies can improve motorcycle safety.

By integrating ESP32, MPU6050, GPS and GSM modules, the system aims to detect potential accidents and automatically notify emergency contacts with location information.

This project provides an affordable proof of concept for intelligent accident detection and emergency communication.

---

<p align="center">
  <h2>🚦 DETECT ACCIDENTS. ALERT INSTANTLY. SAVE LIVES.</h2>
  <b>Smart Technology for a Safer Ride.</b>
</p>

<p align="center">
  ⭐ If you like this project, please star our repository!
</p>

**Developed for the challenge theme: Protecting Two-Wheeler Riders and Pedestrians.**
