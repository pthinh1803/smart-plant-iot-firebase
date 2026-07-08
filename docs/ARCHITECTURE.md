# Architecture

## Goal

Smart Plant IoT monitors plant-care conditions in realtime and allows authenticated users to control devices such as lamp, fan, and pump from a web dashboard.

## Main Components

| Component | Responsibility |
| --- | --- |
| ESP32 Sensor Node | Reads environment data, updates Firebase, listens for device commands |
| ESP32-CAM | Provides visual monitoring through local stream or relay frame upload |
| Firebase Realtime Database | Low-latency telemetry, control state, device status, camera relay |
| Firestore | User profiles, admin configuration, audit logs, latency logs |
| Firebase Auth | Email/password login, user identity, admin access guard |
| Web Dashboard | Realtime metrics, charts, warnings, manual/auto device controls |
| Admin Portal | User approval, account management, invite-code configuration, audit view |
| AI Classifier | Classifies plant growth stage and writes latest prediction |

## Realtime Flow

```mermaid
sequenceDiagram
    participant ESP32
    participant RTDB as Firebase RTDB
    participant Web as Dashboard
    participant User

    ESP32->>RTDB: Update /sensor
    RTDB-->>Web: Realtime listener receives sensor update
    Web-->>User: Render cards, charts, warnings
    User->>Web: Toggle fan / pump / lamp
    Web->>RTDB: Write /control
    ESP32->>RTDB: Poll/read /control
    ESP32-->>RTDB: Update /status after output changes
    RTDB-->>Web: Device state feedback
```

## Admin Flow

```mermaid
sequenceDiagram
    participant Admin
    participant Auth as Firebase Auth
    participant Firestore
    participant Functions as Cloud Functions

    Admin->>Auth: Sign in
    Auth-->>Admin: ID token
    Admin->>Functions: Manage user account
    Functions->>Firestore: Update users/adminLogs
    Functions->>Auth: Set role/disabled state
    Firestore-->>Admin: Updated admin data
```

## Camera Flow

Two approaches were designed:

- **Direct stream:** ESP32-CAM serves MJPEG stream on local network.
- **Relay fallback:** ESP32-CAM periodically uploads a reduced JPEG frame to Firebase RTDB for web display when direct network access is unavailable.

## Design Decisions

- RTDB is used for telemetry/control because it is simple and low-latency.
- Firestore is used for user/account/admin data because it supports structured documents and security rules well.
- Device status is separated from control commands so UI can distinguish requested state from confirmed hardware state.
- Public repository excludes implementation source and credentials to protect reusable private code.
