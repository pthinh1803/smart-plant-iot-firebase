# Data Schema

This document describes the public data contract. Values and names are examples only.

## Realtime Database

### `/sensor`

```json
{
  "temp": 28.4,
  "hum": 65,
  "ldr": 820,
  "ph": 6.8,
  "seq": 120,
  "bootId": "device-boot-id",
  "sampleId": "device-boot-id-120",
  "espSentAtMs": 1710000000000,
  "firebaseReceivedAtMs": 1710000000120,
  "wifiRssi": -58,
  "timeSynced": true
}
```

### `/control`

```json
{
  "fan": false,
  "motor": false,
  "light": true
}
```

### `/status`

```json
{
  "fan": false,
  "motor": false,
  "light": true
}
```

### `/autoThresh`

```json
{
  "thresh_fan_on": 30,
  "thresh_pump_low": 6.0,
  "thresh_pump_high": 8.0,
  "thresh_lamp_on": 500
}
```

### `/latest_prediction`

```json
{
  "label": "medium",
  "confidence": 0.91,
  "time": "2026-07-08T10:00:00Z"
}
```

### `/cameraRelay/latest`

```json
{
  "frameBase64": "BASE64_JPEG_FRAME",
  "contentType": "image/jpeg",
  "updatedAt": 1710000000000,
  "deviceMillis": 55000,
  "rssi": -61,
  "size": 25000,
  "relayKey": "CHANGE_ME_CAMERA_RELAY_KEY"
}
```

## Firestore

### `users/{uid}`

```json
{
  "email": "user@example.com",
  "fullName": "Example User",
  "employeeCode": "USER001",
  "role": "user",
  "approved": true,
  "rejected": false,
  "createdAt": "serverTimestamp",
  "approvedAt": "serverTimestamp"
}
```

### `config/inviteConfig`

```json
{
  "passcode": "CHANGE_ME_INVITE_CODE",
  "updatedAt": "serverTimestamp"
}
```

### `adminLogs/{logId}`

```json
{
  "action": "approve",
  "targetUid": "uid",
  "targetEmail": "user@example.com",
  "adminEmail": "admin@example.com",
  "timestamp": "serverTimestamp"
}
```

### `latencyLogs/{sampleId}`

```json
{
  "sampleId": "device-boot-id-120",
  "espToFbMs": 120,
  "fbToWebMs": 80,
  "endToEndMs": 200,
  "createdAt": "serverTimestamp"
}
```
