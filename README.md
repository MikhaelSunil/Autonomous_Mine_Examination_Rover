#  GeoScout: Autonomous LiDAR-Based Mine-Mapping Rover

**GeoScout** is an **autonomous rover** designed for **LiDAR-based surface mapping** and **Ground Penetrating Radar (GPR) subsurface analysis** in hazardous underground mines.  
It integrates **ROS 2**, **SLAM**, and **Nav2** for autonomous navigation, combining **Raspberry Pi 5**, **Arduino Mega**, and custom electronics for full autonomy and real-time data acquisition.

---
<img width="593" height="688" alt="image" src="https://github.com/user-attachments/assets/925a0327-a431-4990-b9c5-f4aa4bad44d5" />

## 🧭 Overview

Underground mines are dangerous due to limited visibility, unstable terrain, and toxic gases. GeoScout aims to automate mine mapping to ensure **worker safety** and **mapping accuracy**.

The rover combines:
- **LiDAR** for 2D/3D environmental mapping  
- **GPR** for subsurface composition analysis  
- **ROS 2** for distributed computation and navigation  
- **Custom Rocker-Bogie Suspension** for stability on rugged terrain  

It can operate autonomously in **GPS-denied environments**, mapping both **surface and subsurface** simultaneously.

---

## 🧩 System Architecture

GeoScout integrates four key subsystems:

1. **Mechanical Design**  
   - Six-wheel differential drive  
   - Modified **rocker-bogie suspension** for terrain adaptability  

2. **Sensing and Perception**  
   - **RPLIDAR A1M8** for 360° scanning (12 m range)  
   - **Kinect depth sensor** for 3D point-cloud generation  
   - **Custom GPR module** for underground anomaly detection  

3. **Control and Computation**  
   - **Raspberry Pi 5** — high-level processing, SLAM, and ROS 2 nodes  
   - **Arduino Mega** — low-level motor and sensor control  
   - Communication via **ROS 2 topics** for synchronized operation  

4. **Simulation and Testing**  
   - Simulated in **Gazebo Harmonic** and visualized in **RViz2**  
   - **MATLAB** and **Proteus** used for GPR waveform simulation and validation  

---

## ⚙️ Hardware Components

| Component | Description |
|------------|-------------|
| **Raspberry Pi 5** | Main computing unit running ROS 2 and navigation stack |
| **Arduino Mega & Uno** | Motor, encoder, and GPR signal control |
| **RPLIDAR A1M8** | 2D LiDAR for real-time mapping and obstacle detection |
| **Kinect Sensor** | 3D point cloud localization |
| **GPR System** | AD9833 signal generator + TL072 amplifier + TDA7294 power amplifier |
| **BTS7960 Motor Drivers** | High-current drivers for six-wheel actuation |
| **6 × DC Motors with Encoders** | Precision differential drive |
| **12Ah Li-ion Battery** | Power source for computation and actuation |
| **Custom Chassis** | Aluminum frame with rocker-bogie suspension |

💰 **Total Estimated Cost:** ~₹53,650  

---

## 🧠 Software Stack

| Tool | Purpose |
|------|----------|
| **ROS 2 Jazzy Jalisco** | Core middleware for autonomy and inter-node communication |
| **Gazebo Harmonic** | Physics-based simulation and testing |
| **RViz2** | 3D visualization of mapping and sensor data |
| **Fusion 360** | Mechanical design and CAD modeling |
| **MATLAB** | GPR signal simulation and processing |
| **Proteus** | Electronic subsystem simulation |
| **Arduino IDE** | Embedded control programming |

---

## 🛰️ Key Features

- 🔁 **Autonomous Navigation** using ROS 2 Nav2 stack  
- 🗺️ **SLAM Mapping** with LiDAR and Kinect depth fusion  
- 🌌 **Subsurface Imaging** via custom-built Ground Penetrating Radar  
- ⚙️ **PID Motor Control** with encoder feedback  
- 💻 **Multi-controller System** — Raspberry Pi 5 + Arduino Mega integration  
- 📡 **ROS 2 Topic-based Communication** between sensors and motors  
- 🧱 **Simulation-First Design** using Gazebo and RViz2  

---
<img width="659" height="297" alt="image" src="https://github.com/user-attachments/assets/8a8d3535-33fa-4c0a-8200-6d00b38a6f44" />

## 🧪 Simulations and Results

### 🔹 Rover Models
- **Model V1** – Initial prototype (stability issues at center of mass)  
- **Model V2** – Refined design with improved traction and stability  

### 🔹 ROS & Gazebo Results
- **SLAM Mapping:** Real-time LiDAR-based environment mapping  
- **Navigation:** Successful autonomous traversal of obstacle-filled terrain  
- **Subsurface Visualization:** GPR data visualized in RViz2  

### 🔹 Physical Implementation
- Fully fabricated chassis  
- Onboard ROS integration  
- Live SLAM mapping validated via RViz2  

---

## 🧠 Ground Penetrating Radar (GPR) Subsystem

**Purpose:** To detect underground voids, cracks, and buried structures.  
**Working Principle:**
- Transmits chirp signal via **AD9833 DDS generator**  
- Amplified using **TL072** (signal) and **TDA7294** (power) stages  
- Reflected waves received, processed, and visualized in ROS  
- Data analyzed for phase and amplitude shifts to locate subsurface anomalies  

---

## 🔮 Future Enhancements

- 🤖 Integration of **AI-based motion planning**  
- 🛰️ **Multi-modal sensing** — CO₂, CH₄, and temperature sensors  
- 🌐 **Wireless telemetry** (LoRa / Wi-Fi 6) for real-time monitoring  
- 🧠 Advanced **sensor fusion** using Kalman and deep-learning-based SLAM  
- 🧩 **Modular multi-rover collaboration** for large-scale mine coverage  

---

## 🧰 Project Setup (Simulation)

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/GeoScout.git
cd GeoScout
