# Facial Recognition-Based Driver Identification for ADAS

**Internship project:** Real-time driver identification and authentication using facial recognition, with a Raspberry Pi 5 for biometric processing and an STM32 for UART-based embedded control.

> **Repository status — documentation and project foundation.** This repository currently contains only documentation; it does not yet include Python source, facial images, enrollment data, STM32 firmware, model files, or a tested dependency manifest.

<p align="center">
  <img src="https://img.shields.io/badge/status-documentation%20foundation-blue" alt="Project status: documentation foundation" />
  <img src="https://img.shields.io/badge/task-driver%20identification-0f766e" alt="Task: driver identification" />
  <img src="https://img.shields.io/badge/platform-Raspberry%20Pi%205-c51a4a" alt="Platform: Raspberry Pi 5" />
  <img src="https://img.shields.io/badge/controller-STM32-03234b" alt="Controller: STM32" />
</p>

## Overview

This project proposes a real-time facial authentication system for identifying authorized drivers in automotive environments. A USB camera captures the driver's face, while OpenCV performs image acquisition and processing and Dlib-based facial recognition extracts and compares facial encodings against a locally stored set of authorized profiles.

After authentication, the Raspberry Pi 5 communicates the result to an STM32 microcontroller through UART. The STM32 receives the status and can perform a corresponding control action, such as enabling an indicator or generating an alert. The design demonstrates the integration of computer vision, biometric authentication, embedded systems, and serial communication for ADAS applications.

## Objectives

- Develop a real-time facial recognition system for driver identification.
- Authenticate authorized drivers using pre-enrolled facial encodings.
- Use OpenCV and Dlib for face detection and facial feature processing.
- Establish reliable UART communication between Raspberry Pi 5 and STM32.
- Use an STM32 microcontroller for embedded response handling.
- Explore a cost-effective driver-authentication prototype for automotive applications.
- Document setup, limitations, biometric privacy considerations, and reproducibility requirements.

## Problem and motivation

Traditional vehicle access mechanisms may rely on shared keys or credentials and do not establish that a specific authorized person is present. A camera-based system can add an identity check before an automotive subsystem performs a personalized or access-control action.

This repository presents an embedded, edge-oriented concept: the Raspberry Pi performs image processing and recognition, while the STM32 provides a separate microcontroller-domain response. The prototype is intended for education and research, not safety-critical vehicle control or certified security deployment.

## Features described by the project brief

The items below describe the intended project scope and are **not verified implementations** in the current repository.

- Live USB-camera acquisition on Raspberry Pi 5.
- OpenCV-based face detection and image processing.
- Dlib-based facial encoding extraction and matching.
- Enrollment of authorized driver profiles.
- Authorized/unauthorized authentication result generation.
- UART transmission of authentication status to STM32.
- STM32 GPIO or indicator response based on received status.
- Documented hardware, software, protocol, and future-integration considerations.

## Architecture and processing workflow

The diagram summarizes the proposed architecture. It does **not** imply that these modules are currently implemented in this repository.

```mermaid
flowchart LR
    A[USB camera] --> B[Raspberry Pi 5]
    B --> C[Live frame capture]
    C --> D[OpenCV processing]
    D --> E[Dlib face encoding]
    F[Stored authorized encodings] --> G[Face matching]
    E --> G
    G --> H{Authorized?}
    H -->|Yes| I[AUTH 1]
    H -->|No| J[AUTH 0]
    I --> K[UART]
    J --> K
    K --> L[STM32 MCU]
    L --> M[Embedded control / alert]
```

### System at a glance

- **Edge compute:** Raspberry Pi 5 runs Python, image processing, and facial matching.
- **Imaging:** A USB webcam supplies live facial frames.
- **Recognition:** OpenCV handles image acquisition and processing; Dlib-based libraries produce and compare facial encodings.
- **Communication:** Raspberry Pi sends authentication status over UART to the STM32.
- **Control:** STM32 interprets the status and performs a configured embedded response.

## Methodology

1. **Capture:** Acquire live frames from a USB camera connected to the Raspberry Pi.
2. **Detect:** Locate facial regions in each frame using OpenCV and the selected detection pipeline.
3. **Enroll:** Create facial encodings from clear images belonging to each authorized driver.
4. **Match:** Compare the detected face encoding against stored authorized encodings using a defined distance threshold.
5. **Authenticate:** Classify the input as authorized or unauthorized based on matching confidence.
6. **Transmit:** Send a short status message over UART from Raspberry Pi to STM32.
7. **Respond:** Have the STM32 interpret the message and activate an indicator or alert.
8. **Evaluate:** Measure accuracy, false acceptance, false rejection, latency, and UART reliability under documented conditions.

## Hardware requirements

| Component | Proposed purpose |
|---|---|
| Raspberry Pi 5 | Live image acquisition, processing, and face recognition |
| USB webcam | Facial image capture |
| STM32 microcontroller | UART reception and embedded control response |
| MicroSD card | Raspberry Pi OS and application storage |
| Power supply | Power for Raspberry Pi, camera, and controller |
| UART connections | Serial communication between Raspberry Pi and STM32 |
| LEDs or indicators | Visual authorized/unauthorized response |

## Software requirements

| Software or technology | Proposed application |
|---|---|
| Python | Face enrollment and authentication application |
| Embedded C | STM32 firmware |
| OpenCV | Camera capture and image processing |
| Dlib | Facial landmark and encoding support |
| Face-recognition library | Enrollment and facial matching |
| NumPy | Numerical operations |
| PySerial | UART communication |
| Raspberry Pi OS 64-bit | Raspberry Pi environment |
| STM32CubeIDE | STM32 firmware development |
| STM32CubeMX | STM32 peripheral configuration |

## Repository structure

```text
.
├── README.md
└── .gitignore
```

No source modules, notebooks, facial images, enrollment files, STM32 firmware, screenshots, or model assets are currently included. Those files should be added only when they exist and can be described and tested.

## Setup and execution

### Current repository

There is currently no runnable project source or dependency manifest in this repository. Therefore, no project-specific install or execution command is claimed here.

Do not add enrollment or authentication scripts to this README unless their names and behavior match files that are actually present in the repository.

### Proposed Raspberry Pi environment

The following is an outline for future implementation and has not been tested against this repository:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y python3-venv python3-pip python3-opencv cmake build-essential
```

A future implementation can create an isolated environment and add its exact pinned requirements:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python -m pip install -r raspberry_pi/requirements.txt
```

Because the source tree is not yet present, Raspberry Pi directories, script names, serial devices, and package versions must not be assumed to be final.

### Proposed STM32 integration

A future STM32 implementation should:

- Configure a UART/USART peripheral with a documented baud rate and GPIO assignment.
- Parse complete messages instead of assuming one-byte or delimiter-free transfers.
- Validate message length and timeout behavior.
- Perform the authorized/unauthorized GPIO action in the STM32 firmware.
- Add test notes for disconnection, corrupted messages, and reset behavior.

## UART communication protocol

A short protocol should be agreed between Raspberry Pi and STM32 before implementation.

| Proposed message | Meaning |
|---|---|
| `AUTH:1` | Authorized driver detected |
| `AUTH:0` | Unauthorized driver or no valid match |

Potential serial configuration:

- Baud rate: 115200
- Data bits: 8
- Parity: None
- Stop bits: 1

The exact GPIO pins, UART peripheral, framing, acknowledgment behavior, and timeout policy remain implementation details and should be verified for the selected STM32 board.

## Results and performance

No source code, dataset, test split, benchmark script, or performance evidence is currently included in this repository.

A prior report may describe recognition accuracy, but accuracy should not be represented as an independently reproduced repository result until a model, data source, test procedure, hardware setup, and results are documented here.

Final evaluation should report at least:

- Number and diversity of enrolled drivers.
- Positive and negative test samples.
- False acceptance and false rejection rates.
- Recognition latency and UART response time.
- Lighting, camera distance, angle, and occlusion conditions.
- Hardware and software versions.

## Applications

- Automotive access-control prototypes.
- Authorized-driver identification.
- Personalized vehicle settings.
- Driver-monitoring and driver-presence research.
- Smart-vehicle security demonstrations.
- Embedded vision and biometric-authentication education.

## Limitations

- Recognition quality depends on lighting, pose, camera placement, and image quality.
- Face coverings, occlusions, aging, and appearance changes may reduce performance.
- Dlib-based matching is not necessarily production-ready face authentication.
- The prototype must not be treated as a liveness or anti-spoofing system.
- Biometric data requires secure storage, access control, retention limits, and informed consent.
- UART message handling must account for corruption, timeout, and disconnect behavior.
- This system is not certified for safety-critical automotive security or vehicle control.

## Roadmap

- [ ] Add Raspberry Pi source code and a pinned dependency manifest.
- [ ] Add secure driver-enrollment workflow and documented data handling.
- [ ] Add a test suite and reproducible evaluation dataset or synthetic test procedure.
- [ ] Add STM32 firmware and board-specific peripheral setup.
- [ ] Document the UART protocol and failure-handling behavior.
- [ ] Add representative, licensed demonstration images or videos.
- [ ] Report hardware, latency, accuracy, false acceptance, and false rejection results.
- [ ] Add liveness detection and spoof-resistance research.
- [ ] Improve low-light and variable-pose recognition.
- [ ] Add encrypted biometric-storage and audit capabilities.
- [ ] Integrate CAN bus or other automotive interfaces only after system requirements are defined.
- [ ] Explore edge optimization and privacy-preserving deployment.

## Skills and technologies demonstrated

- Embedded Systems
- Embedded C
- Python
- Raspberry Pi 5
- STM32 Microcontroller
- UART Serial Communication
- OpenCV
- Dlib
- Computer Vision
- Image Processing
- Facial Recognition
- Biometric Authentication
- Automotive Electronics
- STM32CubeIDE
- STM32CubeMX

## Project information

| Field | Details |
|---|---|
| Project title | Facial Recognition-Based Driver Identification in ADAS |
| Organization | L&T Technology Services |
| Location | Mysore |
| Domain | Embedded Systems and Automotive Electronics |
| Processing platform | Raspberry Pi 5 |
| Control platform | STM32 Microcontroller |
| Programming languages | Python and Embedded C |
| Communication | UART |

## References and acknowledgements

- OpenCV documentation: https://docs.opencv.org/
- Dlib: http://dlib.net/
- Raspberry Pi documentation: https://www.raspberrypi.com/documentation/
- STM32 and STM32Cube documentation: https://www.st.com/en/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus.html
- This project was developed as part of internship training at **L&T Technology Services, Mysore**, with a focus on embedded systems, computer vision, and automotive applications.

## License

No license has been selected for original work in this repository. Adding third-party libraries, facial data, firmware, or derivatives does not automatically place this repository under a license unless the terms are explicitly selected and complied with.

## Contributing

Issues and pull requests are welcome. Do not submit private facial data, unlicensed assets, credentials, production secrets, or unsupported benchmark claims.

## Author

**Vivekanand Naik** · [GitHub](https://github.com/vivekanandnaikk) · [LinkedIn](https://www.linkedin.com/in/vivekanand-naik)

## Disclaimer

This repository is an educational and research prototype. It is not a certified automotive security or safety system. Facial-authentication output must not directly control ignition, braking, steering, or any safety-critical vehicle function.
