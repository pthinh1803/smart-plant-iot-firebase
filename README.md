# Smart Plant IoT Firebase

**Public portfolio showcase by Trương Phúc Thịnh**

This repository documents an end-to-end Smart Plant IoT system built with ESP32, ESP32-CAM, Firebase, Web Dashboard, Admin Portal, and AI-assisted plant-growth classification.

> This is a **public showcase repository**. Private implementation source code, production credentials, Firebase project identifiers, Wi-Fi credentials, service accounts, and full business logic are intentionally excluded.

## What This Project Demonstrates

- Embedded firmware design for ESP32 sensor/control nodes.
- Realtime telemetry architecture with Firebase Realtime Database.
- Authentication, role approval, and admin workflow using Firebase Auth and Firestore.
- Responsive dashboard UX for monitoring plant environment and controlling devices.
- ESP32-CAM camera stream/relay design for plant observation.
- AI workflow concept for spinach growth-stage classification.
- Security-conscious public release hygiene: no private keys, no real URLs, no private team metadata.

## System Overview

```mermaid
flowchart LR
    Sensors["DHT22 / LDR / pH / relays"] --> ESP32["ESP32 Sensor Node"]
    ESP32 --> RTDB["Firebase Realtime Database"]
    RTDB --> Web["User Dashboard"]
    Web --> RTDB
    Auth["Firebase Auth"] --> Login["Login / Register"]
    Firestore["Firestore: users, config, logs"] --> Admin["Admin Portal"]
    Admin --> Firestore
    Cam["ESP32-CAM"] --> Camera["Camera Viewer"]
    Cam --> RTDB
    AI["AI Classifier"] --> RTDB
```

## Public Repository Contents

```text
.
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DATA_SCHEMA.md
│   ├── FEATURES.md
│   ├── SECURITY.md
│   └── SETUP.md
├── examples/
│   ├── esp32/
│   ├── firebase/
│   └── web/
├── .gitignore
└── README.md
```

## Private Source Policy

The real application source contains project-specific Firebase rules, UI logic, Cloud Functions, camera relay details, and firmware implementation. To avoid exposing private code, this repository includes only:

- Architecture documentation.
- Public data contracts.
- Placeholder configuration examples.
- High-level firmware/web flow descriptions.
- Sanitized examples that are not copied from the private source.

## Technical Stack

| Layer | Technologies |
| --- | --- |
| Device | ESP32, ESP32-CAM, Arduino framework |
| Sensors/Actuators | DHT22, LDR, pH simulation, relays, fan, pump, lamp |
| Cloud | Firebase Realtime Database, Firestore, Firebase Auth, Firebase Hosting |
| Backend | Firebase Cloud Functions |
| Web | HTML, CSS, JavaScript, Chart.js |
| AI workflow | Python notebooks, PyTorch classification concept |

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Feature List](docs/FEATURES.md)
- [Data Schema](docs/DATA_SCHEMA.md)
- [Setup Guide](docs/SETUP.md)
- [Security Notes](docs/SECURITY.md)

## Recruiter Notes

This public repo is designed to show project scope, engineering thinking, integration points, and deployment awareness without leaking private implementation details. Full source code can be discussed or demoed privately when appropriate.
