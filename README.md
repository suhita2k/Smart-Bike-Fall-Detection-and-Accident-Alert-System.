# 🚴 Smart Bike Fall Detection and Accident Alert System

### Detect Accidents. Alert Instantly. Save Lives.

An IoT-based smart motorcycle safety system that detects potential bike falls and accidents and automatically sends emergency SMS alerts with GPS location to registered emergency contacts.

---

## 📌 Project Overview

Road accidents are a major concern, especially when victims are unable to contact emergency services or inform their family members.

The **Smart Bike Fall Detection and Accident Alert System** is designed to improve motorcycle safety by automatically identifying potential accident situations and notifying emergency contacts.

The system uses an ESP32 microcontroller integrated with an MPU6050 accelerometer and gyroscope sensor to monitor bike movement, tilt angle, and sudden impacts.

When a potential accident is detected, the NEO-6M GPS module retrieves the geographical location, and the SIM800L GSM module sends an emergency SMS containing a Google Maps location link to registered contacts.

The main objective is to reduce emergency notification time and help accident victims receive assistance as quickly as possible.

## 🎯 Objectives

- Detect potential motorcycle falls and accidents automatically.
- Monitor bike movement and tilt using an MPU6050 sensor.
- Obtain geographical coordinates using GPS.
- Send emergency SMS notifications using GSM technology.
- Share the accident location through a Google Maps link.
- Improve road safety through IoT-based technology.

## ✨ Key Features

- **Accident Detection:** Detects sudden impact and significant bike tilt.
- **GPS Tracking:** Retrieves latitude and longitude using the NEO-6M GPS module.
- **Emergency SMS:** Sends accident notifications through the SIM800L GSM module.
- **Location Sharing:** Includes a Google Maps link in the emergency message.
- **Automatic Operation:** Works without requiring manual emergency calls.
- **ESP32 Integration:** Uses a single microcontroller to coordinate all modules.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit | Main microcontroller |
| MPU6050 | Accelerometer and gyroscope |
| NEO-6M GPS | Location tracking |
| SIM800L GSM | Emergency SMS communication |
| 18650 Battery | Power supply |
| LM2596 Buck Converter | Voltage regulation |
| Connecting Wires | Hardware connections |
| SIM Card | GSM communication |

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package
- TinyGPSPlus Library
- Wire Library (included with Arduino ESP32 core)
- C++ / Arduino Programming

## 🔌 Circuit Connections

### 1. ESP32 with MPU6050

| MPU6050 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

### 2. ESP32 with NEO-6M GPS

| GPS Module | ESP32 |
|---|---|
| VCC | Suitable module supply |
| GND | GND |
| TX | GPIO 16 |
| RX | GPIO 17 (optional) |

### 3. ESP32 with SIM800L

| SIM800L | ESP32 |
|---|---|
| VCC | External regulated 4.0V supply |
| GND | Common GND |
| TXD | GPIO 26 |
| RXD | GPIO 27 |

**Important Power Considerations:**

- SIM800L requires a stable supply around 4.0V and can draw approximately 2A peak current.
- Do not power SIM800L directly from the ESP32 3.3V pin.
- Connect all module grounds together.
- Ensure suitable voltage-level compatibility for UART connections.
- Verify your SIM card supports an available 2G GSM network before testing.

## ⚙️ Working Principle

The system operates through the following steps:

**Step 1 – System Initialization**

The ESP32 initializes the MPU6050, GPS, and GSM modules.

**Step 2 – Motion Monitoring**

The MPU6050 continuously measures acceleration and bike orientation.

**Step 3 – Accident Detection**

The system checks for sudden impact and significant tilt to identify a potential accident.

**Step 4 – GPS Location Retrieval**

Once a potential accident is detected, the NEO-6M GPS module retrieves the current geographical coordinates.

**Step 5 – Emergency Notification**

The ESP32 communicates with the SIM800L GSM module and sends an emergency SMS to the registered contact number.

**Step 6 – Location Sharing**

The SMS contains a Google Maps link so emergency contacts can view the reported accident location.

## 🔄 System Architecture

```text
       SMART BIKE
           |
           v
      MPU6050 SENSOR
           |
           v
         ESP32
           |
     Accident Detection
           |
           v
       GPS MODULE
        NEO-6M
           |
     Get Coordinates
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
   GOOGLE MAPS LOCATION
```

## 📩 Sample Emergency SMS

```text
EMERGENCY ALERT!

Possible bike accident detected.

Location:
https://maps.google.com/?q=10.9601,78.0766
```

*Note: The coordinates above are illustrative.*

## 🚀 Installation and Setup

### Step 1: Install Arduino IDE

Download Arduino IDE:

https://www.arduino.cc/en/software

### Step 2: Configure ESP32

1. Open Arduino IDE.
2. Install the ESP32 board package.
3. Select your ESP32 development board.
4. Select the correct COM port.

### Step 3: Install Required Library

Open Library Manager and search for:

```text
TinyGPSPlus
```

Install the library by Mikal Hart.

### Step 4: Connect Hardware

Connect the MPU6050, NEO-6M GPS, and SIM800L modules according to the circuit connection tables.

### Step 5: Configure Emergency Number

Open the Arduino source code and replace:

```cpp
String emergencyNumber = "+91XXXXXXXXXX";
```

with the intended emergency contact number.

### Step 6: Upload the Program

1. Connect ESP32 to your computer.
2. Open the project `.ino` file.
3. Select the ESP32 board and COM port.
4. Click Upload.
5. Open Serial Monitor at 115200 baud.

### Step 7: Test the System

Verify each module separately before conducting integrated accident-detection tests.

## 🧪 Testing

| Test | Expected Result |
|---|---|
| MPU6050 initialization | Sensor detected |
| GPS initialization | GPS data received |
| GSM initialization | SIM800L responds to AT commands |
| Normal bike movement | No emergency alert |
| Simulated impact and tilt | Potential accident detected |
| GPS fix | Coordinates retrieved |
| GSM communication | Emergency SMS delivered |

## ⚠️ Limitations

- GPS location may take time to become available, especially indoors.
- GSM communication depends on network availability and SIM compatibility.
- The current prototype uses threshold-based accident detection.
- Normal riding conditions may sometimes trigger false alerts.
- The prototype is not a certified emergency safety device.

## 🔮 Future Enhancements

- Add an accident cancellation button to prevent false alerts.
- Implement machine learning for improved accident classification.
- Integrate a mobile application for real-time monitoring.
- Add cloud-based accident data storage.
- Include live GPS tracking.
- Add automatic emergency calling.
- Improve detection accuracy using additional sensor data.

## 🌍 Applications

- Motorcycle accident detection.
- Smart transportation systems.
- Road safety monitoring.
- Personal vehicle safety.
- Emergency notification systems.
- IoT-based vehicle monitoring.

## 🏁 Conclusion

The Smart Bike Fall Detection and Accident Alert System provides an IoT-based approach to motorcycle accident detection and emergency communication.

By combining ESP32, MPU6050, GPS, and GSM technologies, the project aims to automatically identify potential accident situations and share location information with emergency contacts.

This project demonstrates how embedded systems and IoT technologies can contribute to safer transportation and faster emergency assistance.

## 👩‍💻 Technologies Used

- ESP32
- Embedded C / C++
- Arduino IDE
- IoT
- GPS Technology
- GSM Communication
- MPU6050 Sensor

## 👥 Project Team

- Swetha S
- Suhita D
- Sowmiya V
- Jothshana K

## 📜 License

This project is intended for educational and research purposes. You may use, modify, and improve the source code with appropriate attribution.

---

⭐ If you find this project interesting, consider giving this repository a star!

**Developed with the aim of making roads safer through smart technology.**
