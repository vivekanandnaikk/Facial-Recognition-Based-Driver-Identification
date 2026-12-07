# Facial Recognition-Based Driver Identification in ADAS

![Project](https://img.shields.io/badge/Domain-Automotive%20Embedded%20Systems-blue)
![Python](https://img.shields.io/badge/Language-Python-yellow)
![Embedded C](https://img.shields.io/badge/Language-Embedded%20C-green)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205-red)
![Microcontroller](https://img.shields.io/badge/Controller-STM32-orange)

## Overview

The **Facial Recognition-Based Driver Identification in ADAS** project aims to develop a real-time facial authentication system for identifying authorized drivers in automotive environments.

The system uses a USB webcam connected to a Raspberry Pi 5 to capture the driver's face. OpenCV handles image acquisition and processing, while the Dlib-based face-recognition library performs facial encoding and matching against pre-registered driver profiles.

After authentication, the Raspberry Pi communicates the recognition result to an STM32 microcontroller through UART. The STM32 acts as the embedded control unit and responds to the received authentication status.

This project demonstrates the integration of computer vision, biometric authentication, embedded systems, and serial communication for automotive applications.

## Objectives

- Develop a real-time facial recognition system for driver identification.
- Authenticate authorized drivers using pre-registered facial data.
- Implement image processing and face recognition using Python, OpenCV, and Dlib.
- Establish UART communication between Raspberry Pi 5 and STM32.
- Use an STM32 microcontroller for embedded control and response handling.
- Explore a cost-effective driver authentication solution for ADAS applications.

## System Architecture

The project follows a hybrid embedded architecture in which the Raspberry Pi handles computationally intensive image processing and the STM32 handles control operations.

```text
             USB WEBCAM
                  |
                  v
          RASPBERRY PI 5
                  |
          Live Video Capture
                  |
                  v
          OPENCV PROCESSING
                  |
                  v
         FACE RECOGNITION
          (Dlib / Python)
                  |
                  v
       DRIVER AUTHENTICATION
                  |
                  v
          UART COMMUNICATION
                  |
                  v
          STM32 MICROCONTROLLER
                  |
                  v
          EMBEDDED CONTROL
                  |
          +-------+-------+
          |               |
          v               v
     ACCESS GRANTED   ALERT / DENIED
```

## Working Principle

### 1. Image Acquisition
A USB webcam connected to the Raspberry Pi continuously captures the driver's face.

### 2. Face Detection
OpenCV processes the captured video frames and identifies facial regions.

### 3. Face Recognition
The Dlib-based face-recognition library extracts facial encodings and compares them with stored encodings of authorized drivers.

### 4. Driver Authentication
The system determines whether the detected face matches an authorized driver profile.

### 5. UART Communication
The Raspberry Pi transmits the authentication result to the STM32 microcontroller using UART serial communication.

### 6. Embedded Control
The STM32 receives the authentication status and performs the corresponding control action, such as activating an indicator or generating an alert.

## Hardware Requirements

| Component | Purpose |
|---|---|
| Raspberry Pi 5 | Image processing and face recognition |
| USB Webcam | Live facial image acquisition |
| STM32 Microcontroller | Embedded control and response handling |
| MicroSD Card | Raspberry Pi OS and data storage |
| Power Supply | Hardware operation |
| UART Connections | Communication between processors |

## Software Requirements

| Software / Technology | Application |
|---|---|
| Python | Face recognition application |
| Embedded C | STM32 firmware |
| OpenCV | Image processing and face detection |
| Dlib | Facial feature processing |
| Face Recognition Library | Facial encoding and matching |
| NumPy | Numerical operations |
| PySerial | UART communication |
| Raspberry Pi OS (64-bit) | Raspberry Pi environment |
| STM32CubeIDE | STM32 firmware development |
| STM32CubeMX | Peripheral configuration |

## Project Structure

```text
Facial-Recognition-Based-Driver-Identification-in-ADAS/
│
├── README.md
│
├── raspberry_pi/
│   ├── enroll.py
│   ├── face_auth.py
│   ├── requirements.txt
│   └── known_faces/
│       └── person_name/
│           └── face.jpg
│
├── stm32/
│   ├── Core/
│   │   ├── Inc/
│   │   │   └── main.h
│   │   └── Src/
│   │       └── main.c
│   │
│   └── STM32_SETUP.md
│
├── docs/
│   ├── system_architecture.png
│   ├── hardware_setup.png
│   └── project_flowchart.png
│
└── .gitignore
```

## Installation and Setup

### Raspberry Pi Setup

Update the Raspberry Pi:

```bash
sudo apt update
sudo apt upgrade -y
```

Install the required packages:

```bash
sudo apt install -y python3-venv python3-pip python3-opencv cmake build-essential
```

Navigate to the Raspberry Pi directory:

```bash
cd raspberry_pi
```

Create a virtual environment:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

### Driver Enrollment

Create a folder for each authorized driver and add a clear facial image.

Example:

```text
known_faces/
├── Driver1/
│   └── face.jpg
└── Driver2/
    └── face.jpg
```

Generate facial encodings:

```bash
python enroll.py --known-dir known_faces --output encodings.pkl
```

### Run Face Recognition

Connect the USB webcam and execute:

```bash
python face_auth.py --encodings encodings.pkl --serial-port /dev/serial0
```

The system captures live video, identifies faces, and sends authentication results through UART.

## UART Communication Protocol

The Raspberry Pi sends authentication messages to the STM32.

| UART Message | Description |
|---|---|
| `AUTH:1` | Authorized driver detected |
| `AUTH:0` | Unauthorized driver or no valid face detected |

**Communication configuration:**

- Baud rate: 115200
- Data bits: 8
- Parity: None
- Stop bits: 1

## STM32 Firmware

The STM32 firmware is developed using Embedded C and STM32 HAL libraries in STM32CubeIDE.

The microcontroller:
- Receives authentication messages through USART/UART.
- Processes the received driver authentication status.
- Controls GPIO outputs based on the received message.
- Provides an interface for future automotive control integration.

The included STM32 example uses USART2 and the on-board green LED (PD12) on the STM32F407G-DISC1 as a basic authentication indicator. It must be merged into a CubeIDE-generated project with the appropriate peripherals configured.

## Results and Performance

The internship report documents approximately **95–97% facial recognition accuracy under stable lighting and environmental conditions** using pre-registered driver profiles.

The prototype was evaluated with variations in:
- Lighting conditions
- Facial angles
- Facial variations
- Recognition response
- UART communication reliability

Recognition performance may decrease under poor lighting, facial occlusion, or significant changes in camera angle.

*The reported accuracy is the result stated in the project report, not a guarantee of performance for every deployment or dataset.*

## Applications

- Driver identification and authentication
- Automotive access-control prototypes
- Driver monitoring systems
- Personalized driver settings
- Smart vehicle security systems
- ADAS and embedded vision applications

## Limitations

- Recognition performance depends on lighting and camera positioning.
- Face coverings and partial occlusions may affect recognition.
- The prototype does not implement production-grade liveness detection.
- Biometric data requires secure storage and controlled access.
- The system is not certified for safety-critical vehicle functions.

## Future Enhancements

- Integrate driver drowsiness and eye-blink detection.
- Improve recognition under low-light conditions.
- Implement liveness detection to reduce spoofing.
- Explore optimized deep-learning models for edge deployment.
- Integrate STM32 with vehicle CAN bus systems.
- Add authentication event logging and monitoring.
- Explore personalized driver settings and vehicle integration.

## Skills and Technologies Demonstrated

- Embedded Systems
- Embedded C Programming
- Python Programming
- STM32 Microcontroller
- Raspberry Pi 5
- UART Serial Communication
- OpenCV
- Dlib
- Computer Vision
- Image Processing
- Biometric Authentication
- STM32CubeIDE
- STM32CubeMX
- Automotive Electronics

## Project Information

| Field | Details |
|---|---|
| Project Title | Facial Recognition-Based Driver Identification in ADAS |
| Internship Organization | L&T Technology Services |
| Location | Mysore |
| Domain | Embedded Systems and Automotive Electronics |
| Processing Platform | Raspberry Pi 5 |
| Control Platform | STM32 Microcontroller |
| Programming Languages | Python and Embedded C |
| Communication | UART |

## Acknowledgement

This project was developed as part of internship training at **L&T Technology Services, Mysore**, with a focus on embedded systems, computer vision, and automotive applications.

## Disclaimer

This repository is an educational and research prototype. It is not a certified automotive security or safety system. The authentication output must not directly control ignition, braking, steering, or other safety-critical vehicle functions. Appropriate security, privacy, liveness detection, and independent safety mechanisms are required before any real-world deployment.
