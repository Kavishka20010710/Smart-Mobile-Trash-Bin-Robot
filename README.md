<h1 align="center">🤖 Smart Mobile Trash Bin Robot</h1>

<p align="center">
  <img src="Images/Robot.jpeg" alt="Smart Trash Bin Robot" width="80%" style="border-radius: 10px;">
</p>

<p align="center">
  <em>An autonomous robot that brings the trash bin to you, making waste disposal effortless in indoor spaces.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arduino-Project-00979D?style=for-the-badge&logo=arduino&logoColor=white">
  <img src="https://img.shields.io/badge/Robotics-Autonomous-6DB33F?style=for-the-badge&logo=robotframework&logoColor=white">
  <img src="https://img.shields.io/badge/Navigation-Dual_Mode-FF6F00?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>


## 📝 Project Overview

The **Smart Mobile Trash Bin Robot** is an autonomous system designed to tackle the problem of litter in indoor environments like university canteens, hallways, and public areas.

Instead of forcing people to find a static trash can, this robot actively navigates the space, bringing waste disposal directly to the user. It features two distinct navigation modes and an automatic lid for a seamless, hygienic experience.

## ✨ Features

- **🤖 Autonomous Navigation:** Two operational modes for different environments.
- **🗑️ Automatic Lid:** Opens and closes automatically using a servo motor when a user is detected.
- **🛡️ Obstacle Avoidance:** Ultrasonic sensors for safe, collision-free movement.
- **➡️ Line Tracking:** Follows a predefined path for structured routes.
- **📊 LCD Status Display:** Provides real-time system feedback.
- **🔋 Battery Powered:** Fully portable and cordless operation.

## 🎥 Demo

Watch the Smart Mobile Trash Bin Robot in action!

<p align="center">
  <a href="Video/Example.mp4">
    <img src="https://img.shields.io/badge/▶️-Watch_Demo_Video-red?style=for-the-badge&logo=youtube" alt="Watch Demo Video">
  </a>
</p>

> If the video does not play in GitHub, please download it from the `Video` folder.

## 🏗️ System Architecture

The robot is built around an Arduino-based control system that integrates sensors, actuators, and a power management unit.

### Core Modules

```mermaid
graph TD
    A[Arduino UNO/Nano] --> B{Motor Driver};
    B --> C[Left Motor];
    B --> D[Right Motor];
    
    A --> E[Ultrasonic Sensor];
    A --> F[IR Line Sensors];
    A --> G[Servo Motor];
    A --> H[LCD Display];
    
    E --> I[User/Obstacle Detection];
    F --> J[Line Tracking];
    G --> K[Lid Mechanism];
    H --> L[System Status];
    
    M[Battery Pack] --> N[Buck Converter];
    N --> A;
    N --> B;
    N --> H;
```

## 🧭 Navigation Modes

The robot features two distinct navigation modes, selectable via a physical switch.

### 1️⃣ **Line Following Mode**
Perfect for structured environments like hallways or defined service routes. The robot uses its IR sensors to detect and follow a black line on the floor, ensuring consistent and predictable movement.

### 2️⃣ **Random Obstacle Avoidance Mode**
Ideal for open areas like canteens. In this mode, the robot moves freely, using its ultrasonic sensor to detect and navigate around obstacles, ensuring continuous movement and coverage of the area.

## 🖥️ Sensors & Actuators

### 📡 Ultrasonic Sensor (HC-SR04)
- **Detects user hands** near the bin to trigger the lid.
- **Identifies obstacles** for collision avoidance.
- **Monitors trash level** (optional feature) inside the bin.

### 🔦 IR Line Sensors
- **Track the black line** on the floor for guided navigation.
- **Provide feedback** to keep the robot centered on its path.

### ⚙️ Servo Motor (Lid Control)
- **Automatically opens** the lid upon user detection.
- **Closes securely** after a short, pre-defined delay.

## 🔌 Hardware Components

| Component | Quantity | Purpose |
| :--- | :---: | :--- |
| Arduino UNO & Nano | 2 | Main microcontrollers |
| Ultrasonic Sensor (HC-SR04) | 2 | Obstacle & user detection |
| IR Line Tracking Sensor | 2 | Line following |
| Servo Motor | 1 | Automatic lid control |
| LCD Display (16x2 with I2C) | 1 | Status messages |
| TB6612FNG Motor Driver | 1 | Motor control |
| DC Geared Motors | 2 | Drive the robot |
| 18650 Battery Pack | 1 | Power source |
| 5V Buck Converter | 1 | Stable voltage regulation |
| LEDs & Buzzer | - | Status indicators & alerts |
| Robot Chassis | 1 | Robot body & structure |

## 🖼️ Circuit Diagram

<p align="center">
  <img src="Images/circuits diagram .jpeg" alt="Circuit Diagram" width="80%" style="border: 2px solid #555; border-radius: 10px;">
  <br>
  <em>Schematic for the Smart Mobile Trash Bin Robot</em>
</p>

## ⚙️ Working Process

1.  **Power On:** The system initializes all components.
2.  **Mode Select:** A switch determines the navigation mode (Line Following or Obstacle Avoidance).
3.  **Navigation:** The robot begins moving according to the selected mode.
4.  **Continuous Monitoring:** Sensors constantly scan the environment for obstacles and user presence.
5.  **User Detection:**
    - If an object (hand/user) is detected near the bin, the robot **stops**.
    - The servo motor **opens the lid** automatically.
    - The user disposes of the waste.
    - After a short delay, the lid **closes**.
6.  **Resume:** The robot continues its navigation pattern.

## 📁 Project Structure

```
Smart-Mobile-Trash-Bin-Robot/
│
├── README.md               # You are here!
├── document/
│   └── Report_Smart_Mobile_Trash_Bin.pdf   # Full project report
├── Images/
│   ├── circuits diagram .jpeg              # Circuit schematic
│   └── Robot.jpeg                          # Main robot image
└── Video/
    └── Example.mp4                         # Project demo video
```

## 👥 Authors

Developed with ❤️ by Group 11, Higher National Diploma in Software Engineering.

**NIBM School of Computing and Engineering**

- **Tharusha Weerathunga**
- **Kumuditha Liyanage**
- **Kavishka Deshan**

---

<p align="center">
  <i>If you find this project interesting, feel free to ⭐ star the repository!</i>
</p>
