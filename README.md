**Smart Mobile Trash Bin Robot**

Arduino-based Smart Mobile Trash Bin Robot with dual navigation modes (Line Following + Random Obstacle Avoidance) and automatic lid system.

<p align="center">
  <img src="Images/Robot.jpeg" width="100%">
</p>

<h1 align="center">Smart Mobile Trash Bin Robot</h1>

<p align="center">
Autonomous mobile waste collection robot with dual navigation modes and automatic lid system
</p>

<p align="center">
<img src="https://img.shields.io/badge/Arduino-Robot-blue">
<img src="https://img.shields.io/badge/Project-Robotics-green">
<img src="https://img.shields.io/badge/Navigation-Dual%20Mode-orange">
<img src="https://img.shields.io/badge/Status-Completed-success">
<img src="https://img.shields.io/badge/License-MIT-yellow">
</p>

---

 Table of Contents

- Project Overview  
- Features  
- Project Demo  
- Robot Images  
- System Architecture  
- Navigation Modes  
- Sensors Used  
- Hardware Components  
- Circuit Diagram  
- Working Process  
- Project Structure  
- Authors  
- License  

---

Project Overview

The **Smart Mobile Trash Bin Robot** is an autonomous robotics system designed to improve waste management in indoor environments such as university canteens, corridors, and public areas.

In many crowded environments, trash bins are placed only in fixed locations. People often leave waste on tables or floors instead of walking to the bin.

This project introduces a **mobile trash bin robot** that moves around the environment, making waste disposal easier and reducing litter.

The robot navigates using **two different movement modes** and automatically opens the lid when a user approaches the bin.

---

Features

• Autonomous mobile trash bin system  
• Dual navigation modes  
• Automatic lid opening mechanism  
• Ultrasonic obstacle detection  
• Line tracking navigation  
• LCD status display  
• Battery powered robotic system  
• Designed for indoor waste management environments  

---

Project Demo

Watch the project demonstration video.

[▶ Watch Demo Video](Video/Example.mp4)

If the video does not play in GitHub preview, download it from the **Video folder**.

---

Robot Images

<p align="center">
<img src="Images/Robot.jpeg" width="500">
</p>

---

System Architecture

The system uses an **Arduino-based control system** connected to sensors, motors, and user interface components.

### Main Modules

• Arduino UNO microcontroller  
• Motor driver for robot movement  
• Ultrasonic sensors for detection  
• Line tracking sensors  
• Servo motor for lid mechanism  
• LCD display for system status  
• Battery power system  

---

Navigation Modes

## Line Following Mode

The robot follows a **predefined black line path placed on the floor**.

This mode is suitable for structured environments where the robot needs to follow a specific route.

---

## Random Obstacle Avoidance Mode

The robot moves freely and uses an **ultrasonic sensor to detect obstacles**.

When an obstacle is detected, the robot changes direction and continues moving.

---

Sensors Used

## Ultrasonic Sensor (HC-SR04)

This sensor measures distance using ultrasonic waves.

Functions

• Detect user hand near the bin  
• Detect obstacles during movement  
• Measure trash level inside the bin  

---

IR Line Sensors

Infrared sensors detect the **black line on the floor**.

Functions

• Enable line following navigation  
• Keep the robot on the correct path  

---

Servo Motor (Lid Control)

A servo motor controls the trash bin lid.

Functions

• Automatically open the lid when a user is detected  
• Close the lid after a few seconds  

---

Hardware Components

Main components used in this project

Arduino UNO  
Arduino Nano  
Ultrasonic Sensors  
IR Line Sensors  
Servo Motor  
LCD Display with I2C module  
TB6612FNG Motor Driver  
DC Geared Motors  
LED indicators  
Buzzer  
18650 Battery pack  
5V Buck Converter  
Robot chassis with wheels  

---

Circuit Diagram

<p align="center">
<img src="Images/circuits diagram .jpeg" width="700">
</p>

---

Working Process

1. Robot powers on  
2. Navigation mode is selected using the switch  
3. Robot starts moving  
4. Sensors continuously monitor the environment  
5. If a user is detected near the bin  
6. Robot stops  
7. Lid opens automatically  
8. User disposes waste  
9. Lid closes after a short delay  
10. Robot continues navigation  

---

Project Structure

```
Smart-Mobile-Trash-Bin-Robot
│
│ README.md
│
├── document
│   └── Report_Smart_Mobile_Trash_Bin.pdf
│
├── Images
│   ├── circuits diagram .jpeg
│   └── Robot.jpeg
│
└── Video
    └── Example.mp4
```

---

Authors

Developed by

**NIBM School of Computing and Engineering**  
Higher National Diploma in Software Engineering  

Group 11

Tharusha Weerathunga  
Kumuditha Liyanage  
Kavishka Deshan  

---
