# 🚑 Smart Ambulance IoT System

## 📌 Overview
The **Smart Ambulance IoT System** is a major academic project designed to enhance **emergency medical response** by integrating **IoT-based patient monitoring**, **real-time data transmission**, and **web-based hospital dashboards**.  
The system enables continuous monitoring of patient vitals during ambulance transit and allows hospitals to prepare in advance for incoming emergency cases.

This project focuses on solving real-world challenges such as delayed response times, lack of real-time patient data, and poor coordination between ambulances and hospitals.

---

## 🎯 Objectives
- Enable **real-time monitoring** of patient vital signs during transit  
- Provide **live data access** to hospitals before patient arrival  
- Improve **coordination between paramedics and doctors**  
- Design a **scalable and reliable system architecture** for emergency healthcare  

---

## 🧠 System Architecture
The system is divided into three core layers:

### 1️⃣ Ambulance IoT Module
- IoT sensors collect patient vitals such as:
  - Heart rate & SpO₂  
  - Body temperature  
  - ECG signals  
- A **NodeMCU (ESP8266)** processes sensor data and transmits it wirelessly.

### 2️⃣ Backend Server
- Built using **Django (Python)**  
- Receives real-time sensor data via REST APIs  
- Stores and processes patient data securely  
- Triggers alerts when abnormal readings are detected  

### 3️⃣ Hospital Web Dashboard
- Developed using **React (JavaScript)**  
- Displays live patient vitals and alerts  
- Allows medical staff to monitor patients before arrival  

---

## 🛠 Tech Stack

### Hardware
- NodeMCU (ESP8266)  
- MAX30100 (Heart Rate & SpO₂ Sensor)  
- DHT11 (Temperature Sensor)  
- ECG Sensor  
- OLED Display  

### Software
- **Backend:** Python, Django  
- **Frontend:** React, JavaScript, HTML, CSS  
- **IoT Programming:** Arduino IDE  
- **Database & Cloud:** Firebase  
- **Communication:** REST APIs  
- **Version Control:** Git & GitHub  

---

## ⚙️ Key Features
- Real-time patient vital monitoring  
- Wireless data transmission from ambulance to hospital  
- Web-based dashboard for live visualization  
- Alert generation for critical conditions  
- Modular and scalable system design  

---

## 🧪 Testing & Results
- Sensor readings validated against standard medical devices  
- Stable real-time data transfer with minimal latency  
- Successful synchronization between IoT hardware, backend server, and frontend dashboard  
- System remained reliable under continuous operation and network fluctuations  

---

## 👥 Team & Contribution
This project was developed as a **team-based major academic project**.

**My Contribution:**
- Frontend integration and UI development  
- Data handling and system coordination  
- Project structuring and GitHub version control  
- Supporting backend–frontend communication workflows  

---

## 🚀 Future Enhancements
- Integration of **machine learning models** for risk prediction  
- Advanced traffic signal coordination  
- Cloud deployment for large-scale use  
- Mobile application for doctors and paramedics  

---

## 🔗 Repository
GitHub: https://github.com/hysterical-monk/Smart-Ambulance-IoT

---

## 🏁 Conclusion
The Smart Ambulance IoT System demonstrates an **end-to-end real-world solution** combining **IoT, full stack development, and system design** to improve emergency healthcare services.  
This project highlights practical problem-solving, teamwork, and scalable system implementation in a time-critical domain.
