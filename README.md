# Neo-Vision
Neo Vision (OcuSense) is a real-time eye health monitoring system combining Arduino-based sensors and computer vision. It tracks ambient light, blink rate, and screen distance, providing live feedback via a HUD and storing data for analysis to promote healthy screen usage and reduce eye strain.
Here’s a clean, professional **GitHub project description** you can directly paste into your repo:

---
Demo video:-
https://youtu.be/0HGV9nmVclE

## 👁️ Neo Vision / OcuSense – Eye Health Monitoring System

Neo Vision (OcuSense) is a real-time eye health and environment monitoring system that combines **hardware sensors** and **computer vision** to help users maintain healthy screen habits and reduce eye strain.

The system uses a **dual-layer architecture**:

* A **microcontroller layer (Arduino Nano)** for sensor data acquisition
* A **PC layer (Python)** for data processing, computer vision, and visualization

---

## 🚀 Features

* 💡 **Ambient Light Monitoring**
  Measures surrounding light intensity (lux) using the BH1750 sensor to ensure optimal lighting conditions.

* 👁️ **Blink Detection (Computer Vision)**
  Uses webcam input to detect and count eye blinks, helping identify fatigue and eye strain.

* 📏 **Screen Distance Tracking**
  Measures the distance between the user and screen using a VL53L0X Time-of-Flight sensor to encourage proper posture.

* 📊 **Real-Time HUD (Head-Up Display)**
  Displays live data (light, blink rate, distance) directly on screen.

* 💾 **Data Logging**
  Stores real-time monitoring data in a JSON file for future analysis.

---

## 🧠 System Architecture

```
[ Sensors (BH1750 + VL53L0X) ]
            ↓
     Arduino Nano
            ↓ (Serial USB)
         Python App
   (Processing + CV + HUD)
            ↓
      JSON Data Storage
```

---

## 🛠️ Tech Stack

**Hardware:**

* Arduino Nano (ATmega328P)
* BH1750 Light Sensor
* VL53L0X Distance Sensor
* Webcam

**Software:**

* Python
* OpenCV (for blink detection)
* Serial Communication (PySerial)
* JSON for data storage

---

## 🔌 How It Works

1. Sensors collect **light intensity** and **distance data** via I²C.
2. Arduino sends formatted data over **serial communication**.
3. Python:

   * Reads sensor data
   * Captures webcam frames
   * Runs blink detection
   * Evaluates thresholds
4. A real-time **HUD overlay** displays user health metrics.
5. Data is saved into a local JSON file.

---

## 📈 Use Cases

* Preventing **digital eye strain**
* Improving **workspace ergonomics**
* Monitoring **fatigue during long screen sessions**
* Research and development in **health-tech / IoT**

---

## 🔮 Future Improvements

* Mobile app integration
* AI-based personalized recommendations
* Cloud data storage & analytics
* Notification/alert system

---

## 📌 Author

**Khandker Farhan Hossain**

